# ADR-0007: Caché de itinerarios armados por región, actualizada por eventos

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-1, QA-2, QA-5
* Iteración: Iteración 4 (página Iteracion-4 de esta Wiki)

## Contexto y planteo del problema
El panel debe responder en 800 ms en web y mostrar el primer contenido en menos de 1,4 segundos en móvil, incluso en los picos de tráfico. Armar el itinerario consultando la base en cada pedido pone a la base en el camino crítico. ¿Cómo cumplir las latencias?

## Drivers de la decisión
* QA-1: 800 ms en web.
* QA-2: primer contenido en menos de 1,4 segundos en móvil.
* QA-5: picos dramáticos de tráfico.

## Opciones consideradas
* Opción A: armar el itinerario consultando la base en cada pedido.
* Opción B: guardar el itinerario ya armado en una caché por región y actualizarlo cuando llega un evento.
* Opción C: que el cliente guarde todo localmente y sincronice por su cuenta.

## Decisión
Se elige la Opción B. El panel es principalmente de lectura y los cambios ya llegan como eventos, por lo que la caché se puede actualizar en el mismo momento. La Opción A satura la base en los picos y la Opción C complica cada cliente y la consistencia.

## Consecuencias
* Buenas: lectura muy rápida, base aliviada en los picos y reutilización de los eventos existentes.
* Malas: hay que invalidar la caché al cambiar un viaje y puede mostrar un dato viejo durante unos segundos.

## Tácticas y patrones aplicados
* Maintain Multiple Copies of Data y Reduce Computational Overhead (performance).