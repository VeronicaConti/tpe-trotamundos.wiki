# Iteración 1: estructura general del sistema

## Objetivo
Establecer la estructura general del sistema (CRN-1) y hacer posibles la escalabilidad ante picos (QA-5) y la incorporación futura de nuevos transportes (QA-8). Se atiende también la separación de la analítica pesada (CRN-2).

## Elemento a refinar
El sistema completo.

## Alternativas consideradas

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Monolito en capas | Simple de construir y desplegar. Baja latencia interna. | Todo escala junto: un pico de mails puede degradar el panel. Agregar un transporte obliga a re-desplegar todo. La analítica compite con la operación. No cumple QA-5. | Bajo |
| Servicios por responsabilidad comunicados por un bus de eventos | Absorbe picos en el bus. Cada servicio escala por separado (QA-5). La analítica queda aislada. Sumar un transporte es sumar un adaptador (QA-8). Patrón de referencia conocido. | Más piezas que operar. La entrega entre servicios es eventual. | Medio |
| Microservicios completos (un servicio por requerimiento y por tipo de reserva) | Máxima independencia de despliegue y de escalado. | Sobreingeniería para un equipo de dos personas y un prototipo. Llamadas encadenadas que suman latencia (QA-1). Complejidad operativa alta. | Alto |

## Decisión
Servicios por responsabilidad comunicados por un bus de eventos (patrón Publisher-Subscriber, con un event bus), con un API Gateway como entrada.

**Justificación:** el enunciado exige absorber picos impredecibles (QA-5) con 2 millones de usuarios activos, y el bus desacopla la tasa de ingesta de mails de la tasa de procesamiento. Separar la analítica evita que las consultas pesadas afecten al panel. El monolito falla en QA-5 y en QA-8. Los microservicios completos agregan complejidad y latencia sin un driver que lo justifique: el equipo es de dos personas y el prototipo es acotado.

**Tácticas aplicadas:** Use an Intermediary (modificabilidad), Introduce Concurrency y Increase Resources (performance y escalabilidad), Manage Work Requests (performance).

## Instanciación

| Elemento | Responsabilidad | Interfaz |
|---|---|---|
| API Gateway | Punto de entrada único para web y móvil. Autenticación y enrutamiento. | REST: /viajes, /reservas |
| Servicio de Viajes | Gestiona viajes y reservas (RF-4, RF-5) y sirve el panel. | GET /viajes/{id}, POST /reservas |
| Servicio de Ingesta de Correo | Sondea los mails, aplica filtros y whitelists y detecta reservas (RF-1, RF-2). | Publica el evento ReservaDetectada |
| Servicio de Integración con Terceros | Un adaptador por proveedor para traer reservas, cambios y cancelaciones (RF-3). | Publica el evento ReservaActualizada |
| Bus de eventos | Transporta los eventos entre servicios y absorbe los picos. | publicar(evento), suscribir(tipo) |
| Servicio de Analítica | Consume los eventos y arma su propio almacén para consultas pesadas (RF-7). | Consultas del equipo de datos |

## Vista de componentes y conectores

```mermaid
flowchart LR
  U["Viajero (web y móvil)"] --> G["API Gateway"]
  G --> S["Servicio de Viajes"]
  S --> DB[("Base de viajes")]
  I["Servicio de Ingesta de Correo"] -->|ReservaDetectada| B{{"Bus de eventos"}}
  X["Servicio de Integración con Terceros"] -->|ReservaActualizada| B
  B --> S
  B --> A["Servicio de Analítica"]
  A --> DA[("Almacén analítico")]
  I --> M["Proveedores de correo"]
  X --> P["Aerolíneas, hoteles y rentadoras"]
```

## Decisiones registradas

| Decisión | Justificación | Consecuencias |
|---|---|---|
| AD 1.1 Separar el sistema en servicios por responsabilidad: ingesta, viajes, integración y analítica | Permite escalar la ingesta y el panel por separado (QA-5) y aislar fallas | Más piezas que desplegar y operar |
| AD 1.2 Comunicar los servicios mediante un bus de eventos | Absorbe picos y desacopla productores de consumidores (QA-5, QA-3) | La entrega es eventual: el panel puede mostrar datos con unos segundos de demora |
| AD 1.3 Analítica en un servicio propio con almacén propio | Evita que las consultas pesadas afecten al panel (RF-7, CRN-2) | Datos duplicados y necesidad de replicación |
| AD 1.4 Un adaptador por proveedor externo dentro del servicio de integración | Sumar un transporte nuevo es sumar un adaptador sin tocar el resto (QA-8) | Hay que mantener varios adaptadores |

Supuesto: el equipo es de dos personas, por lo que no se llega a microservicios completos.

## Análisis

| Driver | Estado |
|---|---|
| CRN-1 Estructura general inicial | Satisfecho |
| CRN-2 Analítica separada de la operación | Satisfecho en la estructura. Falta definir cómo se replican los datos |
| QA-5 Escalabilidad | Parcial: la estructura lo permite, falta definir cómo escalan el bus y los servicios |
| QA-8 Evolucionabilidad | Parcial: falta definir la interfaz común de los adaptadores |
| QA-3 Actualización en 5 minutos | Pendiente (iteración 2) |
| QA-4 Disponibilidad | Pendiente (iteración 3) |
| QA-1 y QA-2 Latencias | Pendientes (iteración 4) |
| QA-6 Seguridad | Se trata en cada iteración |

Problemas nuevos: el bus de eventos y el API Gateway son puntos únicos de falla. Se atienden en la iteración 3.