# ADR-0002: Detección híbrida de cambios con webhooks y polling de respaldo

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-3, QA-7, QA-6
* Iteración: Iteración 2 (página Iteracion-2 de esta Wiki)

## Contexto y planteo del problema
Un cambio informado por una fuente externa debe verse en el panel en 5 minutos como máximo. Los proveedores no son uniformes: algunos ofrecen avisos y otros no. ¿Cómo detectar los cambios a tiempo?

## Drivers de la decisión
* QA-3: actualización visible en 5 minutos como máximo.
* QA-7: integración con muchos proveedores por APIs estándar.
* QA-6: evitar que un tercero inyecte reservas falsas.

## Opciones consideradas
* Opción A: consulta periódica (polling) a cada proveedor.
* Opción B: avisos del proveedor (webhooks).
* Opción C: híbrido, con webhooks cuando existen y polling cada 2 minutos como respaldo.

## Decisión
Se elige la Opción C. Cubre a todos los proveedores y el respaldo detecta los avisos perdidos. El polling solo no escala con 2 millones de usuarios y los webhooks solos dejan fuera a quienes no los ofrecen. Los mails se consultan por polling, como pide el enunciado.

## Consecuencias
* Buenas: cumple QA-3 con cobertura total de proveedores.
* Malas: dos mecanismos que mantener y posibles eventos duplicados, que se resuelven con identificador y versión por evento.

## Tácticas y patrones aplicados
* Verify Message Integrity (seguridad), validando la firma de cada webhook.