# TPE Trotamundos - Grupo 13

Diseño de la arquitectura de Trotamundos aplicando el método ADD (Attribute-Driven Design).

Integrantes: Verónica Conti y Nicolás Lapenta.

## Contenido de la Wiki

| Página | Qué contiene |
|---|---|
| Analisis-inicial | Requerimientos funcionales, atributos de calidad, priorización, escenarios, drivers adicionales y diagrama de contexto |
| Iteracion-1 | Estructura general: servicios por responsabilidad con bus de eventos |
| Iteracion-2 | Ingesta y actualización de reservas: detección híbrida, trabajadores en paralelo y adaptadores |
| Iteracion-3 | Disponibilidad y multi-región: despliegue activo-activo y replicación |
| Iteracion-4 | Latencia, seguridad y analítica: caché, clientes, acceso a mails y almacén analítico |
| Iteracion-5 | Módulo avanzado: asistente virtual con derivación a la agencia de viajes |
| ADR-0001 a ADR-0013 | Decisiones arquitectónicas en formato MADR |
| Prototipo | Alcance del prototipo, trazabilidad con la arquitectura y cómo ejecutarlo |

## Trazabilidad: atributo, iteración y ADR

| Driver | Iteración | ADRs |
|---|---|---|
| QA-5 Escalabilidad | 1 y 2 | ADR-0001, ADR-0003 |
| QA-8 Evolucionabilidad | 1, 2 y 5 | ADR-0001, ADR-0004, ADR-0012 |
| QA-3 Actualización en 5 minutos | 2 | ADR-0002, ADR-0003 |
| QA-7 Interoperabilidad | 2 y 5 | ADR-0002, ADR-0004, ADR-0012 |
| QA-4 Disponibilidad | 3 y 5 | ADR-0005, ADR-0006, ADR-0013 |
| QA-9 Multi-región e internacionalización | 3, 4 y 5 | ADR-0005, ADR-0006, ADR-0010 |
| QA-1 Latencia web | 4 | ADR-0007 |
| QA-2 Latencia móvil | 4 | ADR-0007 |
| QA-6 Seguridad y privacidad | 2, 4 y 5 | ADR-0002, ADR-0008, ADR-0011 |
| RF-7 y CRN-2 Analítica separada | 1 y 4 | ADR-0001, ADR-0009 |
| RF-8 y RF-6 Asistente virtual y agencia | 5 | ADR-0010, ADR-0012 |
| QA-10 Tiempo de respuesta del asistente | 5 | ADR-0010 |
| QA-11 Disponibilidad del asistente | 5 | ADR-0013 |

## Alcance de esta entrega
Análisis inicial, cinco iteraciones de ADD, trece ADRs y vistas arquitectónicas. En la primera entrega se documentaron las iteraciones 1 a 4. En la segunda entrega se agregó el módulo avanzado elegido, la Opción B (asistente virtual), en la Iteración 5. El prototipo cubre RF-1 (ingesta de correo), RF-5 (agrupación por viaje) y RF-8 (servicio del asistente virtual).