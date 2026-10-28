# Análisis inicial

## Requerimientos funcionales

- **RF-1 Procesamiento de correo:** el sistema lee los mails del usuario, busca los que son de viajes y agrega esas reservas solo al itinerario.
- **RF-2 Filtros y whitelists:** el usuario puede filtrar mails y armar una lista de remitentes seguros.
- **RF-3 Integración con terceros:** el sistema se conecta con aerolíneas, hoteles y rentadoras a través de sus APIs para traer reservas, cambios y cancelaciones.
- **RF-4 Gestión manual:** el usuario puede agregar, modificar o borrar una reserva a mano desde el panel.
- **RF-5 Ciclo de vida del viaje:** las reservas se agrupan por viaje. Cuando el viaje termina, se archivan o se sacan de la vista principal.
- **RF-6 Resolución de problemas:** el sistema se conecta con la agencia de viajes preferida del usuario para resolver problemas rápido.
- **RF-7 Analítica de datos:** el sistema junta datos de los viajes (tendencias, destinos, cancelaciones) para el equipo de datos, y eso implica consultas muy pesadas.

## Atributos de calidad

- **QA-1 Latencia web:** la app web debe responder en 800 ms.
- **QA-2 Latencia móvil:** en el celular, el primer contenido debe aparecer en menos de 1,4 segundos.
- **QA-3 Actualización de viajes:** un cambio informado por una aerolínea u otra fuente debe verse en la app en 5 minutos como máximo.
- **QA-4 Disponibilidad:** el sistema es global y debe estar siempre disponible. Se tolera como máximo 5 minutos de caída no planificada por mes.
- **QA-5 Escalabilidad:** debe soportar 15 millones de cuentas y 2 millones de usuarios activos por semana, con picos fuertes los domingos y lunes, jueves y viernes, y cuando hay problemas masivos de viaje.
- **QA-6 Seguridad y privacidad:** el acceso a los mails debe ser seguro y autorizado. Los itinerarios compartidos solo los ven las personas designadas por el usuario.
- **QA-7 Interoperabilidad:** debe integrarse con aerolíneas, hoteles y rentadoras por APIs estándar, con proveedores de correo y con redes sociales.
- **QA-8 Evolucionabilidad:** debe ser fácil sumar más medios de transporte sin rehacer el diseño. Las decisiones quedan registradas en ADRs.
- **QA-9 Usabilidad e internacionalización:** interfaz rica que aproveche funciones del celular como el GPS, y preparada para funcionar en varios países y regiones.

## Priorización de atributos de calidad

Criterio: importancia para el negocio y dificultad técnica. Esta priorización es una decisión nuestra: el enunciado no la indica.

**Prioridad 1 (importancia alta, dificultad alta)**
- QA-3 Actualización de viajes: 2 millones de usuarios activos y cambios que deben verse en 5 minutos.
- QA-4 Disponibilidad: solo se permiten 5 minutos de caída por mes, lo que exige redundancia.
- QA-5 Escalabilidad: hay picos impredecibles por disrupciones climáticas.

**Prioridad 2 (importancia alta, dificultad media)**
- QA-1 Latencia web: 800 ms.
- QA-2 Latencia móvil: 1,4 segundos.
- QA-7 Interoperabilidad: es la base del producto, pero se resuelve con APIs estándar.

**Prioridad 3 (importancia media, dificultad media)**
- QA-6 Seguridad y privacidad: se cubre en cada iteración como decisión transversal.
- QA-8 Evolucionabilidad: hay que prever nuevos transportes.
- QA-9 Usabilidad e internacionalización: la parte multiregión se resuelve junto con QA-4.

## Escenarios de calidad (prioridad 1)

(E) = viene del enunciado. (S) = supuesto nuestro.

### QA-3 Actualización de viajes
- **Fuente del estímulo:** sistema de una aerolínea (S)
- **Estímulo:** publica un cambio en un vuelo, por ejemplo una demora o cancelación (S)
- **Artefacto:** proceso de actualización de reservas (S)
- **Ambiente:** operación normal, con 2 millones de usuarios activos por semana (E)
- **Respuesta:** el cambio se registra y se muestra en el panel del usuario afectado (S)
- **Medida de respuesta:** visible en 5 minutos como máximo desde que lo genera la fuente (E), para el 99 % de los casos (S)

### QA-4 Disponibilidad
- **Fuente del estímulo:** falla de hardware o de software en un componente o región (S)
- **Estímulo:** el componente deja de responder (S)
- **Artefacto:** el sistema completo, panel y procesamiento (S)
- **Ambiente:** operación normal, uso global (E)
- **Respuesta:** otro componente atiende en su lugar y el usuario no nota el corte (S)
- **Medida de respuesta:** máximo 5 minutos por mes de caída no planificada (E)

### QA-5 Escalabilidad
- **Fuente del estímulo:** usuarios de todo el mundo consultando sus viajes al mismo tiempo (S)
- **Estímulo:** pico de tráfico por una disrupción masiva, por ejemplo una tormenta (E)
- **Artefacto:** panel y procesamiento de actualizaciones (S)
- **Ambiente:** disrupción climática con la carga más alta (E)
- **Respuesta:** el sistema agrega capacidad y sigue funcionando (S)
- **Medida de respuesta:** soporta hasta 3 veces la carga normal (S) manteniendo 800 ms en web (E) y 5 minutos de actualización (E)

## Diagrama de contexto

```mermaid
flowchart LR
  V["Viajero (web y móvil)"] -->|consulta y edita reservas| T["Trotamundos"]
  T -->|lee mails de viaje| M["Proveedores de correo"]
  P["Aerolíneas, hoteles y rentadoras"] -->|reservas, cambios y cancelaciones| T
  T -->|deriva problemas| A["Agencia de viajes preferida"]
  T -->|comparte itinerarios| R["Redes sociales y personas designadas"]
  T -->|datos de viajes| D["Equipo de datos"]
```

## Drivers adicionales

(E) = viene del enunciado. (S) = supuesto o decisión nuestra.

**Propósito del diseño:** diseñar la arquitectura de un sistema nuevo y construir un prototipo acotado que demuestre su viabilidad (E).

**Tipo de sistema:** greenfield, es decir, un sistema nuevo sin sistema previo (E).

### Requerimientos funcionales primarios
Son los que más influyen en la arquitectura (S):
- RF-1 Procesamiento de correo: el volumen de mails condiciona la escalabilidad.
- RF-3 Integración con terceros: condiciona la interoperabilidad y los tiempos de actualización.
- RF-5 Ciclo de vida del viaje: define el modelo de datos central.
- RF-7 Analítica de datos: las consultas pesadas compiten con la operación del panel.

### Restricciones
- CON-1: la integración con aerolíneas, hoteles y rentadoras se hace solo por APIs estándar (E).
- CON-2: la arquitectura se documenta con Wiki, ADRs en formato MADR y vistas arquitectónicas (E).
- CON-3: el prototipo cubre solo RF-1 y RF-5 (S).

### Concerns
- CRN-1: establecer la estructura general inicial del sistema (S).
- CRN-2: separar la analítica pesada (RF-7) de la operación del panel (S).
- CRN-3: proteger los datos personales y el acceso a los mails en todo el sistema (S).