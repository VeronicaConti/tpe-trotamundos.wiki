# ADR-0010: Motor de lenguaje externo que interpreta la intención sobre un catálogo de acciones permitidas

* Estado: aceptado
* Fecha: 2026-11-23
* Decisores: Grupo 13
* Drivers relacionados: RF-8, QA-10, QA-9
* Iteración: Iteración 5 (página Iteracion-5 de esta Wiki)

## Contexto y planteo del problema
El asistente virtual debe entender consultas escritas en lenguaje natural, en varios idiomas, y responder en 3 segundos o menos. Al mismo tiempo, no puede inventar datos de viajes ni ejecutar acciones por su cuenta. ¿Cómo interpreta las consultas?

## Drivers de la decisión
* QA-10: respuesta en 3 segundos o menos para el 95% de las consultas.
* QA-9: preparado para operar en varios países e idiomas.
* RF-8: consultar estado, reprogramar y resolver problemas menores.

## Opciones consideradas
* Opción A: menús y palabras clave fijas.
* Opción B: motor de lenguaje externo que solo interpreta la intención y completa datos, sobre un catálogo de acciones permitidas.
* Opción C: modelo de lenguaje propio entrenado por nosotros.

## Decisión
Se elige la Opción B. El modelo devuelve únicamente la intención y los datos pedidos, y las respuestas con datos salen siempre del Servicio de Viajes. La Opción A no entiende lenguaje natural y es difícil de internacionalizar. La Opción C tiene un costo y un tiempo demasiado altos para una startup.

## Consecuencias
* Buenas: lenguaje natural en varios idiomas, riesgo menor de respuestas inventadas y posibilidad de cambiar de proveedor.
* Malas: dependencia de un tercero, costo por consulta y latencia adicional que hay que controlar.

## Tácticas y patrones aplicados
* Tailor Interface y Abstract Common Services (interoperabilidad).
* Validate Input (seguridad).