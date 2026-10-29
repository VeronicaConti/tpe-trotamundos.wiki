# ADR-0005: Despliegue activo-activo en varias regiones

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-4, QA-9, QA-1, QA-2
* Iteración: Iteración 3 (página Iteracion-3 de esta Wiki)

## Contexto y planteo del problema
El sistema es de uso global y solo puede tener 5 minutos de caída no planificada por mes, lo que equivale a una disponibilidad cercana al 99,99 %. Además debe poder operar en el mercado internacional. ¿Cómo desplegarlo?

## Drivers de la decisión
* QA-4: máximo 5 minutos por mes de caída no planificada.
* QA-9: preparado para operar en varias regiones.
* QA-1 y QA-2: latencias de 800 ms en web y 1,4 segundos en móvil.

## Opciones consideradas
* Opción A: una sola región con copias en varias zonas.
* Opción B: activo-pasivo, con una región principal y otra en espera.
* Opción C: activo-activo, con varias regiones atendiendo a la vez.

## Decisión
Se elige la Opción C, con enrutamiento global por cercanía y estado de salud. La Opción A no tolera la caída de una región completa y la Opción B arriesga el presupuesto de 5 minutos en cada conmutación. El mayor costo se justifica por la prioridad del driver.

## Consecuencias
* Buenas: si una región cae, las otras absorben su tráfico casi sin corte. Cada usuario es atendido desde la región más cercana.
* Malas: costo y complejidad operativa altos, y necesidad de replicar datos entre regiones.

## Tácticas y patrones aplicados
* Heartbeat (detección de fallas).
* Redundant Spare y Reconfiguration (recuperación).