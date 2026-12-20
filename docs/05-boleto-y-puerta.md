# 05 · Boleto y puerta

## Formato del QR

`base64url(datos) + "." + base64url(firma)`. No lleva nombre, documento ni correo.

| Dato | Contenido |
|---|---|
| `v` | Versión del formato |
| `k` | Identificador de la clave |
| `c` | Código único del boleto |
| `e` | Evento |
| `z` | Zonas permitidas |
| `d` | Días válidos |
| `i` | Momento de emisión |
| `s` | Silla (nuevo frente al proyecto anterior) |

La firma Ed25519 cubre el prefijo `EVENTIA-QR-v1`, un byte nulo y los datos.

> Si el proyecto anterior del equipo usó el mismo prefijo, cámbialo (por ejemplo `EVENTIA-AYI-QR-v1`) para que ningún boleto viejo valide en esta app.

```ts
const PREFIX = new TextEncoder().encode('EVENTIA-QR-v1\0');
const msg = concat(PREFIX, payloadBytes);           // payloadBytes = JSON canónico
const sig = await ed.signAsync(msg, privateKey);    // en Hono, clave desde variable de entorno
const qr = `${b64url(payloadBytes)}.${b64url(sig)}`;
// En la puerta: ed.verifyAsync(sig, msg, publicKeys[payload.k])
```

## Verificación en la puerta (en este orden)

1. La firma es auténtica y el boleto es de este evento.
2. El boleto no está invalidado ni vencido.
3. Hoy es un día válido y la zona está incluida.
4. No tiene otro ingreso hoy.

Si todo se cumple, **guarda el ingreso en la copia local antes de mostrar VÁLIDO**. Cada ingreso lleva un id creado en el celular, así que reenviarlo no lo duplica. Si falla, muestra RECHAZADO y la causa (firma inválida, otro evento, invalidado, día o zona no válidos, ya usado).

## Copia local (IndexedDB con Dexie)

- `package`: evento, zonas, claves públicas, desfase de reloj, fecha de descarga.
- `tickets`: código, estado, zonas, días.
- `accesses`: ingresos (propios y de otras puertas), con bandera `pendingSync`.
- Service worker (Workbox) guarda la app para abrirla sin red.
- `navigator.storage.persist()` al preparar el dispositivo; mostrar "dispositivo listo" solo con el paquete completo.

## Sincronización

- Al volver la red y cada N segundos con red: enviar `pendingSync`, recibir `otherAccesses`, mover el cursor.
- El servidor inserta por `id` (idempotente) y, si el boleto ya tenía ingreso, crea `entry_duplicates`.

## Límite conocido

Dos celulares sin red pueden aceptar el mismo boleto. Se detecta al sincronizar; por eso **cada puerta atiende zonas distintas**.

## Pruebas obligatorias

- Un QR con un solo byte alterado no pasa la verificación.
- Valida en modo avión tras recargar la página.
- Ningún ingreso se pierde ni se repite tras sincronizar varias veces.
- Dos intentos de reserva simultáneos sobre la misma silla dejan una sola venta.
