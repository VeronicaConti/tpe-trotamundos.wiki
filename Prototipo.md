# Prototipo

El prototipo demuestra la viabilidad de la arquitectura. Está en el repositorio, en la carpeta `src`. Se construyó en dos etapas: la primera entrega cubrió el flujo de ingesta y el itinerario, y la segunda agregó el asistente virtual.

## Alcance (CON-3)

| Requerimiento | Qué hace el prototipo |
|---|---|
| RF-1 Procesamiento de correo | Recibe mails, los traduce con un adaptador por proveedor y publica el evento `ReservaDetectada` |
| RF-2 Filtros y whitelists | Ignora los mails de remitentes que no están en la lista segura |
| RF-5 Ciclo de vida del viaje | Agrupa las reservas por viaje y archiva automáticamente los viajes completados |
| RF-8 Asistente virtual (incluye RF-6) | Servicio separado que interpreta mensajes, consulta el estado del viaje, explica cambios, solicita reprogramaciones y deriva casos complejos a la agencia con el contexto de la conversación |

## Trazabilidad: arquitectura, código y decisiones

| Elemento de la arquitectura | Módulo del prototipo | Decisiones |
|---|---|---|
| Bus de eventos | `src/bus.js` | ADR-0001 |
| Servicio de Ingesta de Correo | `src/ingesta.js` | ADR-0001, ADR-0002 |
| Adaptadores de proveedores | `src/adaptadores/` | ADR-0004 |
| Modelo común de reserva | `contratos/modelo-reserva.schema.json` y `src/modelo.js` | ADR-0004 |
| Servicio de Viajes | `src/viajes.js` | ADR-0001, AD 2.4 |
| Caché de itinerarios | `src/viajes.js` | ADR-0007 |
| API Gateway | `src/gateway.js` y `contratos/openapi.yaml` | Iteración 1 |
| Servicio del Asistente | `src/asistente.js` | ADR-0011, ADR-0013 |
| Catálogo de acciones permitidas | `src/catalogo.js` | ADR-0010 |
| Motor de lenguaje (simulado) | `src/motorLenguaje.js` | ADR-0010 |
| Corte automático (Circuit Breaker) | `src/circuitBreaker.js` | ADR-0013 |
| Adaptador de la agencia | `src/agencia.js` y `contratos/caso-derivado.schema.json` | ADR-0012 |
| Composición del sistema | `src/sistema.js` | Vista de componentes de las Iteraciones 1 y 5 |

## Enfoque spec-driven

Los contratos se definieron antes que el código y están en la carpeta `contratos`:

* `modelo-reserva.schema.json`: modelo común de reserva.
* `caso-derivado.schema.json`: caso que el asistente entrega a la agencia (usuario, motivo y contexto de la conversación).
* `openapi.yaml`: contrato de la API (`GET /viajes` y `POST /asistente/mensajes`).

Las 24 pruebas verifican las decisiones: 11 de la primera entrega y 13 del asistente.

| Escenario o decisión | Qué se comprueba |
|---|---|
| ADR-0010 | Una acción fuera del catálogo no se ejecuta y se trata como mensaje no entendido |
| ADR-0011 | Pedir un viaje de otro usuario se rechaza, sin filtrar datos, y queda registrado |
| ADR-0012 | La derivación entrega a la agencia el caso con el contexto y devuelve un número de caso |
| ADR-0013 y QA-11 | Si el motor falla o tarda más que el tiempo máximo, el asistente degrada a menú fijo y el panel de viajes sigue funcionando |
| ADR-0013 | El Circuit Breaker se abre tras 3 fallos, deja de llamar al motor y se recupera |
| RF-8 | Consulta de estado, explicación de cambios, reprogramación y derivación tras 2 mensajes sin entender |

## Cómo ejecutarlo

Requiere Node.js 18 o superior. No tiene dependencias que instalar.

```
npm run demo        # procesa los mails de ejemplo y muestra los viajes y una conversación con el asistente
npm test            # ejecuta las 24 pruebas
npm run servidor    # levanta la API en http://localhost:3000
```

Con el servidor levantado se puede hablar con el asistente:

```
curl -X POST http://localhost:3000/asistente/mensajes -H "Content-Type: application/json" -d '{"usuario":"vero","texto":"cancelar y pedir un reembolso"}'
```

La respuesta deriva el caso a la agencia e informa el número de caso.

## Qué no incluye el prototipo

Queda fuera, por decisión de alcance, y se resuelve en la arquitectura documentada: webhooks y polling reales (ADR-0002), trabajadores y cola priorizada (ADR-0003), despliegue multi-región y replicación (ADR-0005 y ADR-0006), acceso real a los mails con OAuth (ADR-0008) y almacén analítico (ADR-0009).

El motor de lenguaje del prototipo es simulado, con reglas simples, y cumple el mismo contrato que uno real: recibe un texto y devuelve una intención del catálogo de acciones permitidas. El bus de eventos vive en memoria y entrega de forma sincrónica; en la arquitectura es un broker en clúster.