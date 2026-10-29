# Iteración 4: latencia, seguridad y analítica

## Objetivo
Cumplir los tiempos de respuesta del panel, 800 ms en web y 1,4 segundos en móvil (QA-1, QA-2), proteger los datos personales y el acceso a los mails (QA-6), y resolver cómo se ejecutan las consultas analíticas pesadas sin afectar la operación (RF-7, CRN-2). Se completa también la internacionalización (QA-9).

## Elemento a refinar
La capa de acceso del viajero (clientes, API Gateway y Servicio de Viajes), el servicio de analítica y el acceso a los proveedores de correo.

## Presupuesto de latencia para web (supuesto nuestro)
800 ms repartidos así: hasta 300 ms de red, 50 ms en el gateway, 150 ms en el servicio, 100 ms de lectura de datos y 200 ms de margen. En móvil, la estructura de la app se carga localmente y solo viajan los datos del itinerario, lo que permite el primer contenido en menos de 1,4 segundos.

## Decisión A: cómo cumplir la latencia del panel

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Armar el itinerario consultando la base en cada pedido | Siempre muestra el dato más reciente. Simple | En los picos la base se satura y se pierden los 800 ms. Agrega carga al camino crítico | Bajo |
| Guardar el itinerario ya armado en una caché por región y actualizarlo cuando llega un evento | Lectura muy rápida. Alivia la base. Se actualiza con los eventos que ya existen | Hay que invalidar la caché al cambiar un viaje. Puede mostrar un dato viejo unos segundos | Medio |
| Que el cliente guarde todo localmente y sincronice por su cuenta | Respuesta casi instantánea | Cada cliente es más complejo. Difícil de mantener consistente | Alto |

**Decisión:** caché de itinerarios armados por región, actualizada por eventos. **Justificación:** el panel es principalmente de lectura y los cambios llegan como eventos, así que se puede actualizar la caché en el mismo momento. Cumple QA-1 y QA-2 sin saturar la base en los picos.

**Tácticas aplicadas:** Maintain Multiple Copies of Data y Reduce Computational Overhead (performance).

## Decisión B: qué clientes tiene el viajero

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Aplicación web | Accesible desde cualquier navegador. Carga rápida. Despliegue simple | No soporta interacción rica con funciones del celular como el GPS | Bajo |
| Rich Internet Application | Soporta interacción rica. Despliegue y actualización simples | Mayor tiempo de carga. Requiere un runtime en el navegador | Medio |
| Web más aplicación móvil, ambas sobre la misma API | Interacción rica y acceso al GPS en el celular. La web sigue disponible | Dos clientes que mantener | Alto |

**Decisión:** web más aplicación móvil sobre la misma API. **Justificación:** el enunciado pide una interfaz rica con capacidades nativas como el GPS y acceso desde web o móvil. La API común evita duplicar la lógica de negocio.

## Decisión C: analítica sin afectar la operación

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Consultas analíticas directo sobre las bases operativas | Sin infraestructura nueva | Compite con el panel por recursos y rompe CRN-2 | Bajo |
| Un almacén analítico por región alimentado por eventos, consolidado cada pocas horas en uno global | Aísla totalmente la analítica. Tolera la caída de una región. Poco tráfico entre regiones | Los datos analíticos tienen unas horas de demora | Medio |
| Streaming en tiempo real hacia un almacén global | Datos analíticos al instante | Mucho tráfico entre regiones. Costo alto para un uso que no lo necesita | Alto |

**Decisión:** almacén analítico por región alimentado por eventos y consolidado por lotes. **Justificación:** el equipo de datos monetiza tendencias, destinos y cancelaciones, y eso no necesita datos al instante. Se mantiene la separación decidida en AD 1.3.

**Tácticas aplicadas:** Maintain Multiple Copies of Data (performance).

## Decisión D: acceso a los mails

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Pedir el usuario y la contraseña del correo | Acceso total y simple | Inseguro y poco aceptable para el usuario. Un robo de datos expone todo el mail | Bajo |
| Autorización delegada (OAuth) con permisos mínimos de solo lectura, tokens cifrados y revocables | El usuario nunca entrega su contraseña. Puede revocar el acceso en cualquier momento | Depende de cada proveedor de correo y hay que renovar los tokens | Medio |
| Que el usuario reenvíe sus mails de viaje a una casilla de Trotamundos | No requiere acceso a su correo | Pierde la detección automática, que es el corazón del producto | Bajo |

**Decisión:** autorización delegada de solo lectura con tokens cifrados. **Justificación:** el enunciado exige acceso seguro y autorizado a los correos (QA-6) y el reenvío manual elimina la automatización que pide RF-1.

**Tácticas aplicadas:** Authenticate Actors, Authorize Actors, Limit Exposure, Encrypt Data y Revoke Access (seguridad).

## Decisión E: compartir itinerarios

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Enlace público secreto | Muy fácil de compartir | Cualquiera con el enlace lo ve. No cumple QA-6 | Bajo |
| Invitación nominal: solo pueden verlo las personas designadas, previa autenticación | Cumple QA-6. El dueño controla y revoca el acceso | Quien recibe debe tener o crear una cuenta | Medio |

**Decisión:** invitación nominal con autenticación. **Justificación:** el enunciado pide que solo personas específicas designadas puedan ver el itinerario.

**Tácticas aplicadas:** Authorize Actors, Limit Access y Revoke Access (seguridad).

## Instanciación

| Elemento | Responsabilidad | Interfaz |
|---|---|---|
| Caché de itinerarios | Guarda el itinerario armado de cada usuario y se actualiza con los eventos | obtener(usuario), invalidar(usuario) |
| Cliente web y cliente móvil | Muestran el panel. El móvil usa el GPS | Consumen la API REST |
| Almacén analítico regional y global | Guardan datos de viajes para consultas pesadas, sin datos personales identificables | Consultas del equipo de datos |
| Gestor de autorizaciones de correo | Obtiene, cifra, renueva y revoca los permisos de lectura de cada casilla | solicitarAcceso(usuario), revocar(usuario) |
| Control de acceso a itinerarios | Decide quién puede ver cada itinerario | puedeVer(persona, itinerario) |
| Archivos de recursos por idioma | Textos, fechas y monedas de cada mercado | Cargados por los clientes |

## Vista de secuencia: el viajero abre el panel

```mermaid
sequenceDiagram
  participant V as Viajero (web o app)
  participant G as API Gateway
  participant S as Servicio de Viajes
  participant C as Caché de itinerarios
  participant D as Base de viajes
  V->>G: pedir el panel con su sesión
  G->>G: validar sesión
  G->>S: obtener itinerario
  S->>C: leer itinerario armado
  alt está en la caché
    C-->>S: itinerario
  else no está
    S->>D: leer y armar el itinerario
    D-->>S: datos
    S->>C: guardar en la caché
  end
  S-->>G: itinerario
  G-->>V: panel
  Note over V,G: Objetivo: 800 ms en web
```

## Decisiones registradas

| Decisión | Justificación | Consecuencias |
|---|---|---|
| AD 4.1 Caché de itinerarios armados por región, actualizada por eventos | Cumple las latencias de QA-1 y QA-2 y alivia la base en los picos | Hay que invalidar la caché. Puede mostrar datos viejos unos segundos |
| AD 4.2 Cliente web y aplicación móvil sobre la misma API | Interfaz rica con GPS sin duplicar la lógica de negocio | Dos clientes que mantener |
| AD 4.3 Almacén analítico por región alimentado por eventos y consolidado por lotes | Aísla la analítica pesada de la operación (RF-7, CRN-2) | Los datos analíticos tienen unas horas de demora |
| AD 4.4 Acceso a mails por autorización delegada de solo lectura, con tokens cifrados | Acceso seguro y revocable sin conocer la contraseña (QA-6) | Dependencia de cada proveedor de correo y renovación de tokens |
| AD 4.5 Itinerarios compartidos por invitación nominal autenticada | Solo las personas designadas pueden verlos (QA-6) | Quien recibe necesita una cuenta |
| AD 4.6 Textos, fechas y monedas en archivos de recursos por idioma | Permite operar en nuevos mercados sin modificar el código (QA-9) | Hay que mantener las traducciones |

## Análisis

| Driver | Estado |
|---|---|
| QA-1 Latencia web | Satisfecho por análisis del presupuesto. A verificar con el prototipo |
| QA-2 Latencia móvil | Satisfecho por diseño: estructura local y datos desde caché |
| QA-6 Seguridad y privacidad | Satisfecho: acceso a mails y compartir resueltos |
| QA-9 Usabilidad e internacionalización | Satisfecho: GPS en móvil, multi-región y archivos de recursos |
| CRN-2 Analítica separada | Satisfecho |
| QA-3, QA-4, QA-5, QA-7, QA-8 | Satisfechos en las iteraciones anteriores |

**Riesgos abiertos:** los datos personales pueden estar sujetos a normas de residencia de datos según el país. Se mitiga con la región de origen por usuario y con un almacén analítico sin datos personales identificables, pero requiere revisión legal. La caché puede mostrar datos viejos unos segundos, aceptable para este dominio.

**Pendiente para la segunda entrega:** elegir y diseñar el módulo avanzado (sistema de recomendación o asistente virtual). La arquitectura lo admite como un nuevo servicio suscripto al bus de eventos.