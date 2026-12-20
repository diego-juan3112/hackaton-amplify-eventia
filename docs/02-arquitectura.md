# 02 · Arquitectura

## Estilo

**Monolito modular serverless** sobre AWS Amplify Gen 3: una sola app (frontend estático + Hono en `/api/*`) y una sola base PostgreSQL. Más un **cliente PWA offline-first** para la puerta. Sin microservicios.

```
 Comprador / Organizador        Celular de puerta              Asistentes de IA
 (React + visor 3D)             (copia local, valida sin red)  (Claude, ChatGPT…)
        │   │   │                        │                            │ MCP
        ▼   ▼   ▼                        ▼                            ▼
 ┌───────────────────────────── AWS Amplify Gen 3 · plan Basic ─────────────────────────────┐
 │  Hosting y CDN        Data API (PostgREST)       Hono en /api            Better Auth     │
 │  (web estática,       (lecturas públicas)        (reserva, QR, puerta,   (cuentas y      │
 │   escaneo de demo)                                gemelo, MCP, IA)        roles)         │
 │                       └──────────────► PostgreSQL 17 + RLS ◄──────────────┘              │
 │                                       (sillas, boletos, ingresos)                        │
 └──────────────────────────────────────────────────────────────────────────────────────────┘
                     │ se cobran por uso                      │
                     ▼                                        ▼
            Amazon Bedrock (Nova Lite)                 Amazon S3
            lee el plano, revisa fotos                 escaneos, planos y fotos subidas
```

## Patrones por capa

| Capa | Patrón | Aplicación |
|---|---|---|
| Frontend | SPA con tres papeles y carga diferida | El visor 3D solo se descarga al abrir la vista de silla; el demo cambia de papel con un botón |
| Puerta | Offline-first, outbox, idempotencia | Paquete de puerta en IndexedDB; cada ingreso con id del dispositivo, se encola y se sincroniza sin duplicarse |
| Boletos | Firma en servidor, verificación en cliente | Hono firma con la clave privada; la puerta verifica con claves públicas del paquete; `k` permite rotar claves |
| Concurrencia | Restricción en la base de datos | Índice único parcial + transacción; en modo por zona `SELECT … FOR UPDATE` sobre `event_zones` |
| Ingresos | Registro de solo inserción + modelo de lectura derivado | `access_records` nunca se edita; el gemelo es una consulta sobre ese registro (CQRS liviano) |
| Seguridad | Autorización en la base de datos | RLS + roles de Better Auth; el personal de puerta solo ve su evento |
| IA | Salida estructurada con humano en el ciclo | Bedrock recibe la foto del plano y devuelve JSON con el esquema de sillas; el organizador corrige |
| Agentes | MCP sin estado sobre HTTP | `POST /api/mcp`; buscar es público; apartar devuelve un enlace que la persona confirma |

## Flujos clave

### 1. Publicar un recinto (organizador)
1. Sube el escaneo (Gaussian splat, .spz/.ksplat/.ply) y la foto del plano a S3.
2. `POST /api/venues/:id/plan` → Hono llama a Bedrock (Converse con imagen, salida forzada por esquema) → grilla JSON de zonas, filas y sillas.
3. El organizador corrige la grilla y la alinea sobre el 3D en el navegador.
4. El navegador calcula el puntaje de cada silla (ver `06-puntaje-de-vista.md`).
5. `PUT /api/venues/:id/seats` guarda sillas y puntajes.

### 2. Comprar (comprador)
1. `POST /api/events/:id/reservations` → en una transacción: expira las reservas vencidas de esas sillas, inserta la nueva (vence a los 30 min). Si choca con el índice único → **409**.
2. `POST /api/reservations/:id/confirm` → pago simulado → emite el boleto con QR firmado.

### 3. Entrar (puerta)
1. Con red: `GET /api/events/:id/gate-package` → boletos, ingresos previos y claves públicas → IndexedDB.
2. Sin red: escanea → verifica firma, evento, estado, día, zona y que no haya otro ingreso hoy → **guarda el ingreso local antes de mostrar VÁLIDO**.
3. Al volver la red: `POST /api/events/:id/gate-sync` sube los ingresos y baja los de otras puertas. Los choques se registran en `entry_duplicates`.

### 4. Comprobar (comprador)
`POST /api/tickets/:id/photo` solo acepta la foto si ese boleto tuvo un ingreso válido. Opcional: Bedrock revisa que la foto muestre el escenario; Rekognition difumina rostros.

### 5. Gemelo vivo
`GET /api/events/:id/twin` devuelve un **bitset** compacto de sillas ocupadas (dueño) o el aforo por zona (público), con **ETag**: si no cambió, responde 304. El cliente consulta cada 5 a 10 s solo mientras el evento está EN CURSO y la pestaña está visible.

## Límites de Gen 3 y cómo se rodean

| Límite | Solución |
|---|---|
| Sin WebSockets ni tiempo real | Consultas periódicas con ETag/304, pausadas si la pestaña no está visible |
| Sin cron ni funciones sueltas | Las reservas vencidas se liberan dentro de la siguiente transacción de reserva; el ping diario corre en GitHub Actions |
| Cupo mensual Basic: 5 vCPU-horas (incluye compilaciones) y 100 BCU-horas por backend | Desarrollo local en Docker, pocos despliegues, catálogo estático, gemelo con 304, revisión diaria del consumo en la consola |
| El backend se duerme tras 5 min sin uso y se pausa tras 7 días | La primera carga sale de archivos estáticos; ping diario durante el juzgamiento |
| Base de datos de 1 GiB por rama en Basic | Fotos y escaneos en S3 o estáticos, nunca en la base |
| El S3 conectado y Bedrock no los cubre el plan | Escaneo de demo como archivo estático (sale del CDN de Amplify); IA con límite de uso; alerta de AWS Budgets |

## Servicios

**Dentro del plan Amplify Gen 3:** hosting y CDN, cómputo Hono, PostgreSQL 17 + RLS, Better Auth, Data API, entornos `preview`/`production`.

**AWS por uso:** Amazon Bedrock (Nova Lite), Amazon S3, CloudWatch Logs (Amplify envía los logs; 5 GB/mes gratis), AWS Budgets. Opcionales: Amazon Rekognition (rostros), Amazon SES (boleto por correo), SSM Parameter Store / Secrets Manager (clave de firma).

**Externos:** Scaniverse o Polycam (escaneo), React Three Fiber + drei + visor de splats, `@noble/ed25519`, Workbox, Dexie, `qrcode`, zxing/qr-scanner, SDK de MCP en TypeScript, Zod, Kiro, GitHub + Actions, Vitest, Playwright.

## Detalles de navegador para la puerta

- BarcodeDetector no está en todos los navegadores (por ejemplo Safari): usar zxing o qr-scanner de respaldo.
- Safari puede borrar el almacenamiento de un sitio poco usado: la puerta usa la app instalada y pide `navigator.storage.persist()`. Mostrar "dispositivo listo" solo si el paquete está completo.
- Corregir la hora del dispositivo con el desfase medido al descargar el paquete (`access_records.hora corregida`).
