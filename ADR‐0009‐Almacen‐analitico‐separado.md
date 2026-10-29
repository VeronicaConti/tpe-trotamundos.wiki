# ADR-0009: Almacén analítico por región alimentado por eventos y consolidado por lotes

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: RF-7, CRN-2, QA-4
* Iteración: Iteración 4 (página Iteracion-4 de esta Wiki)

## Contexto y planteo del problema
El equipo de datos necesita consultas analíticas pesadas sobre tendencias, destinos y cancelaciones para monetizar. Esas consultas compiten por recursos con la operación del panel. ¿Cómo ejecutarlas sin afectar a los usuarios?

## Drivers de la decisión
* RF-7: analítica de datos con consultas pesadas.
* CRN-2: separar la analítica pesada de la operación.
* QA-4: la analítica no debe poner en riesgo la disponibilidad.

## Opciones consideradas
* Opción A: consultas analíticas directo sobre las bases operativas.
* Opción B: un almacén analítico por región alimentado por eventos, consolidado cada pocas horas en uno global.
* Opción C: streaming en tiempo real hacia un almacén global.

## Decisión
Se elige la Opción B. Aísla por completo la analítica de la operación y genera poco tráfico entre regiones. Los datos de monetización no necesitan estar al instante, por lo que la demora de unas horas es aceptable. La Opción A rompe CRN-2 y la Opción C tiene un costo alto para un uso que no lo requiere.

## Consecuencias
* Buenas: el panel no se ve afectado por consultas pesadas y la analítica tolera la caída de una región.
* Malas: los datos analíticos tienen unas horas de demora y hay datos duplicados que mantener.

## Tácticas y patrones aplicados
* Maintain Multiple Copies of Data (performance).
* Patrón Publisher-Subscriber: el almacén se alimenta de los eventos del bus.