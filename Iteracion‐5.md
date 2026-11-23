# Iteración 5: módulo avanzado, asistente virtual

## Objetivo
Incorporar el módulo avanzado elegido, la Opción B del enunciado: un asistente virtual que actúa como primer nivel de soporte para consultar el estado de los viajes, gestionar reprogramaciones simples y resolver problemas menores, y que delega a la agencia de viajes preferida del usuario solo los casos complejos (RF-8, que incluye RF-6). Se atienden además la rapidez de respuesta del asistente (QA-10), su disponibilidad (QA-11) y la protección de los datos personales (QA-6, CRN-3).

## Elemento a refinar
La arquitectura de las iteraciones 1 a 4. El asistente entra como un servicio nuevo conectado al bus de eventos y a la API existente, sin modificar los servicios actuales (QA-8).

## Alcance del asistente

| El asistente resuelve solo (primer nivel) | Deriva a la agencia (casos complejos) |
|---|---|
| Consultas de estado: a qué hora sale un vuelo, cuál es la próxima reserva | Cancelaciones con penalidad o reembolso |
| Reprogramaciones simples que el proveedor permite sin costo | Reclamos y disputas con un proveedor |
| Problemas menores: reenviar una confirmación, explicar una demora o cancelación ya notificada | Cambios que afectan a varios proveedores a la vez |
| Ayudar a agregar o corregir una reserva manual | Disrupciones masivas que requieren rearmar el viaje |
| | Cuando no entiende después de 2 intentos o el usuario pide hablar con una persona |

Reglas generales: el asistente solo ve los viajes del usuario autenticado, al derivar entrega a la agencia todo el contexto de la conversación y se registra cada conversación y cada derivación.

## Drivers de la iteración

* **RF-8 Asistente virtual (nuevo, módulo avanzado B).** Cubre también RF-6, la resolución de problemas con la agencia.
* **CON-4:** el asistente nunca ejecuta una acción que el propio usuario no podría hacer por sí mismo (supuesto nuestro).

### QA-10 Tiempo de respuesta del asistente

| Parte | Valor |
|---|---|
| Fuente | Viajero |
| Estímulo | Pregunta por el estado de su próximo vuelo escribiendo en lenguaje natural |
| Artefacto | Servicio de Asistente Virtual |
| Ambiente | Operación normal con carga pico (domingo, lunes o una disrupción masiva) |
| Respuesta | Interpreta la consulta, lee el itinerario y responde con el dato correcto |
| Medida de respuesta | 3 segundos o menos para el 95% de las consultas (supuesto nuestro) |

### QA-11 Disponibilidad del asistente

| Parte | Valor |
|---|---|
| Fuente | Motor de lenguaje externo |
| Estímulo | Deja de responder o supera el tiempo máximo de espera |
| Artefacto | Servicio de Asistente Virtual |
| Ambiente | Operación normal con usuarios conversando |
| Respuesta | Detecta la falla, pasa a un menú de opciones fijas (ver estado, ver reservas) y ofrece derivar a la agencia. El panel y el resto del sistema siguen funcionando |
| Medida de respuesta | Degrada en menos de 5 segundos y 0 caídas del panel por una falla del asistente (supuesto nuestro) |

### QA-6 Seguridad y privacidad (ya existente, aplicado al asistente)
Cuando alguien pide por el asistente datos de un viaje que no es suyo, el asistente rechaza el pedido y registra el intento. Medida: el 100% de los pedidos sobre viajes ajenos son rechazados.

## Presupuesto de latencia del asistente (supuesto nuestro)
3 segundos repartidos así: 100 ms en el gateway, hasta 1,5 segundos en el motor de lenguaje, 300 ms de lectura del itinerario desde la caché (ADR-0007) y 1 segundo de margen.

## Decisión A: cómo interpreta las consultas

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Menús y palabras clave fijas | Simple, barato y predecible | No entiende lenguaje natural. Mala usabilidad y difícil de internacionalizar | Bajo |
| Motor de lenguaje externo que solo interpreta la intención y completa datos, sobre un catálogo de acciones permitidas | Entiende lenguaje natural en varios idiomas (QA-9). Se puede cambiar de proveedor | Agrega latencia, depende de un tercero y cobra por consulta. Puede interpretar mal | Medio |
| Modelo de lenguaje propio entrenado por nosotros | Control total de los datos | Costo y tiempo muy altos para una startup | Alto |

**Decisión:** motor de lenguaje externo que interpreta la intención sobre un catálogo de acciones permitidas. **Justificación:** el modelo no responde con datos propios ni ejecuta nada: solo devuelve la intención y los datos pedidos. La respuesta con datos sale siempre del Servicio de Viajes, lo que reduce el riesgo de respuestas inventadas. Cumple QA-10 y QA-9.

**Tácticas aplicadas:** Tailor Interface y Abstract Common Services (interoperabilidad), Validate Input (seguridad).

## Decisión B: con qué permisos accede a los datos

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| El asistente lee directamente las bases de datos | Rápido y simple | Rompe la separación entre servicios y expone datos de todos los usuarios | Bajo |
| El asistente llama a los servicios existentes con la sesión del propio usuario y sin privilegios propios | Nunca ve más de lo que ve el usuario. Reutiliza los controles ya definidos (QA-6) | Cada consulta pasa por la API, con algo más de latencia | Medio |
| El asistente usa una cuenta de servicio con acceso a todo | Flexible | Un error del asistente podría mostrar datos ajenos | Medio |

**Decisión:** acceso en nombre del usuario, con su sesión y sin privilegios propios. **Justificación:** cumple CON-4 y QA-6 sin crear un camino nuevo hacia los datos.

**Tácticas aplicadas:** Authenticate Actors, Authorize Actors y Limit Access (seguridad).

## Decisión C: cómo deriva a la agencia

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Mostrar el teléfono o el enlace de la agencia | Muy simple | El usuario repite todo y se pierde el contexto | Bajo |
| Entregar el caso a la agencia con el contexto de la conversación y la reserva, mediante un adaptador, y devolver un número de caso | El usuario no repite nada. Reutiliza el patrón de adaptadores (ADR-0004) | Hay que acordar el formato con cada agencia | Medio |
| Chat en vivo integrado en tiempo real con un agente de la agencia | Atención inmediata | Depende de la disponibilidad de la agencia y es costoso | Alto |

**Decisión:** derivación con contexto mediante un adaptador de agencia. **Justificación:** el enunciado pide delegar los casos complejos a la agencia preferida y facilitar una resolución rápida (RF-6). El adaptador permite sumar agencias sin cambiar el asistente (QA-8, QA-7).

**Tácticas aplicadas:** Use an Intermediary y Tailor Interface (interoperabilidad).

## Decisión D: cómo se aísla y qué pasa si el motor falla

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| El asistente dentro del Servicio de Viajes | Menos piezas | Si el motor falla o se satura, se puede caer el panel | Bajo |
| Servicio separado suscripto al bus, con tiempo máximo y corte automático hacia el motor, y un menú fijo como alternativa | La falla queda aislada y el panel sigue funcionando (QA-11) | Una pieza más que operar | Medio |
| Dos proveedores de motor de lenguaje en paralelo | Máxima disponibilidad | Costo alto y complejidad de coordinar respuestas | Alto |

**Decisión:** servicio separado, con tiempo máximo de 2 segundos y corte automático (Circuit Breaker) hacia el motor, y menú fijo como degradación. **Justificación:** el asistente es un módulo opcional y su falla no puede afectar el panel, que es el núcleo del producto.

**Tácticas aplicadas:** Monitor, Exception Detection, Graceful Degradation y Retry (disponibilidad).

## Instanciación

| Elemento | Responsabilidad | Interfaz |
|---|---|---|
| Servicio de Asistente Virtual | Conduce la conversación, decide si resuelve o deriva y registra cada intercambio (RF-8) | POST /asistente/mensajes |
| Motor de lenguaje (externo) | Interpreta la intención y completa los datos del pedido | interpretar(texto) |
| Catálogo de acciones permitidas | Lista cerrada de lo que el asistente puede pedir: consultar estado, reprogramar, derivar | Configuración del servicio |
| Adaptador de Agencia de Viajes | Entrega el caso a la agencia con el contexto y devuelve el número de caso (RF-6) | Consume CasoDerivado |
| Registro de conversaciones | Guarda las conversaciones y derivaciones para auditoría | registrar(conversación) |

El asistente publica los eventos ReprogramacionSolicitada y CasoDerivado, y se suscribe a ReservaActualizada para explicar cambios ya notificados.

## Vista de componentes y conectores

```mermaid
flowchart LR
  U["Viajero (web y móvil)"] --> G["API Gateway"]
  G --> AV["Servicio de Asistente Virtual"]
  AV -->|"interpretar intención"| M["Motor de lenguaje (externo)"]
  AV -->|"con la sesión del usuario"| S["Servicio de Viajes"]
  AV -->|"ReprogramacionSolicitada y CasoDerivado"| B{{"Bus de eventos"}}
  B -->|ReservaActualizada| AV
  B --> X["Servicio de Integración con Terceros"]
  B --> AG["Adaptador de Agencia de Viajes"]
  AG --> AGE["Agencia de viajes preferida"]
  AV --> L[("Registro de conversaciones")]
```

## Vista de secuencia: el viajero consulta o es derivado

```mermaid
sequenceDiagram
  participant V as Viajero
  participant G as API Gateway
  participant A as Asistente Virtual
  participant M as Motor de lenguaje
  participant S as Servicio de Viajes
  participant AG as Adaptador de Agencia
  V->>G: mensaje con su sesión
  G->>A: mensaje y usuario autenticado
  A->>M: interpretar intención con tiempo máximo de 2 segundos
  alt el motor responde a tiempo
    M-->>A: intención y datos
    alt consulta de estado
      A->>S: obtener itinerario con la sesión del usuario
      S-->>A: itinerario
      A-->>V: respuesta con el dato
    else caso complejo
      A->>AG: CasoDerivado con el contexto de la conversación
      AG-->>A: número de caso
      A-->>V: aviso de derivación y número de caso
    end
  else el motor falla o no responde
    A-->>V: menú de opciones fijas y opción de hablar con la agencia
  end
  Note over V,A: Objetivo: 3 segundos en el percentil 95
```

## Decisiones registradas

| Decisión | Justificación | Consecuencias |
|---|---|---|
| AD 5.1 Motor de lenguaje externo que interpreta la intención sobre un catálogo de acciones permitidas | Lenguaje natural en varios idiomas sin que el modelo ejecute ni invente datos (QA-10, QA-9) | Depende de un tercero y cobra por consulta |
| AD 5.2 El asistente accede en nombre del usuario y sin privilegios propios | Nunca ve más que el usuario (QA-6, CON-4) | Cada consulta pasa por la API |
| AD 5.3 Derivación a la agencia con contexto mediante un adaptador | Resolución rápida sin que el usuario repita nada (RF-6) | Hay que acordar el formato con cada agencia |
| AD 5.4 Servicio separado con corte automático y menú fijo como degradación | La falla del motor no afecta al panel (QA-11) | Una pieza más que operar |

## Análisis

| Driver | Estado |
|---|---|
| RF-8 Asistente virtual y RF-6 | Satisfecho: consulta, reprogramación simple y derivación con contexto |
| QA-10 Tiempo de respuesta | Satisfecho por análisis del presupuesto. A verificar con el prototipo |
| QA-11 Disponibilidad del asistente | Satisfecho: servicio aislado con degradación |
| QA-6 Seguridad y privacidad | Satisfecho: acceso en nombre del usuario |
| QA-8 Evolucionabilidad | Satisfecho: el asistente entró sin modificar los servicios existentes |

**Riesgos abiertos:** el motor de lenguaje puede interpretar mal una consulta. Se mitiga porque el modelo solo devuelve la intención y las respuestas con datos salen del Servicio de Viajes. Al enviar texto del usuario a un tercero hay que limitar los datos personales que viajan y revisar las normas de residencia de datos. El costo por consulta debe medirse antes de abrir el asistente a todos los usuarios.