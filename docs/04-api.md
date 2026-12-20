# 04 · API (Hono en `/api/*`)

Todas las entradas y salidas se validan con esquemas Zod compartidos. Errores con forma `{ "error": { "code": "...", "message": "..." } }`.

| Ruta | Quién | Qué hace |
|---|---|---|
| `POST /api/venues/:id/plan` | Organizador | Lee la foto del plano con Bedrock y propone sillas |
| `PUT /api/venues/:id/seats` | Organizador | Guarda la grilla corregida y los puntajes |
| `POST /api/events/:id/reservations` | Comprador | Aparta sillas; **409** si ya no están |
| `POST /api/reservations/:id/confirm` | Comprador | Pago simulado y emisión del boleto |
| `GET /api/events/:id/gate-package` | Puerta | Boletos, ingresos y claves públicas |
| `POST /api/events/:id/gate-sync` | Puerta | Recibe ingresos y devuelve los de otras puertas |
| `GET /api/events/:id/twin` | Organizador y público | Sillas ocupadas para el dueño; solo zonas para el público |
| `POST /api/tickets/:id/photo` | Comprador | Recibe la foto si hubo ingreso |
| `POST /api/mcp` | Asistentes de IA | `buscar_eventos`, `comparar_sillas`, `apartar_silla` |

## Contratos (borrador)

### `POST /api/venues/:id/plan`
Entrada: `{ "planImageKey": "s3/key.jpg" }`
Salida: `{ "zones": [{ "name": "A", "rows": [{ "label": "10", "seats": [{ "number": 14, "x": 0, "y": 0 }] }] }], "confidence": 0.0-1.0, "warnings": ["fila 12 ilegible"] }`
Notas: Bedrock Converse con la imagen y un esquema forzado (tool use) para que la salida sea JSON válido. Límite de uso por usuario. Nunca publica: solo propone.

### `PUT /api/venues/:id/seats`
Entrada: `{ "seats": [{ "zone": "B", "row": "10", "number": 14, "x": 3.2, "y": 1.1, "z": 9.8, "accessible": false, "score": { "visible": 0.95, "distanceM": 14, "angleDeg": 10, "score": 93 } }] }`

### `POST /api/events/:id/reservations`
Entrada: `{ "seatIds": ["uuid"] }` o `{ "zone": "B", "quantity": 2 }`
Salida 201: `{ "reservationIds": ["uuid"], "expiresAt": "2027-01-09T23:30:00Z" }`
Salida 409: `{ "error": { "code": "SEAT_TAKEN", "seatIds": ["uuid"] } }`

### `POST /api/reservations/:id/confirm`
Salida: `{ "ticketId": "uuid", "code": "EVT-7K2Q", "qr": "<base64url>.<base64url>" }`

### `GET /api/events/:id/gate-package`
Salida: `{ "event": {...}, "zones": [...], "keys": [{ "kid": "k1", "publicKey": "<base64url>" }], "tickets": [{ "code": "...", "status": "VALIDO", "zones": ["B"], "days": ["2027-01-09"] }], "accesses": [{ "id": "uuid", "code": "...", "at": "..." }], "serverTime": "..." }`
`serverTime` sirve para calcular el desfase del reloj del dispositivo.

### `POST /api/events/:id/gate-sync`
Entrada: `{ "deviceId": "...", "since": "cursor", "accesses": [{ "id": "uuid-del-dispositivo", "ticketCode": "...", "zone": "B", "scannedAtDevice": "...", "scannedAtCorrected": "..." }] }`
Salida: `{ "accepted": ["uuid"], "duplicates": [{ "accessId": "uuid", "firstAccessId": "uuid" }], "otherAccesses": [...], "cursor": "..." }`
Idempotente por `id`.

### `GET /api/events/:id/twin`
Dueño: `{ "version": "etag", "seatBitset": "<base64>", "zones": [{ "zone": "A", "inside": 90, "capacity": 100 }], "duplicates": 1, "lastSync": [{ "device": "Puerta 2", "at": "..." }] }`
Público: solo `zones`. Responde **304** con `If-None-Match` si no cambió.

### `POST /api/tickets/:id/photo`
Entrada: multipart o `{ "imageKey": "s3/key.jpg" }`. **403** si el boleto no tiene un ingreso válido.

### `POST /api/mcp` (MCP sin estado, Streamable HTTP)
- `buscar_eventos({ texto, fecha?, gratis? })` → eventos públicos.
- `comparar_sillas({ eventoId, zona?, presupuesto?, cantidad? })` → sillas libres ordenadas por puntaje.
- `apartar_silla({ eventoId, sillaIds })` → devuelve un enlace de confirmación; la persona termina en la web (el asistente no paga ni confirma por ella).
