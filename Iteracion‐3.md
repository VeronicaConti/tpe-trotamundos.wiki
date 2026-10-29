# Iteración 3: disponibilidad y multi-región

## Objetivo
Cumplir la disponibilidad exigida, con un máximo de 5 minutos de caída no planificada por mes (QA-4), habilitar la operación en varias regiones (QA-9) y atender los problemas abiertos en las iteraciones 1 y 2: puntos únicos de falla en el bus, la cola y el gateway, y los límites de consultas de los proveedores.

## Elemento a refinar
El sistema desplegado: API Gateway, Servicio de Viajes, bus de eventos, cola de tareas, trabajadores y base de viajes.

## Cuenta de referencia
5 minutos por mes sobre 43.200 minutos equivalen a una disponibilidad cercana al 99,99 %. Con esa meta, una conmutación manual ante una falla no alcanza: tiene que ser automática y de menos de 1 minuto.

## Decisión A: estrategia de despliegue

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Una sola región con copias en varias zonas | Más simple y barato | La caída de una región completa supera el presupuesto mensual. Usuarios lejanos con latencia alta (QA-1) | Medio |
| Activo-pasivo: una región principal y otra en espera | Más simple que dos regiones activas. Tolera la caída de una región | La conmutación puede tardar varios minutos y consumir el presupuesto. La región en espera queda ociosa | Medio |
| Activo-activo: dos o más regiones atendiendo a la vez | Si una región cae, las otras absorben su tráfico casi sin corte. Atiende a cada usuario desde la región cercana (QA-1, QA-2, QA-9) | Más complejo. Hay que replicar datos. Costo de operación alto | Alto |

**Decisión:** activo-activo con enrutamiento global por cercanía y estado de salud. **Justificación:** QA-4 es prioridad 1 y el activo-pasivo arriesga el presupuesto de 5 minutos en cada conmutación. El enunciado además pide operar en el mercado internacional. El mayor costo se justifica por la prioridad del driver.

**Tácticas aplicadas:** Heartbeat (detectar fallas), Redundant Spare y Reconfiguration (recuperarse).

## Decisión B: datos entre regiones

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Una base única global | Sin problemas de consistencia | Es un punto único de falla. Latencia alta para regiones lejanas | Bajo |
| Una base por región con replicación asíncrona, y cada usuario con una región de origen donde escribe | Baja latencia. Tolera la caída de una región. Casi no hay conflictos, porque cada usuario escribe en un solo lugar | Consistencia eventual: tras una conmutación pueden faltar los últimos cambios | Medio |
| Replicación síncrona entre regiones | Consistencia fuerte | Escrituras lentas. Si una región no responde, se bloquean las escrituras, lo que contradice QA-4 | Alto |

**Decisión:** una base por región con replicación asíncrona y región de origen por usuario. **Justificación:** privilegia la disponibilidad sobre la consistencia inmediata. Un panel de viajes tolera unos segundos de datos viejos; no tolera estar caído.

**Tácticas aplicadas:** Maintain Multiple Copies of Data (performance), State Resynchronization (recuperarse).

## Decisión C: eliminar puntos únicos de falla

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Una instancia por componente con respaldo manual | Simple | No cumple los 5 minutos por mes | Bajo |
| Al menos 2 instancias de cada componente por región, detrás de un balanceador, con monitoreo y reintentos | Una instancia caída no corta el servicio. La falla se detecta y se corrige sola | Más recursos y más piezas que monitorear | Medio |
| Servicio gestionado de la nube para bus y cola | Menos operación propia | Dependencia del proveedor y de su acuerdo de servicio | Medio |

**Decisión:** al menos 2 instancias por componente en cada región, con monitoreo y reintentos. **Justificación:** resuelve los puntos únicos de falla detectados en las iteraciones 1 y 2 sin depender de un tercero.

**Tácticas aplicadas:** Redundant Spare, Heartbeat, Retry, Graceful Degradation (disponibilidad).

## Decisión D: límites de consultas de los proveedores

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Sin control: los trabajadores consultan lo que haga falta | Simple | Los proveedores pueden bloquearnos al superar sus límites | Bajo |
| Un presupuesto de llamadas por minuto para cada proveedor, con espera creciente ante rechazos | Evita bloqueos. Protege la relación con el proveedor | Las consultas pueden demorarse. Hay que configurar cada límite | Medio |
| Negociar cupos mayores con cada proveedor | Menos restricciones | No depende de nosotros y no es una decisión de diseño | Alto |

**Decisión:** presupuesto de llamadas por proveedor. **Justificación:** el polling de respaldo de la iteración 2 puede generar muchas llamadas. Con prioridad por cercanía del viaje, se gastan primero las llamadas que más importan.

**Tácticas aplicadas:** Manage Resources (interoperabilidad), Bound Queue Sizes (performance).

## Instanciación

| Elemento | Responsabilidad | Interfaz |
|---|---|---|
| Enrutador global | Dirige a cada usuario a la región sana más cercana | DNS con chequeo de salud |
| Región | Conjunto completo de servicios, bus, cola y base | Réplica de todo el sistema |
| Balanceador regional | Reparte el tráfico entre las instancias de cada región | HTTP |
| Replicador de datos | Copia las escrituras de cada base hacia las otras regiones | Replicación asíncrona |
| Monitor | Detecta instancias o regiones caídas y dispara la reconfiguración | Heartbeat |
| Limitador por proveedor | Controla las llamadas por minuto a cada proveedor | permitir(proveedor) |

## Vista de despliegue

```mermaid
flowchart TB
  U["Viajeros"] --> DNS["Enrutamiento global con chequeo de salud"]
  DNS --> LB1
  DNS --> LB2
  subgraph RA["Región A"]
    LB1["Balanceador"] --> G1["API Gateway (2 o más instancias)"]
    G1 --> V1["Servicio de Viajes (2 o más instancias)"]
    V1 --> D1[("Base de viajes A")]
    W1["Trabajadores"] --> B1{{"Bus de eventos (clúster)"}}
    B1 --> V1
  end
  subgraph RB["Región B"]
    LB2["Balanceador"] --> G2["API Gateway (2 o más instancias)"]
    G2 --> V2["Servicio de Viajes (2 o más instancias)"]
    V2 --> D2[("Base de viajes B")]
    W2["Trabajadores"] --> B2{{"Bus de eventos (clúster)"}}
    B2 --> V2
  end
  D1 <-->|replicación asíncrona| D2
```

## Decisiones registradas

| Decisión | Justificación | Consecuencias |
|---|---|---|
| AD 3.1 Despliegue activo-activo en varias regiones con enrutamiento global | Cumple los 5 minutos por mes y acerca el servicio al usuario (QA-4, QA-9) | Costo y complejidad operativa altos |
| AD 3.2 Una base por región con replicación asíncrona y región de origen por usuario | Alta disponibilidad y baja latencia con pocos conflictos | Consistencia eventual: tras una conmutación pueden faltar los últimos cambios |
| AD 3.3 Al menos 2 instancias de cada componente por región con monitoreo y reintentos | Elimina los puntos únicos de falla de las iteraciones 1 y 2 | Más recursos y más piezas que monitorear |
| AD 3.4 Presupuesto de llamadas por minuto para cada proveedor | Evita bloqueos por exceso de consultas | Consultas que pueden demorarse y límites por configurar |

Supuesto: se usan dos regiones para el prototipo y el diseño, ampliable a más.

## Análisis

| Driver | Estado |
|---|---|
| QA-4 Disponibilidad | Satisfecho por diseño. A verificar con pruebas de falla en el prototipo |
| QA-9 Multi-región | Parcial: la infraestructura lo permite. Falta la internacionalización de la interfaz |
| QA-5 Escalabilidad | Satisfecho: la estructura, el bus en clúster y los trabajadores escalan |
| QA-3 Actualización en 5 minutos | Se mantiene: el límite por proveedor no excede el presupuesto de tiempo |
| QA-6 Seguridad | Parcial: falta el acceso seguro a los mails y el compartir itinerarios |
| QA-1 y QA-2 Latencias | Pendientes (iteración 4) |
| CRN-2 Analítica separada | Pendiente: falta definir cómo se consolida entre regiones |

Problemas nuevos: la consistencia eventual puede mostrar datos viejos tras una conmutación. Los datos personales viajan entre regiones, lo que puede tener implicancias legales. Ambos se tratan en la iteración 4 y en los ADRs.