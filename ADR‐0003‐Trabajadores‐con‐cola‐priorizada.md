# ADR-0003: Trabajadores en paralelo con cola priorizada por cercanía del viaje

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-3, QA-5
* Iteración: Iteración 2 (página Iteracion-2 de esta Wiki)

## Contexto y planteo del problema
Hay que procesar los mails y cambios de millones de usuarios sin superar los 5 minutos de actualización, incluso en los picos. ¿Cómo procesar el volumen?

## Drivers de la decisión
* QA-3: actualización en 5 minutos como máximo.
* QA-5: picos dramáticos de tráfico.

## Opciones consideradas
* Opción A: un único proceso que recorre todas las casillas en orden.
* Opción B: varios trabajadores en paralelo que toman tareas de una cola, con prioridad a usuarios con viaje próximo.
* Opción C: un trabajador dedicado por usuario.

## Decisión
Se elige la Opción B. Escala agregando trabajadores y atiende primero a quien viaja pronto. La Opción A no escala y la Opción C es sobreingeniería.

## Consecuencias
* Buenas: escala con los picos y protege la experiencia de quien viaja pronto.
* Malas: hay que dimensionar la cantidad de trabajadores y los viajes lejanos pueden esperar más.

## Tácticas y patrones aplicados
* Introduce Concurrency, Increase Resources, Manage Work Requests y Prioritize Events (performance).