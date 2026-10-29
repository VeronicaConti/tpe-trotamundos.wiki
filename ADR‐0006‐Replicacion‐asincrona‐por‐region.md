# ADR-0006: Una base por región con replicación asíncrona y región de origen por usuario

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-4, QA-9, QA-1
* Iteración: Iteración 3 (página Iteracion-3 de esta Wiki)

## Contexto y planteo del problema
Con un despliegue activo-activo (ver ADR-0005), los datos de los viajes tienen que estar disponibles en más de una región. ¿Cómo mantener los datos entre regiones sin comprometer la disponibilidad?

## Drivers de la decisión
* QA-4: la caída de una región no debe cortar el servicio.
* QA-9: operación en varias regiones.
* QA-1: baja latencia de lectura y escritura.

## Opciones consideradas
* Opción A: una base única global.
* Opción B: una base por región con replicación asíncrona, y cada usuario con una región de origen donde escribe.
* Opción C: replicación síncrona entre regiones.

## Decisión
Se elige la Opción B. Priorizar la disponibilidad sobre la consistencia inmediata es razonable para un panel de viajes, que tolera unos segundos de datos viejos. La Opción A es un punto único de falla y la Opción C bloquea las escrituras si una región no responde, lo que contradice QA-4.

## Consecuencias
* Buenas: baja latencia, tolera la caída de una región y casi no hay conflictos porque cada usuario escribe en un solo lugar.
* Malas: consistencia eventual: tras una conmutación pueden faltar los últimos cambios.

## Tácticas y patrones aplicados
* Maintain Multiple Copies of Data (performance).
* State Resynchronization (recuperación).