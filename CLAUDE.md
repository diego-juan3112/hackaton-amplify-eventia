# EventIA

Entrada para la hackatón **AWS Amplify Your Ideas** (cierre: 15 de enero de 2027, 11:59 p. m. PT = 2:59 a. m. del 16 en Colombia). Envío interno: **13 de enero de 2027**.

**Una línea:** mira tu silla en 3D antes de comprar, entra al evento aunque no haya internet y confirma después que la vista era cierta.

Categoría elegida: `#commercial-potential`. Ciudad piloto: Manizales, Colombia. Primer cliente: quien coordina un teatro o auditorio de 100 a 1.000 sillas.

## Lee esto primero

La especificación completa está en `docs/`. Antes de tocar un área, lee su documento:

- @docs/01-producto.md — qué es, usuarios, módulos, recorrido del demo, qué queda fuera
- @docs/02-arquitectura.md — arquitectura, patrones, flujos y límites de Amplify Gen 3
- @docs/03-modelo-de-datos.md — tablas, reglas y SQL de referencia
- @docs/04-api.md — rutas del servidor y contratos
- @docs/05-boleto-y-puerta.md — formato del QR, firma Ed25519, validación sin conexión y sincronización
- @docs/06-puntaje-de-vista.md — fórmula del puntaje por silla
- @docs/07-plan-y-tareas.md — frentes, 15 tareas con dependencias, fechas y planes de emergencia
- @docs/08-hackathon.md — reglas, requisitos de entrega, criterios y competidores
- @docs/09-decisiones.md — decisiones tomadas, su porqué y preguntas abiertas

## Reglas que no se negocian

1. **La app debe estar en vivo y responder en su URL pública** desde el envío hasta el fin del juzgamiento (16 de enero a 12 de febrero de 2027, más la semana de ajustes de finalistas). Si no responde, no pasa a juzgamiento. Nada que ponga en riesgo `production` se despliega sin probarse en `preview`.
2. **Todo se construye sobre el nuevo AWS Amplify (Gen 3), plan gratuito Basic**, usando el skill `aws-amplify` del AWS Agent Toolkit. Guarda evidencia de su uso en `docs/hackathon-proof/` (capturas, comandos, commits).
3. **Repositorio y código nuevos.** EventIA es una app nueva. El proyecto anterior del equipo (también llamado Eventia, en NestJS + Supabase + Expo) es solo referencia de diseño: no copies archivos de ese repositorio sin que el equipo lo apruebe, y nunca lo presentes como esta app.
4. **Licencia OSI** en el repositorio público (MIT por defecto).
5. **Demo público sin login.** Un botón cambia de papel (comprador, puerta, organizador). El evaluador automático y los jueces deben recorrer todo sin crear cuenta.
6. **Pagos simulados y eventos de muestra.** Nada de marcas, logos o música de terceros en la app ni en el video.
7. **Cuida el cupo del plan Basic** (5 vCPU-horas de cómputo incluyendo compilaciones, 100 BCU-horas de backend por mes). Desarrolla en local con Docker y despliega a `production` solo al cerrar hitos.

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | React + Vite + TypeScript, PWA (Workbox) |
| 3D | React Three Fiber + drei + visor de Gaussian splats para Three.js |
| Servidor | Hono bajo `/api/*` con el adaptador Node.js de Amplify Gen 3 |
| Base de datos | PostgreSQL 17 administrado por Amplify, migraciones SQL, row-level security |
| Autenticación | Better Auth administrado por Amplify |
| Lecturas públicas | Data API compatible con PostgREST (si permite lectura sin sesión; si no, Hono o JSON estático) |
| Copia local de la puerta | IndexedDB (Dexie) + service worker |
| Firma de boletos | Ed25519 con `@noble/ed25519` |
| QR | `qrcode` para generar; BarcodeDetector con respaldo en zxing o qr-scanner para leer |
| IA | Amazon Bedrock vía la integración de Amplify (Amazon Nova Lite, multimodal) |
| Archivos | Amazon S3 conectado (uploads); el escaneo del recinto de demo va como archivo estático |
| Agentes | Servidor MCP sin estado en `POST /api/mcp` (SDK oficial de MCP en TypeScript + Zod) |
| Pruebas | Vitest, Playwright |
| CI | GitHub Actions (pruebas, ping diario para que el backend no se pause) |

## Comandos (verifica la sintaxis exacta con el skill `aws-amplify`)

```bash
aws agent-toolkit add-skill --skill-name aws-amplify   # instalar el skill (actualiza la AWS CLI antes)
aws amplifygen3 local init --type fullstack            # crear el proyecto
aws amplifygen3 local migration create                 # nueva migración SQL
aws amplifygen3 local run                              # entorno local en Docker (Postgres, auth, gateway)
aws amplifygen3 create --name eventia                  # crear la app en AWS
aws amplifygen3 deploy                                 # desplegar a preview
aws amplifygen3 promote                                # pasar el despliegue a production
aws amplifygen3 rollback                               # volver al despliegue anterior (no revierte la base de datos)
aws amplifygen3 logs get --deployment-id <id>          # registros de un despliegue
aws amplifygen3 backend resume                         # reanudar un backend pausado
```

La configuración vive en `amplify.jsonc`. Bedrock se conecta como integración y Amplify inyecta `BEDROCK_MODEL_ID` y `BEDROCK_REGION`.

## Convenciones

- TypeScript estricto en todo. Esquemas compartidos con Zod en `packages/shared` (o `src/shared`), usados por el cliente, Hono y el MCP.
- Los valores numéricos del dominio (minutos de reserva, pesos del puntaje, intervalo del gemelo) son **configuración**, no constantes dentro del código.
- Las reglas de integridad viven en la base de datos (índices únicos, restricciones, RLS). El código del servidor no es la única defensa.
- Cada ingreso de puerta lleva un `id` creado en el dispositivo (UUID) y es idempotente.
- La clave privada de firma solo existe en variables de entorno del servidor. Nunca en el repo, en la base de datos ni en el cliente.
- El QR no lleva nombre, documento ni correo.
- Ramas por tarea (`tarea/07-boleto-qr`), PR con revisión de otra persona, pruebas en verde antes de fusionar.
- Textos de la interfaz en español; video y artículo en inglés o con subtítulos en inglés.

## Qué no hacer

- No agregues WebSockets, colas ni funciones programadas: Gen 3 no los tiene. Usa consultas periódicas y lógica dentro de transacciones (ver `docs/02-arquitectura.md`).
- No calcules el puntaje de vista en el servidor: se calcula en el navegador del organizador y se guarda.
- No agregues módulos fuera del alcance (racha, postales, PULEP, agente de itinerario, hospedaje, comida) sin acuerdo del equipo.
- No uses datos o imágenes reales de boleteras, artistas o de la Feria de Manizales.
