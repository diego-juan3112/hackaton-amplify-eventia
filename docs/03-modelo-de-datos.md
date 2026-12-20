# 03 · Modelo de datos

PostgreSQL 17 administrado por Amplify Gen 3. Esquema en migraciones SQL (cada una en su propia transacción). **RLS está activado por defecto**: una tabla sin políticas no devuelve filas a nadie.

## Tablas

| Tabla | Campos clave | Regla principal |
|---|---|---|
| `venues` | dueño, nombre, ciudad, escaneo, escenario, obstáculos | Solo su dueño la edita |
| `seats` | recinto, zona, fila, número, posición x/y/z, accesible | Fila y número únicos por recinto y zona |
| `seat_scores` | silla, visible, distancia, ángulo, puntaje | Se recalcula al cambiar la geometría |
| `events` | recinto, fecha, modo (silla o zona), estado | BORRADOR, PUBLICADO, EN CURSO, FINALIZADO o CANCELADO |
| `event_zones` | evento, zona, precio, aforo | Lo vendido nunca supera el aforo |
| `reservations` | evento, silla o zona, comprador, estado, vence | Una sola reserva activa por evento y silla |
| `tickets` | reserva, código, QR, clave, estado | Un boleto por reserva confirmada |
| `qr_signing_keys` | identificador, clave pública, vigencia | La clave privada nunca se guarda aquí |
| `access_records` | id del dispositivo, boleto, zona, hora corregida | Solo se inserta; nunca se edita |
| `entry_duplicates` | primer ingreso, ingreso repetido | Se crea al sincronizar |
| `seat_photos` | boleto, silla, foto, estado | Exige un ingreso válido de ese boleto |

## SQL de referencia (adaptar en las migraciones)

> Los nombres de funciones de autenticación dependen de cómo Gen 3 expone el usuario del JWT en Postgres. Confírmalo con el skill `aws-amplify` y reemplaza `app_user_id()`.

```sql
create type event_mode   as enum ('SILLA', 'ZONA');
create type event_status as enum ('BORRADOR', 'PUBLICADO', 'EN_CURSO', 'FINALIZADO', 'CANCELADO');
create type reservation_status as enum ('RESERVADA', 'CONFIRMADA', 'EXPIRADA', 'CANCELADA');
create type ticket_status as enum ('VALIDO', 'INVALIDADO');
create type photo_status  as enum ('PENDIENTE', 'APROBADA', 'RECHAZADA');

create table venues (
  id uuid primary key default gen_random_uuid(),
  owner_id text not null,
  name text not null,
  city text not null,
  scan_url text,            -- splat en estático o S3
  stage jsonb not null,     -- geometría simple del escenario
  obstacles jsonb not null default '[]',  -- columnas, barandas: cajas/cilindros
  created_at timestamptz not null default now()
);

create table seats (
  id uuid primary key default gen_random_uuid(),
  venue_id uuid not null references venues(id) on delete cascade,
  zone text not null,
  row_label text not null,
  number int not null,
  x real not null, y real not null, z real not null,   -- metros, altura de ojos incluida
  accessible boolean not null default false,
  unique (venue_id, zone, row_label, number)
);

create table seat_scores (
  seat_id uuid primary key references seats(id) on delete cascade,
  visible real not null check (visible between 0 and 1),
  distance_m real not null,
  angle_deg real not null,
  score int not null check (score between 0 and 100),
  computed_at timestamptz not null default now()
);

create table events (
  id uuid primary key default gen_random_uuid(),
  venue_id uuid not null references venues(id),
  title text not null,
  starts_at timestamptz not null,
  mode event_mode not null,
  status event_status not null default 'BORRADOR',
  is_free boolean not null default false
);

create table event_zones (
  id uuid primary key default gen_random_uuid(),
  event_id uuid not null references events(id) on delete cascade,
  zone text not null,
  price_cop int not null check (price_cop >= 0),
  capacity int not null check (capacity > 0),
  sold int not null default 0 check (sold <= capacity),
  unique (event_id, zone)
);

create table reservations (
  id uuid primary key default gen_random_uuid(),
  event_id uuid not null references events(id),
  seat_id uuid references seats(id),        -- null en modo por zona
  zone text not null,
  buyer_id text not null,
  status reservation_status not null default 'RESERVADA',
  expires_at timestamptz not null,
  created_at timestamptz not null default now()
);

-- La regla contra la doble venta vive en la base de datos
create unique index one_active_seat
  on reservations (event_id, seat_id)
  where seat_id is not null
    and status in ('RESERVADA', 'CONFIRMADA');

create table qr_signing_keys (
  kid text primary key,
  public_key bytea not null,      -- 32 bytes Ed25519
  valid_from timestamptz not null,
  valid_to timestamptz
);

create table tickets (
  id uuid primary key default gen_random_uuid(),
  reservation_id uuid not null unique references reservations(id),
  code text not null unique,      -- código único corto del boleto
  qr text not null,               -- base64url(datos) + "." + base64url(firma)
  kid text not null references qr_signing_keys(kid),
  status ticket_status not null default 'VALIDO'
);

create table access_records (
  id uuid primary key,            -- creado en el dispositivo: reenviar no duplica
  ticket_id uuid not null references tickets(id),
  event_id uuid not null references events(id),
  zone text not null,
  device_id text not null,
  scanned_at_device timestamptz not null,
  scanned_at_corrected timestamptz not null,
  synced_at timestamptz not null default now()
);

create table entry_duplicates (
  id uuid primary key default gen_random_uuid(),
  first_access_id uuid not null references access_records(id),
  repeated_access_id uuid not null references access_records(id),
  detected_at timestamptz not null default now()
);

create table seat_photos (
  id uuid primary key default gen_random_uuid(),
  ticket_id uuid not null references tickets(id),
  seat_id uuid references seats(id),
  photo_url text not null,
  status photo_status not null default 'PENDIENTE',
  created_at timestamptz not null default now()
);
```

## Transacción de reserva (modo silla)

```sql
begin;
-- 1. Liberar vencidas de esas sillas (no hay cron)
update reservations set status = 'EXPIRADA'
 where event_id = $1 and seat_id = any($2)
   and status = 'RESERVADA' and expires_at < now();
-- 2. Insertar; si choca con one_active_seat → 409 en la API
insert into reservations (event_id, seat_id, zone, buyer_id, expires_at)
select $1, s.id, s.zone, $3, now() + make_interval(mins => $4)  -- $4 = minutos de configuración (30)
  from seats s where s.id = any($2);
commit;
```

**Modo por zona:** `select … from event_zones where event_id = $1 and zone = $2 for update`, comprobar `sold + n <= capacity`, insertar y actualizar `sold` en la misma transacción.

## Políticas RLS (intención)

- `venues`, `seats`, `seat_scores`: lectura pública si el recinto tiene un evento PUBLICADO; escritura solo `owner_id = app_user_id()`.
- `events`, `event_zones`: lectura pública si PUBLICADO o EN CURSO; escritura solo el dueño del recinto.
- `reservations`, `tickets`: el comprador ve las suyas; el dueño del evento ve las de su evento.
- `access_records`, `entry_duplicates`: insertar solo el personal asignado al evento (vía Hono); leer el dueño del evento.
- `seat_photos`: insertar solo vía Hono tras comprobar el ingreso; lectura pública de las APROBADAS.
- Escrituras sensibles (reservar, confirmar, sincronizar, fotos) pasan por Hono, que actúa como el usuario reenviando su JWT para que RLS aplique.
