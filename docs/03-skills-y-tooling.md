# Skills y tooling del agente

Investigación hecha el 2026-08-13 contra la **API de GitHub** (no contra blogs de SEO,
que inflan y se inventan cifras). Las estrellas son reales a esa fecha.

---

## 1. Advertencia previa: las estrellas mienten en este ecosistema

El ranking por estrellas de "agent skills" está claramente inflado y gamificado. Ejemplos
reales del top:

- `JuliusBrussee/caveman` — **98.0k ⭐** — un skill meme que hace que el agente hable como
  cavernícola para ahorrar tokens.
- `multica-ai/andrej-karpathy-skills` — **202k ⭐** — **un solo archivo** `CLAUDE.md`.

Es decir: 200k estrellas no implican 200k de sustancia. **Recomiendo por encaje con este
proyecto, no por popularidad**, y marco cuáles verifiqué leyendo su documentación.

Riesgo adicional real: un skill es instrucciones **y a veces scripts** que se ejecutan en
tu máquina y en tu sesión. Instalar un repo de skills de un desconocido es un vector de
supply chain. Por eso la lista corta de abajo se apoya en repos oficiales (Anthropic,
Supabase) o de autores identificables (Addy Osmani, Matt Pocock, Jesse Vincent).

## 2. Recomendación para ESTE proyecto

Ordenados por valor real para construir una PWA con datos sensibles, rápido y bien.

### Nivel 1 — instalar ya

| Repo | ⭐ | Para qué sirve aquí |
|---|---|---|
| [`supabase/agent-skills`](https://github.com/supabase/agent-skills) ✅ *oficial* | 2.5k | RLS, migraciones, security advisors, buenas prácticas de Postgres. **Es el que más nos importa**: el mayor riesgo del proyecto es una fuga de teléfonos por una política RLS mal puesta. |
| [`obra/superpowers`](https://github.com/obra/superpowers) ✅ *leí su doc* | 272k | Metodología completa: brainstorming → planning → TDD → code review → cierre de rama. Es literalmente lo que pediste ("ser muy bueno llevando el journey de hacer una app"). |
| [`OthmanAdi/planning-with-files`](https://github.com/OthmanAdi/planning-with-files) | 26k | Planes persistentes en archivos markdown que **sobreviven al reinicio de sesión**. Crítico aquí: este contenedor es efímero y ya perdiste el contexto de la conversación anterior. |
| [`anthropics/skills`](https://github.com/anthropics/skills) ✅ *oficial* | 169k | Base oficial (docx/pdf/xlsx ya están activos en esta sesión). |

### Nivel 2 — cuando entremos a UI

| Repo | ⭐ | Para qué |
|---|---|---|
| [`Nutlope/hallmark`](https://github.com/Nutlope/hallmark) | 25k | Skill de diseño anti-"slop de IA". Evita que la app parezca plantilla genérica. |
| [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) | 87k | Ingeniería web de producción: performance, Core Web Vitals. Directamente aplicable a nuestro presupuesto de <3s en 3G. |
| [`mattpocock/skills`](https://github.com/mattpocock/skills) | 216k | Rigor en TypeScript. |

### Nivel 3 — índices para explorar después

- [`ComposioHQ/awesome-claude-skills`](https://github.com/ComposioHQ/awesome-claude-skills) — 72k
- [`hesreallyhim/awesome-claude-code`](https://github.com/hesreallyhim/awesome-claude-code) — 52k
- [`VoltAgent/awesome-agent-skills`](https://github.com/VoltAgent/awesome-agent-skills) — 30k (1000+ skills catalogados)

### Sobre "Gentleman AI"

Busqué en la API de GitHub (`gentleman programming agents skills claude`) y **no existe un
repo notable de skills con ese nombre**. Probablemente te refieres a *Gentleman
Programming* (Alan Buscaglia), que es excelente contenido de arquitectura frontend en
español, pero no es un repo de skills con tracción. No lo incluyo.

## 3. Instalación

```bash
# Nivel 1
npx skills add supabase/agent-skills
npx skills add OthmanAdi/planning-with-files

# Superpowers va como plugin de Claude Code
/plugin install superpowers@claude-plugins-official
```

Para que **toda sesión futura** (incluidas las remotas, que arrancan en frío) los tenga,
lo instalado debe quedar versionado en el repo bajo `.claude/` y commiteado.

## 4. Skills propios de este proyecto

Más valioso que instalar 300 skills genéricos: escribir 2 específicos del dominio.

1. **`relevo-domain`** — modelo de datos, máquina de estados de un frente, convenciones de
   RLS, y reglas de copy en español colombiano para la UI. Evita que cada sesión reinvente
   nombres de tablas o rompa una política de seguridad sin darse cuenta.
2. **`relevo-deploy`** — migraciones Supabase, variables de entorno, checklist de deploy a
   Vercel y verificación de advisors antes de exponer.

Ambos se generan con el skill `skill-creator`, que ya está disponible en esta sesión.

## 5. Higiene del repo (aparte de skills)

- **`SessionStart` hook** (skill `session-start-hook`, ya disponible) para que las sesiones
  web arranquen con dependencias instaladas y el entorno listo.
- `CLAUDE.md` en la raíz con: stack, comandos, y las tres reglas duras del proyecto
  (RLS siempre activo · nada de PII en rutas públicas · presupuesto de performance).
- `/security-review` antes de cada deploy que toque políticas o datos personales.

## 6. Lo que NO recomiendo instalar

- Meta-harnesses pesados (`affaan-m/ECC`, 240k ⭐) — mucha ceremonia para un equipo de una
  persona con una emergencia en curso.
- Colecciones de 300+ skills — inflan el contexto y degradan la selección del agente.
- El flujo TDD completo de Superpowers **para la Fase 1**. Úsalo para el diseño y la
  planeación; el TDD estricto se justifica desde la Fase 2, cuando el esquema se estabilice.
  En las primeras 72h el costo de la ceremonia supera al del bug.
