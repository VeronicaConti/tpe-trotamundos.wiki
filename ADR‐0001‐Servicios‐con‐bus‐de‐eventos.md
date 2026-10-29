# ADR-0001: Servicios por responsabilidad comunicados por un bus de eventos

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-5, QA-8, CRN-1, CRN-2
* Iteración: [Iteración 1](https://github.com/VeronicaConti/tpe-trotamundos/wiki/Iteracion-1)

## Contexto y planteo del problema
Trotamundos debe soportar 2 millones de usuarios activos por semana con picos impredecibles por disrupciones de viaje, y debe poder sumar nuevos medios de transporte. Las consultas analíticas pesadas no deben afectar al panel. ¿Cómo estructurar el sistema?

## Drivers de la decisión
* QA-5: escalar ante picos de tráfico.
* QA-8: sumar transportes sin rehacer el diseño.
* CRN-1: establecer la estructura general inicial.
* CRN-2: separar la analítica pesada de la operación.

## Opciones consideradas
* Opción A: monolito en capas.
* Opción B: servicios por responsabilidad comunicados por un bus de eventos.
* Opción C: microservicios completos, uno por requerimiento y por tipo de reserva.

## Decisión
Se elige la Opción B. Desacopla la tasa de ingesta de mails de la tasa de procesamiento, permite escalar cada servicio por separado y aísla la analítica. El monolito no cumple QA-5 ni QA-8. Los microservicios completos son sobreingeniería para un equipo de dos personas y un prototipo acotado.

## Consecuencias
* Buenas: absorbe picos, cada servicio escala por separado, la analítica queda aislada, sumar un transporte es sumar un adaptador.
* Malas: más piezas que operar y entrega eventual entre servicios.

## Tácticas y patrones aplicados
* Patrón Publisher-Subscriber con event bus.
* Use an Intermediary (modificabilidad).
* Introduce Concurrency e Increase Resources (performance).