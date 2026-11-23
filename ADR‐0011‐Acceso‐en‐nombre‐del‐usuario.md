# ADR-0011: El asistente accede a los datos en nombre del usuario y sin privilegios propios

* Estado: aceptado
* Fecha: 2026-11-23
* Decisores: Grupo 13
* Drivers relacionados: QA-6, CRN-3, CON-4
* Iteración: Iteración 5 (página Iteracion-5 de esta Wiki)

## Contexto y planteo del problema
El asistente consulta y modifica reservas que contienen información personal. El enunciado exige que solo las personas autorizadas accedan a los datos. ¿Con qué permisos accede el asistente?

## Drivers de la decisión
* QA-6: acceso seguro y autorizado a la información personal.
* CON-4: el asistente nunca hace algo que el usuario no podría hacer por sí mismo.
* CRN-3: proteger los datos personales en todo el sistema.

## Opciones consideradas
* Opción A: el asistente lee directamente las bases de datos.
* Opción B: el asistente llama a los servicios existentes con la sesión del propio usuario y sin privilegios propios.
* Opción C: el asistente usa una cuenta de servicio con acceso a todo.

## Decisión
Se elige la Opción B. El asistente nunca ve más de lo que ve el usuario y reutiliza los controles de acceso ya definidos. La Opción A rompe la separación entre servicios y la Opción C podría mostrar datos ajenos ante un error del asistente.

## Consecuencias
* Buenas: no se crea un camino nuevo hacia los datos y se mantiene un solo punto de control de acceso.
* Malas: cada consulta pasa por la API y suma algo de latencia.

## Tácticas y patrones aplicados
* Authenticate Actors, Authorize Actors y Limit Access (seguridad).