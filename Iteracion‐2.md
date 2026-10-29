# Iteración 2: ingesta y actualización de reservas

## Objetivo
Garantizar que un cambio informado por una fuente externa se vea en el panel en 5 minutos como máximo (QA-3) y definir cómo se integran los proveedores externos (QA-7, RF-1, RF-3). De paso se refuerza la incorporación de nuevos transportes (QA-8).

## Elemento a refinar
El Servicio de Ingesta de Correo y el Servicio de Integración con Terceros, junto con su comunicación con el bus de eventos.

## Presupuesto de tiempo para QA-3 (supuesto nuestro)
Los 5 minutos del enunciado se reparten así: hasta 2 minutos para enterarse del cambio, hasta 1 minuto para traducirlo y procesarlo, y 2 minutos de margen para picos.

## Decisión A: cómo detectar los cambios

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Consulta periódica (polling) a cada proveedor | Simple. No depende de que el proveedor ofrezca avisos. | Con 2 millones de usuarios genera muchísimas consultas inútiles. Si el intervalo es largo, no cumple los 5 minutos. | Medio |
| Avisos del proveedor (webhooks) | El cambio llega casi al instante. Menos tráfico. | No todos los proveedores lo ofrecen. Hay que exponer un endpoint y validarlo. | Medio |
| Híbrido: webhooks cuando existen, polling cada 2 minutos como respaldo | Cubre a todos los proveedores. El respaldo detecta avisos perdidos. | Dos mecanismos que mantener. Pueden llegar eventos duplicados. | Alto |

**Decisión:** híbrido. **Justificación:** QA-3 es prioridad 1 y los proveedores no son uniformes. El polling solo no escala y los webhooks solos dejan fuera a quienes no los ofrecen. El mayor costo se justifica por la prioridad del driver. Los mails se consultan por polling, como pide el enunciado.

**Tácticas aplicadas:** Verify Message Integrity (seguridad), para validar que cada aviso viene del proveedor y no de un tercero.

## Decisión B: cómo procesar el volumen

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Un único proceso que recorre todas las casillas en orden | Muy simple | No escala: con millones de casillas supera los 5 minutos | Bajo |
| Varios trabajadores en paralelo que toman tareas de una cola, con prioridad a usuarios con viaje próximo | Escala agregando trabajadores. Los viajes cercanos se atienden primero. | Más coordinación. Hay que dimensionar la cantidad de trabajadores. | Medio |
| Un trabajador dedicado por usuario | Máximo aislamiento | Sobreingeniería: millones de procesos casi siempre ociosos | Alto |

**Decisión:** trabajadores en paralelo con cola priorizada. **Justificación:** es la única opción que escala con los picos (QA-5) y mantiene los 5 minutos. La prioridad por cercanía del viaje asegura que quien viaja hoy se entere primero.

**Tácticas aplicadas:** Introduce Concurrency, Increase Resources, Manage Work Requests y Prioritize Events (performance).

## Decisión C: cómo integrar proveedores con formatos distintos

| Alternativa | Pros | Contras | Costo |
|---|---|---|---|
| Cada servicio entiende directamente el formato de cada proveedor | Rápido de construir al principio | Cada cambio de un proveedor rompe a varios servicios. Sumar un transporte obliga a tocar todo (QA-8). | Bajo |
| Un adaptador por proveedor que traduce a un modelo común de reserva | Aísla los cambios de cada proveedor. Sumar un transporte es sumar un adaptador. | Hay que diseñar y mantener el modelo común y los adaptadores. | Medio |
| Un agregador externo de terceros | Menos desarrollo propio | Dependencia de un tercero y costo recurrente | Alto |

**Decisión:** adaptador por proveedor con modelo común. **Justificación:** el enunciado exige APIs estándar con muchos proveedores (QA-7) y prever nuevos transportes (QA-8). El adaptador es el patrón conocido para este problema.

**Patrón y tácticas aplicadas:** Adapter (patrón), Tailor Interface, Use an Intermediary y Adhere to Standards (interoperabilidad y modificabilidad).

## Instanciación

| Elemento | Responsabilidad | Interfaz |
|---|---|---|
| Receptor de avisos | Recibe los webhooks, valida su firma y los encola | POST /avisos/{proveedor} |
| Programador de consultas | Genera las tareas de polling de respaldo y de mails, con prioridad por cercanía del viaje | Encola tareas |
| Cola priorizada de tareas | Guarda las tareas pendientes | encolar(tarea, prioridad), tomar() |
| Trabajadores | Toman tareas, consultan al proveedor y llaman al adaptador | Consumen la cola |
| Adaptador de proveedor | Traduce el formato del proveedor al modelo común de reserva | traducir(mensaje) → Reserva |
| Servicio de Viajes | Descarta eventos repetidos y actualiza el viaje | Suscripto a ReservaActualizada y ReservaDetectada |

## Vista de secuencia: llega un cambio de vuelo

```mermaid
sequenceDiagram
  participant Aer as Aerolínea
  participant Rec as Receptor de avisos
  participant Ada as Adaptador del proveedor
  participant Bus as Bus de eventos
  participant Via as Servicio de Viajes
  participant Pan as Panel del viajero
  Aer->>Rec: aviso de cambio (webhook)
  Rec->>Rec: validar firma
  Rec->>Ada: traducir mensaje
  Ada-->>Rec: reserva en modelo común
  Rec->>Bus: publicar ReservaActualizada
  Bus->>Via: entregar evento
  Via->>Via: descartar si ya se procesó y actualizar el viaje
  Via-->>Pan: cambio visible
  Note over Aer,Pan: Objetivo: 5 minutos como máximo
```

## Decisiones registradas

| Decisión | Justificación | Consecuencias |
|---|---|---|
| AD 2.1 Detección híbrida: webhooks más polling de respaldo cada 2 minutos | Cubre a todos los proveedores y cumple QA-3 | Dos mecanismos y posibles eventos duplicados |
| AD 2.2 Trabajadores en paralelo con cola priorizada por cercanía del viaje | Escala con los picos (QA-5) y atiende primero a quien viaja pronto | Hay que dimensionar los trabajadores. Los viajes lejanos pueden esperar más |
| AD 2.3 Un adaptador por proveedor con modelo común de reserva | Aísla a cada proveedor y facilita sumar transportes (QA-7, QA-8) | Hay que mantener el modelo común y versionarlo |
| AD 2.4 Cada evento lleva identificador de reserva y versión para descartar duplicados | Resuelve los duplicados que genera el modo híbrido | El Servicio de Viajes debe guardar la última versión procesada |
| AD 2.5 Validar la firma de cada webhook antes de encolarlo | Evita que un tercero inyecte reservas falsas (QA-6) | Hay que guardar y rotar las claves de cada proveedor |

## Análisis

| Driver | Estado |
|---|---|
| QA-3 Actualización en 5 minutos | Satisfecho por análisis del presupuesto de tiempo. A verificar con el prototipo |
| QA-7 Interoperabilidad | Satisfecho: adaptadores y modelo común |
| QA-8 Evolucionabilidad | Satisfecho: sumar un transporte es sumar un adaptador |
| QA-5 Escalabilidad | Parcial: falta definir cómo escalan el bus y la cola |
| QA-6 Seguridad | Parcial: validación de webhooks resuelta. Falta el acceso seguro a los mails |
| QA-4 Disponibilidad | Pendiente (iteración 3) |
| QA-1 y QA-2 Latencias | Pendientes (iteración 4) |

Problemas nuevos: la cola priorizada y el bus son puntos únicos de falla, y si caen se pierden tareas y eventos. El polling puede superar los límites de consultas que imponen los proveedores. Ambos se atienden en la iteración 3.