# ADR-0013: Asistente como servicio separado con corte automático y menú fijo como degradación

* Estado: aceptado
* Fecha: 2026-11-23
* Decisores: Grupo 13
* Drivers relacionados: QA-11, QA-4, QA-8
* Iteración: Iteración 5 (página Iteracion-5 de esta Wiki)

## Contexto y planteo del problema
El asistente depende de un motor de lenguaje externo que puede fallar o tardar. El panel de viajes es el núcleo del producto y debe seguir disponible aunque el asistente falle. ¿Cómo se aísla el asistente y qué hace cuando el motor no responde?

## Drivers de la decisión
* QA-11: el asistente degrada en menos de 5 segundos sin afectar al panel.
* QA-4: disponibilidad global del sistema.
* QA-8: sumar el módulo sin modificar los servicios existentes.

## Opciones consideradas
* Opción A: el asistente dentro del Servicio de Viajes.
* Opción B: servicio separado suscripto al bus, con tiempo máximo y corte automático hacia el motor, y un menú fijo como alternativa.
* Opción C: dos proveedores de motor de lenguaje funcionando en paralelo.

## Decisión
Se elige la Opción B. El tiempo máximo hacia el motor es de 2 segundos. Si falla repetidamente, el corte automático (Circuit Breaker) evita insistir y el asistente ofrece un menú de opciones fijas y la derivación a la agencia. La Opción A puede tirar abajo el panel y la Opción C tiene un costo y una complejidad altos.

## Consecuencias
* Buenas: la falla queda aislada, el panel sigue funcionando y el asistente se puede escalar por separado.
* Malas: una pieza más que operar y una experiencia reducida mientras dura la degradación.

## Tácticas y patrones aplicados
* Monitor y Exception Detection (detectar fallas).
* Graceful Degradation y Retry (recuperación).