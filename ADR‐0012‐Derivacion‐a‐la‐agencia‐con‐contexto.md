# ADR-0012: Derivación a la agencia de viajes con el contexto de la conversación mediante un adaptador

* Estado: aceptado
* Fecha: 2026-11-23
* Decisores: Grupo 13
* Drivers relacionados: RF-6, RF-8, QA-7, QA-8
* Iteración: Iteración 5 (página Iteracion-5 de esta Wiki)

## Contexto y planteo del problema
Cuando un caso es complejo, el asistente debe delegarlo a la agencia de viajes preferida del usuario. El enunciado pide facilitar una resolución rápida de los problemas. ¿Cómo se entrega el caso a la agencia?

## Drivers de la decisión
* RF-6: integración con la agencia preferida del usuario para resolver problemas rápido.
* RF-8: el asistente delega solo los casos complejos.
* QA-7: interoperabilidad con terceros.
* QA-8: poder sumar agencias sin cambiar el asistente.

## Opciones consideradas
* Opción A: mostrar el teléfono o el enlace de la agencia.
* Opción B: entregar el caso a la agencia con el contexto de la conversación y la reserva, mediante un adaptador, y devolver un número de caso.
* Opción C: chat en vivo integrado en tiempo real con un agente de la agencia.

## Decisión
Se elige la Opción B. El usuario no repite nada y el adaptador reutiliza el patrón de las integraciones con proveedores (ADR-0004). La Opción A pierde el contexto y obliga al usuario a repetir todo. La Opción C depende de la disponibilidad de la agencia y tiene un costo alto.

## Consecuencias
* Buenas: derivación rápida con contexto, número de caso para el seguimiento y posibilidad de sumar agencias con un adaptador nuevo.
* Malas: hay que acordar el formato de entrega con cada agencia.

## Tácticas y patrones aplicados
* Use an Intermediary y Tailor Interface (interoperabilidad).
* Patrón Adapter, igual que en ADR-0004.