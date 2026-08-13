# Plan de producto — "Relevo"

> Coordinación de turnos y frentes de trabajo para la respuesta al sismo M7.4 del 10 de agosto de 2026.
> Estado: propuesta para validar. Fecha: 2026-08-13 (día 3 post-evento).

---

## 1. El encuadre: qué NO vamos a construir

Ya existen cuatro plataformas ciudadanas (mapadelterremoto.com, terremotocolombia.co,
cuidarcolombia, Colombia Te Busca). Entre ellas cubren **mapa de daños, reportes
ciudadanos, donaciones verificadas y reunificación familiar**.

**Anti-objetivos explícitos** (si algo de esto aparece en el backlog, es señal de que
nos desviamos):

| No hacer | Por qué |
|---|---|
| Otro mapa de daños | mapadelterremoto ya tiene 2.247 puntos normalizados con DIVIPOLA/EDAN. Consumimos, no recreamos. |
| Chat por zonas | WhatsApp ya es el canal. Un chat nuevo arranca vacío, muere vacío y exige moderación 24/7 sobre datos sensibles. |
| Muro de registro | Lección 19S México: "no hay tiempo ni capacidad de bajar y alimentar apps" bajo presión. |
| App nativa | Cero instalación. PWA o nada. |
| Feed abierto de texto libre | Moderación imposible con 2 personas. |

## 2. El hueco que sí atacamos

De los tres huecos identificados en la investigación —trazabilidad de entregas, censo
fuera de albergues, coordinación de voluntarios en sitio— este plan ataca **el tercero**,
que es además el que tu intuición original ya señalaba:

> "si hay un lugar afectado o una cuadra afectada, visualizar quién está ayudando allá
> y desde qué horas, para hacer relevos o pedirlos"

Eso tiene nombre operativo: **cobertura de turnos**. Hoy se resuelve a mano, ~1.000
voluntarios/día, en grupos de WhatsApp y hojas de cálculo. Nadie sabe, a las 4pm, qué
frentes se quedan sin gente mañana a las 6am.

### El giro conceptual clave

La unidad atómica **no es "edificio afectado"**. Eso duplica lo que ya existe.

La unidad atómica es el **frente de trabajo**: un lugar con una necesidad abierta de
personas, en una ventana de tiempo, con alguien responsable. El edificio o la cuadra son
solo el contexto geográfico del frente.

```
Zona (barrio/cuadra)  →  Frente de trabajo  →  Turnos  →  Inscripciones
   [capa existente]        [lo nuevo]          [lo nuevo]   [lo nuevo]
```

El daño lo mapea otro. Nosotros mapeamos **quién cubre qué y cuándo**.

## 3. Actores

| Actor | Contexto real | Lo que necesita en 10 segundos |
|---|---|---|
| **Voluntario** | Celular gama baja, 3G intermitente, quiere ayudar hoy | Dónde me necesitan cerca, a qué hora, qué llevo, con quién reporto |
| **Coordinador de frente** | En terreno, manos sucias, batería al 20% | Cuántos confirmaron mañana 6am, y cómo pido los que faltan |
| **Verificador** | Voluntario de confianza u organización | Qué reportes están sin confirmar cerca de mí |
| **Reportante** | Vecino cualquiera | Reportar que esta cuadra necesita gente, sin crear cuenta |

## 4. Journeys

### J1 — Voluntario: "quiero ayudar mañana"

```
Link de WhatsApp
   ↓
Ve lista/mapa de frentes con turnos DESCUBIERTOS cerca de él
   (ordenado por: déficit de gente > distancia > urgencia)
   ↓
Tarjeta: "Remoción de escombros — Cra 8 con 21, Villavicencio
          Mañana 6:00–12:00 · faltan 6 de 12 · Coord: Marta
          Llevar: guantes, botas, agua. Riesgo: medio."
   ↓
"Me apunto"  →  nombre + celular (sin contraseña, sin cuenta)
   ↓
Confirmación + link "agregar al calendario" + mensaje de WhatsApp con punto de encuentro
   ↓
Al llegar: check-in (código del frente o GPS)
   ↓
Al salir: "¿siguen necesitando gente mañana?" → alimenta el sistema
```

**Regla de fricción:** de link a "me apunté" en **menos de 30 segundos y 2 taps**. Cada
campo adicional cuesta voluntarios reales.

### J2 — Coordinador: "necesito 10 personas mañana 6am"

```
Crea/reclama un frente (GPS actual o punto en mapa)
   ↓
Define necesidad: rol, cantidad, ventana horaria, ¿se repite a diario?
   ↓
Tablero de cobertura: turnos en rojo = déficit
   ↓
[Pedir relevo]  →  genera mensaje listo para pegar en WhatsApp:
   "🟠 Faltan 6 personas — Cra 8 c/21, mañana 6–12am. Anótate: relevo.co/f/8k2"
   ↓
Marca llegadas (lista de confirmados, un tap)
   ↓
Cierra turno con BITÁCORA: qué se hizo / qué falta / riesgos
   ↓
El turno siguiente la lee al llegar   ← esto es el "relevo" de verdad
```

**El bucle de crecimiento es WhatsApp, no la app.** La app es la fuente de verdad;
WhatsApp es el transporte. Nunca pedimos que la conversación se mude.

### J3 — Reportar y validar una zona

Lección directa del hacklog de 19S (México 2017): las listas descentralizadas sin dueño
se pudren en horas. Lo que funcionó fue **verificación en dos pasos con confirmación de
un voluntario en terreno**.

```
reportado ──(verificación en terreno: foto + GPS + 1 verificador)──> verificado
                                                                          │
                          ┌───────────────────────────────────────────────┘
                          ↓
                    (alguien asume coordinación + crea turnos)
                          ↓
                       activo ──> pausado ──> atendido / cerrado
```

Reglas duras:
- Un reporte **sin verificar nunca se muestra igual** que uno verificado. Se muestra con
  etiqueta "sin confirmar" y con CTA **"¿estás cerca? confírmalo"** — convierte lectores
  en verificadores.
- Verificación caduca: si un frente no reporta actividad en 72h, vuelve a "por confirmar".
  Los datos viejos matan la confianza más rápido que los datos faltantes.
- Un frente **activo** exige coordinador identificado. Sin dueño, no hay turnos.

### J4 — El relevo (el diferenciador)

Tres campos al cerrar turno, obligatorios, máximo 200 caracteres cada uno:
**qué se hizo · qué falta · riesgos**. El turno entrante los ve antes de aceptar.

Es lo más barato de construir y lo que ninguna de las cuatro plataformas hace.

## 5. Alcance por fases

### Fase 0 — Validación (hoy/mañana, sin código)
Tres llamadas de 20 minutos con coordinadores reales (UTP, Defensa Civil, Cruz Roja,
JAC de barrio, alcaldía). Una sola pregunta que valida o mata el proyecto:

> "¿Cómo sabes hoy, a las 4pm, si mañana a las 6am te van a faltar personas?"

Si responden con algo que ya funciona, este proyecto no va. Si responden "no sé" o "voy
contando en el grupo", va.

**El riesgo #1 de este proyecto no es técnico: es una app hermosa y vacía.** Necesitamos
UN frente real usándola esta semana, no diez frentes hipotéticos.

### Fase 1 — MVP "Tablero de relevos" (48–72h de build)
Lo mínimo que le sirve a un coordinador que nunca vio la app:

- [ ] Lista + mapa de frentes activos con estado de cobertura por turno
- [ ] "Me apunto a este turno" — nombre + celular, sin cuenta
- [ ] Coordinador crea frente + turnos (acceso por magic link)
- [ ] Botón "Pedir relevo" → mensaje de WhatsApp con link corto
- [ ] Bitácora de cierre de turno (3 campos)
- [ ] Responsive, carga en <3s en 3G, funciona en Android viejo

**Criterio de éxito de la Fase 1:** un coordinador que recibe el link por WhatsApp
publica un frente con turnos **sin que nadie le explique cómo**.

### Fase 2 — Confianza y terreno (semana 2)
- [ ] Flujo de verificación en dos pasos (foto + GPS + verificador)
- [ ] Reporte ciudadano de zona afectada (fotos comprimidas en cliente)
- [ ] Check-in / check-out en sitio
- [ ] Offline-first real: cola de escritura en IndexedDB + sync al reconectar
- [ ] Ingesta de mapadelterremoto / terremotocolombia como capa base de contexto

### Fase 3 — Lo que sigue (semana 3+, según demanda real)
- [ ] Trazabilidad de entregas (el hueco #1: qué llegó, a quién, qué falta)
- [ ] Censo de damnificados fuera de albergues (el hueco #2, ligado al subsidio de arriendo)
- [ ] API pública de frentes abiertos — que otros consuman, en vez de hacer un quinto mapa

> Nota: la Fase 3 es exactamente el core logístico que recomendaba la investigación
> (`docs/00-investigacion.md`). No lo abandonamos: lo ponemos después de tener usuarios
> reales, porque trazabilidad sin operación en marcha es una base de datos vacía.

## 6. Riesgos

| Riesgo | Severidad | Mitigación |
|---|---|---|
| **Nadie la usa** | Crítico | Un solo frente piloto. Diseñar para esa persona, con nombre y apellido. |
| Datos personales (Ley 1581 Habeas Data) | Alto | Minimizar: celular solo visible para el coordinador del frente. Consentimiento explícito, propósito limitado, plan de borrado a los 90 días. |
| Seguridad del voluntario | Alto | Nivel de riesgo obligatorio por frente. Estructuras inestables solo con actor autorizado (Bomberos/DC). Aviso "no entrar a edificaciones" por defecto. |
| Ubicación exacta de personas vulnerables → saqueo | Alto | Público = ubicación aproximada (cuadra). Exacta solo al voluntario ya inscrito al turno. |
| Info desactualizada destruye confianza | Medio | Caducidad automática de 72h. Timestamp visible siempre. |
| Sin señal en terreno | Medio | PWA offline-first, cola de sincronización, tiles del mapa cacheados. |
| El proyecto sobrevive a la emergencia | Medio | Fase de reconstrucción: los mismos frentes+turnos sirven para obra y censo. |

## 7. Recomendación de arranque

1. **Hoy:** las 3 llamadas de validación (Fase 0). En paralelo, yo dejo el esqueleto
   técnico listo (schema + auth + deploy en Vercel) para no perder el día.
2. **Mañana:** MVP Fase 1 desplegado con datos reales de UN frente.
3. **Pasado:** iterar con el coordinador al lado, en sitio.

La UTP es el aliado natural para el piloto: brigadas estudiantiles de voluntarios,
cercanía institucional y capacidad de convocatoria en Pereira.

---

Arquitectura y modelo de datos: `docs/02-arquitectura.md`
Skills y tooling del agente: `docs/03-skills-y-tooling.md`
