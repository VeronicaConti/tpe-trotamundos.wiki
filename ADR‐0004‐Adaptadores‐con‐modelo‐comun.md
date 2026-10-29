# ADR-0004: Un adaptador por proveedor con modelo común de reserva

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-7, QA-8
* Iteración: Iteración 2 (página Iteracion-2 de esta Wiki)

## Contexto y planteo del problema
Trotamundos debe integrarse con muchas aerolíneas, hoteles y rentadoras, cada una con su propio formato de datos, y debe poder sumar nuevos medios de transporte sin rehacer el diseño. ¿Cómo integrar proveedores heterogéneos?

## Drivers de la decisión
* QA-7: integración fluida con proveedores por APIs estándar.
* QA-8: prever la incorporación de nuevos medios de transporte.

## Opciones consideradas
* Opción A: cada servicio entiende directamente el formato de cada proveedor.
* Opción B: un adaptador por proveedor que traduce a un modelo común de reserva.
* Opción C: un agregador externo de terceros.

## Decisión
Se elige la Opción B. Aísla los cambios de cada proveedor y sumar un transporte nuevo es sumar un adaptador. La Opción A acopla todo el sistema a cada proveedor y la Opción C introduce una dependencia externa y un costo recurrente.

## Consecuencias
* Buenas: los cambios de un proveedor no afectan al resto, y sumar trenes o buses no obliga a tocar los servicios existentes.
* Malas: hay que diseñar, mantener y versionar el modelo común y los adaptadores.

## Tácticas y patrones aplicados
* Patrón Adapter.
* Tailor Interface, Use an Intermediary y Adhere to Standards (interoperabilidad y modificabilidad).