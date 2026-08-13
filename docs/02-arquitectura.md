# Arquitectura — Relevo

Next.js (App Router) en Vercel + Supabase. PWA offline-first.

---

## 1. Stack y por qué

| Capa | Elección | Razón |
|---|---|---|
| Front | Next.js App Router + TypeScript | Server Components para que la lista pública cargue rápido en 3G |
| Hosting | Vercel | Deploy en minutos, edge, cero ops en emergencia |
| DB | Supabase Postgres + **PostGIS** | Consultas "frentes cerca de mí" nativas |
| Auth | Supabase Auth (ver §4) | — |
| Archivos | Supabase Storage | Fotos de evidencia |
| Tiempo real | Supabase Realtime | Tablero de cobertura vivo, sin polling |
| Mapa | **MapLibre GL JS** + OpenFreeMap/Protomaps | Gratis, sin API key, `.pmtiles` cacheable offline |
| PWA | Serwist (sucesor de next-pwa) | Service worker + precache |
| Offline | IndexedDB (Dexie) como *outbox* | Escribir sin señal y sincronizar al reconectar |
| UI | Tailwind + shadcn/ui | Velocidad, accesible por defecto |

**Explícitamente NO:** Google Maps (costo + sin offline), app nativa, ORM pesado
(usamos el cliente de Supabase + SQL), state manager global (Server Components + URL state).

### Restricciones de rendimiento (no negociables)
- Primera carga útil **< 3 s en 3G lenta**, < 200 KB de JS en la ruta pública.
- Fotos comprimidas **en el cliente** a ≤ 300 KB antes de subir.
- Todo lo público, renderizado en servidor y cacheado; sin JS, la lista debe leerse igual.

## 2. Modelo de datos (borrador)

```sql
create extension if not exists postgis;

-- ─── Personas y organizaciones ──────────────────────────────────────────
create table organizaciones (
  id            uuid primary key default gen_random_uuid(),
  nombre        text not null,
  tipo          text not null check (tipo in ('publica','ong','comunitaria','religiosa','educativa','otra')),
  verificada    boolean not null default false,
  created_at    timestamptz not null default now()
);

create table perfiles (
  id            uuid primary key references auth.users(id) on delete cascade,
  nombre        text not null,
  telefono      text,                      -- PII: nunca en selects públicos
  organizacion_id uuid references organizaciones(id),
  rol_global    text not null default 'voluntario'
                check (rol_global in ('voluntario','verificador','coordinador','admin')),
  created_at    timestamptz not null default now()
);

-- ─── Geografía y frentes ────────────────────────────────────────────────
create table zonas (                        -- barrio / cuadra / sector
  id            uuid primary key default gen_random_uuid(),
  nombre        text not null,
  divipola      text,                       -- código municipio, para cruzar con datasets existentes
  geom          geography(Polygon,4326)
);

create table frentes (
  id            uuid primary key default gen_random_uuid(),
  codigo        text unique not null,       -- corto y compartible: "8k2"
  nombre        text not null,
  zona_id       uuid references zonas(id),
  ubicacion     geography(Point,4326) not null,        -- exacta (restringida)
  ubicacion_aprox geography(Point,4326) not null,      -- redondeada ~150m (pública)
  direccion_ref text,                                   -- "Cra 8 con 21"
  punto_encuentro text,
  tipo          text not null check (tipo in
                  ('remocion','albergue','acopio','cocina','censo','psicosocial','logistica','otro')),
  riesgo        text not null default 'medio' check (riesgo in ('bajo','medio','alto')),
  estado        text not null default 'reportado' check (estado in
                  ('reportado','verificado','activo','pausado','atendido','cerrado')),
  coordinador_id uuid references perfiles(id),
  descripcion   text,
  ultima_actividad timestamptz not null default now(),  -- para la caducidad de 72h
  created_by    uuid references perfiles(id),
  created_at    timestamptz not null default now()
);
create index on frentes using gist (ubicacion_aprox);
create index on frentes (estado, ultima_actividad desc);

-- ─── Verificación en dos pasos (lección 19S) ────────────────────────────
create table verificaciones (
  id            uuid primary key default gen_random_uuid(),
  frente_id     uuid not null references frentes(id) on delete cascade,
  verificador_id uuid not null references perfiles(id),
  resultado     text not null check (resultado in ('confirma','desmiente','duplicado')),
  gps           geography(Point,4326),      -- dónde estaba el verificador al confirmar
  nota          text,
  created_at    timestamptz not null default now()
);

create table evidencias (
  id            uuid primary key default gen_random_uuid(),
  frente_id     uuid references frentes(id) on delete cascade,
  storage_path  text not null,
  gps           geography(Point,4326),
  tomada_por    uuid references perfiles(id),
  created_at    timestamptz not null default now()
);

-- ─── Turnos: el corazón ─────────────────────────────────────────────────
create table turnos (
  id            uuid primary key default gen_random_uuid(),
  frente_id     uuid not null references frentes(id) on delete cascade,
  inicia_at     timestamptz not null,
  termina_at    timestamptz not null,
  rol           text not null default 'general',   -- 'general','conductor','salud','cocina',...
  cupos         int  not null check (cupos > 0),
  llevar        text,                              -- "guantes, botas, agua"
  estado        text not null default 'abierto'
                check (estado in ('abierto','completo','en_curso','cerrado','cancelado')),
  created_at    timestamptz not null default now(),
  check (termina_at > inicia_at)
);
create index on turnos (frente_id, inicia_at);

create table inscripciones (
  id            uuid primary key default gen_random_uuid(),
  turno_id      uuid not null references turnos(id) on delete cascade,
  voluntario_id uuid not null references perfiles(id),
  estado        text not null default 'confirmado'
                check (estado in ('confirmado','checkin','completado','no_show','cancelado')),
  checkin_at    timestamptz,
  created_at    timestamptz not null default now(),
  unique (turno_id, voluntario_id)
);

create table bitacoras (                    -- el relevo propiamente dicho
  id            uuid primary key default gen_random_uuid(),
  turno_id      uuid not null references turnos(id) on delete cascade,
  que_se_hizo   text not null,
  que_falta     text not null,
  riesgos       text,
  autor_id      uuid not null references perfiles(id),
  created_at    timestamptz not null default now()
);

-- ─── Vista pública: sin PII, con déficit calculado ──────────────────────
create view v_cobertura as
select
  t.id as turno_id, t.frente_id, t.inicia_at, t.termina_at, t.rol, t.cupos, t.llevar,
  count(i.id) filter (where i.estado in ('confirmado','checkin','completado')) as confirmados,
  t.cupos - count(i.id) filter (where i.estado in ('confirmado','checkin','completado')) as deficit
from turnos t
left join inscripciones i on i.turno_id = t.id
where t.estado in ('abierto','completo')
group by t.id;
```

**Fase 3** añade `entregas`, `necesidades_insumo` y `censo_hogares` sobre esta misma base.

## 3. RLS — el punto más delicado

Datos personales de población vulnerable en emergencia. **RLS activo en todas las tablas
desde el primer commit**, no "después".

Principios:

1. **Público (anon):** solo `frentes` en estado `verificado|activo` con
   `ubicacion_aprox`, y `v_cobertura`. Nada más. La `ubicacion` exacta y `punto_encuentro`
   se sirven vía RPC solo a quien ya está inscrito al turno.
2. **`perfiles.telefono` nunca sale en un select público.** Solo lo ve el coordinador
   del frente al que la persona se inscribió, y los admin. Se aplica con RPC + vista, no
   confiando en que el front no lo pida.
3. **Insert abierto, update cerrado:** cualquiera puede crear un reporte o inscribirse;
   solo el coordinador del frente modifica sus turnos.
4. **Verificar** requiere `rol_global in ('verificador','coordinador','admin')`.
5. Todo cambio de estado de frente queda en un `audit_log` con autor y timestamp.

> Antes de exponer la app: correr los **Supabase security advisors** y revisar que ninguna
> tabla quede sin política. Una fuga de teléfonos de damnificados sería un daño real a
> personas reales, no un bug.

**Habeas Data (Ley 1581 de 2012):** texto de consentimiento en el punto de captura,
finalidad limitada a coordinación de la emergencia, responsable identificado, y política
de borrado a los 90 días. Menores de edad: no capturar datos sin representante.

## 4. Autenticación — decisión pendiente

| Opción | Fricción | Costo | Veredicto |
|---|---|---|---|
| OTP por SMS (Twilio) | Media | ~$0.05/msg, se dispara con 1.000 vol/día | Solo para coordinadores |
| Magic link por email | Media | Gratis | Bien para coordinadores/verificadores |
| **Sesión anónima + celular como dato** | **Mínima** | Gratis | **Recomendado para voluntarios** |

**Propuesta:** dos niveles.
- *Voluntario* → `signInAnonymously()` + nombre y celular como campos. Sin contraseña,
  sin verificación. Se apunta en 30 segundos. El celular se valida socialmente (el
  coordinador lo llama).
- *Coordinador / verificador* → magic link por email. Son pocos y sí justifican el paso.

Riesgo asumido: inscripciones falsas. Mitigación: el coordinador marca `no_show` y el
tablero muestra confirmados vs. llegados reales, así el déficit se corrige solo.

## 5. Offline-first

El terreno no tiene señal. La app debe **escribir sin red**.

```
Acción del usuario
   ↓
Escribe en IndexedDB (Dexie) → UI optimista, se ve aplicada YA
   ↓
Outbox queue  ──(al recuperar red)──> Supabase
   ↓
Reconciliación: last-write-wins por campo + banner "sincronizado hace X"
```

- Service worker (Serwist): precache del shell + tiles del mapa de Pereira.
- Basemap `.pmtiles` recortado al área metropolitana ≈ pocos MB, cacheable.
- Fotos: se guardan en IndexedDB como blob y suben cuando haya red.
- **Indicador de frescura siempre visible.** En emergencia, un dato viejo presentado como
  actual es peor que no tener dato.

## 6. Estructura del repo

```
app/
  (publico)/            → lista + mapa de frentes, detalle, "me apunto"   [SSR, sin auth]
  (coord)/              → tablero de cobertura, crear frente/turnos, bitácora
  api/                  → route handlers (link corto, share de WhatsApp, webhooks)
components/
lib/
  supabase/             → clientes server/browser, tipos generados
  offline/              → dexie, outbox, sync
  geo/                  → utilidades PostGIS/MapLibre
supabase/
  migrations/           → SQL versionado (fuente de verdad del schema)
  seed.sql
docs/
```

## 7. Orden de construcción (Fase 1)

1. `supabase/migrations` con el schema de arriba + RLS + seed de 1 frente real
2. Ruta pública `/` : lista de frentes con déficit (SSR, sin JS)
3. `/f/[codigo]` : detalle + "me apunto" (única mutación del MVP)
4. `/coord` : crear frente + turnos, tablero de cobertura
5. Botón "Pedir relevo" → texto pre-armado + link corto
6. Bitácora de cierre
7. Mapa (MapLibre) — **al final**: la lista ordenada por distancia ya resuelve el 80%

> El mapa es lo que más ilusión hace y lo que menos decide. Un coordinador con el celular
> al 15% quiere una lista, no un mapa.
