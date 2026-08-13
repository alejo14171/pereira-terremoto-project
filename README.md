# Relevo — coordinación de turnos en terreno

Respuesta al sismo **M7.4 del 10 de agosto de 2026** (epicentro: San José del Palmar,
Chocó). Enfoque: **Pereira y área metropolitana**.

## Qué es

Ya existen cuatro plataformas ciudadanas que cubren mapa de daños, reportes, donaciones y
reunificación familiar. **Relevo no compite con ninguna.** Ataca el hueco que ninguna
cubre: saber **quién está cubriendo qué frente de trabajo, en qué horario, y dónde va a
faltar gente mañana** — para pedir relevos antes de que el frente se quede solo.

Unidad atómica: el **frente de trabajo** (un lugar + una necesidad de personas + una
ventana horaria + un responsable). No el edificio afectado — eso ya está mapeado.

## Estado

📋 **En planeación.** Sin código todavía.

## Documentos

| Doc | Contenido |
|---|---|
| `docs/00-investigacion.md` | Investigación de contexto y precedentes ⚠️ *pendiente de recuperar* |
| [`docs/01-plan-producto.md`](docs/01-plan-producto.md) | Actores, journeys, alcance por fases, riesgos |
| [`docs/02-arquitectura.md`](docs/02-arquitectura.md) | Stack, modelo de datos, RLS, offline-first |
| [`docs/03-skills-y-tooling.md`](docs/03-skills-y-tooling.md) | Skills de agente recomendados |

## Stack previsto

Next.js (App Router) · Vercel · Supabase (Postgres + PostGIS + Storage + Realtime) ·
MapLibre GL · PWA offline-first.

## Reglas duras

1. **RLS activo en toda tabla desde el primer commit.** Hay datos personales de población
   vulnerable de por medio.
2. **Cero PII en rutas públicas.** Los teléfonos solo los ve el coordinador del frente.
3. **Presupuesto de performance:** primera carga útil < 3 s en 3G lenta.
4. **Sin muro de registro** para quien quiere ayudar.
