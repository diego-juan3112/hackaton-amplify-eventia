# 09 · Decisiones y preguntas abiertas

## Decisiones tomadas

| Decisión | Por qué |
|---|---|
| Nombre: **EventIA** | Decisión del equipo (19 dic 2026). Reemplaza a "ButacaVista" |
| Amplify Gen 3 en plan Basic | Lo exige la hackatón ("el nuevo Amplify", capa gratuita); trae Postgres, auth, Data API y servidor en un solo servicio |
| Monolito modular (una app Hono + una base) | Cuatro semanas, equipo pequeño, Gen 3 no tiene funciones sueltas |
| PWA en vez de app nativa | La entrega debe ser una web app; la PWA se instala, usa cámara y funciona sin red |
| Integridad en la base de datos (índice único parcial, checks, RLS) | La doble venta y los permisos no dependen del código del servidor |
| Ed25519 firmado en servidor y verificado en el cliente | Permite validar sin red; el diseño ya funcionó en el proyecto anterior |
| Ingresos de solo inserción con id del dispositivo | Sincronización idempotente; los repetidos se detectan, no se pierden |
| Gemelo por consulta periódica con ETag/304 | Gen 3 no tiene WebSockets; 304 ahorra cómputo y transferencia |
| Puntaje calculado en el navegador del organizador | Ahorra cómputo del plan y se recalcula solo cuando cambia la geometría |
| Escaneo de demo como archivo estático | Sale del CDN de Amplify (incluido) y no de S3 (se cobra la transferencia) |
| Un solo modelo de Bedrock (Nova Lite) | La integración de Gen 3 fija un modelo; sirve para leer planos y revisar fotos |
| MCP: el asistente aparta y la persona confirma | No se paga ni se confirma en nombre del usuario |
| Pagos simulados, eventos de muestra | Demo honesto; sin convenios ni marcas de terceros |
| Cada puerta atiende zonas distintas | Mitiga que dos celulares sin red acepten el mismo boleto |

## Preguntas abiertas (resolver en la primera semana)

- [ ] **Reutilización y nombre.** Las reglas solo piden una app original no publicada antes. El proyecto anterior se llama igual (Eventia). Preguntar en el foro de la hackatón si se permite tomar diseño o código propio previo, guardar la respuesta, y mencionar el antecedente de forma abierta en el README y el artículo. Pedir permiso escrito a los demás autores del proyecto anterior.
- [ ] ¿La Data API de Gen 3 permite lecturas sin sesión? Si no, catálogo desde Hono o JSON estático.
- [ ] ¿Cómo expone Gen 3 el usuario del JWT dentro de Postgres para escribir las políticas RLS?
- [ ] ¿Qué formato de splat carga mejor en celulares de gama media (.spz, .ksplat)? Medir con el auditorio.
- [ ] Revisar marca y dominio del nombre EventIA.
- [ ] Fecha y permiso para escanear el auditorio (antes del 22 de diciembre).

## Antecedente: proyecto anterior (Eventia original)

| Pieza | Estado allá | Qué se hace en EventIA |
|---|---|---|
| Sedes, zonas, aforo y tipos de entrada | Construido | Se adapta y se agrega la silla numerada |
| Reserva que vence a los 30 minutos | Construido | Se adapta a una silla exacta |
| Boleto con QR firmado (Ed25519) | Construido | Mismo esquema, con la silla dentro del QR |
| Validación sin conexión y sincronización | Construido | Se pasa de la app móvil al navegador |
| Detección de ingresos duplicados | Construido | Se adapta |
| Panel de aforo en vivo | Solo especificado | Se construye como gemelo vivo |
| Pago en línea | Simulado | Sigue simulado |
| Pago manual con comprobante | Construido | Después de la hackatón |
| Agenda, itinerario, avisos y agrupación de eventos | Solo especificado | Después de la hackatón |

Stack anterior → nuevo: React Native + Expo → React + PWA; NestJS → Hono; Supabase Postgres → Postgres de Amplify; JWT propio → Better Auth; SQLite del celular → IndexedDB; `expo-camera` → lector QR del navegador; Supabase Storage → S3; Jest → Vitest/Playwright.
