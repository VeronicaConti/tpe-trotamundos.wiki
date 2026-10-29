# Prototipo

El prototipo demuestra la viabilidad de la arquitectura con un alcance acotado (CON-3). El código está en la rama principal del repositorio.

## Alcance

| Requerimiento | Qué hace el prototipo |
|---|---|
| RF-1 Procesamiento de correo | Recibe mails, los traduce con un adaptador por proveedor y publica el evento ReservaDetectada |
| RF-2 Filtros y whitelists | Ignora los mails de remitentes que no están en la lista segura |
| RF-5 Ciclo de vida del viaje | Agrupa las reservas por viaje y archiva automáticamente los viajes completados |

## Trazabilidad con la arquitectura

| Elemento de la arquitectura | Módulo | Decisiones |
|---|---|---|
| Bus de eventos | src/bus.js | ADR-0001 |
| Servicio de Ingesta de Correo | src/ingesta.js | ADR-0001, ADR-0002 |
| Adaptadores de proveedores | src/adaptadores/ | ADR-0004 |
| Modelo común de reserva | contratos/modelo-reserva.schema.json y src/modelo.js | ADR-0004 |
| Servicio de Viajes | src/viajes.js | ADR-0001, AD 2.4 |
| Caché de itinerarios | src/viajes.js | ADR-0007 |
| API Gateway | src/gateway.js y contratos/openapi.yaml | Iteración 1 |

## Enfoque spec-driven
Los contratos de la carpeta contratos/ se definieron antes que el código: el modelo común de reserva y la API (GET /viajes). Las 11 pruebas de test/prototipo.test.js verifican las decisiones: modelo común, whitelist, deduplicación por versión, agrupación y archivado, invalidación de la caché y el contrato de la API.

## Cómo ejecutarlo
Requiere Node.js 18 o superior y no tiene dependencias.

- `npm run demo`: procesa los mails de ejemplo y muestra los viajes.
- `npm test`: ejecuta las pruebas.
- `npm run servidor`: levanta la API en http://localhost:3000/viajes?usuario=vero

## Qué no incluye
Webhooks y polling reales, trabajadores con cola priorizada, despliegue multi-región, acceso a mails con OAuth, almacén analítico y el módulo avanzado de la segunda entrega. El bus de eventos del prototipo vive en memoria y es sincrónico; en la arquitectura es un broker en clúster.