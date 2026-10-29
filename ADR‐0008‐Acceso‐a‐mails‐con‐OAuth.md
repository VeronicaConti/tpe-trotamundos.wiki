# ADR-0008: Acceso a los mails por autorización delegada de solo lectura

* Estado: aceptado
* Fecha: 2026-10-28
* Decisores: Grupo 13
* Drivers relacionados: QA-6, QA-7
* Iteración: Iteración 4 (página Iteracion-4 de esta Wiki)

## Contexto y planteo del problema
Trotamundos lee los mails de los usuarios para detectar reservas. El sistema procesa información personal y el enunciado exige un acceso seguro y autorizado a los correos. ¿Cómo acceder a las casillas?

## Drivers de la decisión
* QA-6: acceso seguro y autorizado a los correos.
* QA-7: interoperabilidad con proveedores de correo.
* RF-1: detección automática de reservas.

## Opciones consideradas
* Opción A: pedir el usuario y la contraseña del correo.
* Opción B: autorización delegada (OAuth) con permisos mínimos de solo lectura, tokens cifrados y revocables.
* Opción C: que el usuario reenvíe sus mails de viaje a una casilla de Trotamundos.

## Decisión
Se elige la Opción B. El usuario nunca entrega su contraseña y puede revocar el acceso en cualquier momento. La Opción A es insegura y la Opción C elimina la detección automática, que es el corazón del producto.

## Consecuencias
* Buenas: acceso mínimo, cifrado y revocable, y sin custodia de contraseñas.
* Malas: dependencia de cada proveedor de correo y necesidad de renovar los tokens.

## Tácticas y patrones aplicados
* Authenticate Actors, Authorize Actors, Limit Exposure, Encrypt Data y Revoke Access (seguridad).