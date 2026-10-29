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
| ADR-0001 a ADR-0009 | Decisiones arquitectónicas en formato MADR |
| Prototipo | Alcance del prototipo, trazabilidad con la arquitectura y cómo ejecutarlo |

## Trazabilidad: atributo, iteración y ADR

| Driver | Iteración | ADRs |
|---|---|---|
| QA-5 Escalabilidad | 1 y 2 | ADR-0001, ADR-0003 |
| QA-8 Evolucionabilidad | 1 y 2 | ADR-0001, ADR-0004 |
| QA-3 Actualización en 5 minutos | 2 | ADR-0002, ADR-0003 |
| QA-7 Interoperabilidad | 2 | ADR-0002, ADR-0004 |
| QA-4 Disponibilidad | 3 | ADR-0005, ADR-0006 |
| QA-9 Multi-región e internacionalización | 3 y 4 | ADR-0005, ADR-0006 |
| QA-1 Latencia web | 4 | ADR-0007 |
| QA-2 Latencia móvil | 4 | ADR-0007 |
| QA-6 Seguridad y privacidad | 2 y 4 | ADR-0002, ADR-0008 |
| RF-7 y CRN-2 Analítica separada | 1 y 4 | ADR-0001, ADR-0009 |

## Alcance de esta primera entrega
Análisis inicial, cuatro iteraciones de ADD, ADRs y vistas arquitectónicas. El prototipo cubre RF-1 (ingesta de correo) y RF-5 (agrupación por viaje). El módulo avanzado (sistema de recomendación o asistente virtual) corresponde a la segunda entrega.