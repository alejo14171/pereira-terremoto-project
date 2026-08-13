# Investigación: coordinación de ayuda — Terremoto Colombia, 10 ago 2026

> Estado: investigación previa a decidir el alcance del MVP.
> Fecha de corte: 13 de agosto de 2026 (T+3 días).

## 1. El evento

- Sismo **M 7.4**, 10 de agosto de 2026, 7:34 a.m.
- Epicentro cerca de **San José del Palmar (Chocó)**, profundidad ~103–110 km.
- Departamentos más golpeados: **Risaralda, Valle del Cauca, Chocó, Caldas, Quindío**.
- Cifras (evolucionando): >240 fallecidos, >3.500 heridos, miles de damnificados.
  Risaralda ~94 muertes. 292–317 municipios con algún nivel de impacto.
- 7 aeropuertos suspendidos (Pereira, Manizales, Quibdó, Armenia, Cartago,
  Buenaventura, Cali) → **la ayuda entra por vía terrestre**, con cuellos de botella.

### Pereira / Eje Cafetero (nuestro foco)

- 66 edificaciones con colapso total, 26 con colapso parcial, cientos de viviendas
  afectadas. Emergencia también en Dosquebradas y La Virginia.
- **6 albergues habilitados**: Coliseo Mayor, parque El Vergel, parque El Oso,
  estadio Mora Mora, parque Olaya Herrera, Plaza de Ferias.
- +1.000 personas en albergues, **y gente durmiendo en carpas en la calle** — es decir,
  población afectada *fuera* del censo y fuera de los albergues oficiales.
- Las ayudas del gobierno (subsidio de arriendo, alivio de servicios) **dependen de un censo
  de damnificados** que aún se está levantando.

## 2. Lo que YA existe para este terremoto (crítico)

Esto es lo más importante del research: **no estamos en un vacío**. En 72 horas ya
salieron al menos 4 plataformas ciudadanas.

| Plataforma | Qué hace | Qué NO hace |
|---|---|---|
| [mapadelterremoto.com](https://www.mapadelterremoto.com/) | Agregador serio: 2.247 puntos afectados, 317 municipios, 221 albergues/acopios, capas de infraestructura (telecom, vías, energía, hospitales). Normaliza con **DIVIPOLA** y **EDAN**, 186 fuentes, conserva discrepancias en vez de resolverlas. | **No permite reportes ciudadanos.** Es solo lectura, redirige a canales oficiales. |
| [terremotocolombia.co](https://terremotocolombia.co/) (Mallanet) | Mapa de reportes ciudadanos, directorio de desaparecidos (109), mascotas, **"Tengo / Pido"**, registro y check-in de voluntarios. Se declara código abierto, base OSM. | No hay chat por zonas. No se encontró el repo público. Sin licencia visible. |
| [cuidarcolombia.vercel.app](https://cuidarcolombia.vercel.app/) | Canales de donación verificados, acopios, bancos de sangre, búsqueda de personas, verificador de desinformación. 207 registros, 100 fuentes, 13 municipios. Clasificación asistida por IA. | Explícitamente **no coordina voluntarios ni intermedia**. No es open source. |
| **Colombia Te Busca** | Búsqueda de personas + mapa ciudadano de ayuda, peligros, personas atrapadas, mascotas. | Enfocado en reunificación familiar. |

**Conclusión dura:** *mapa de sitios afectados + directorio de acopios/albergues*
**ya está resuelto, y bien resuelto** (mapadelterremoto.com es de calidad institucional).
Construir otro mapa agregador sería duplicar esfuerzo — exactamente el error que la
respuesta al sismo de México documentó como fracaso.

## 3. Software open source reutilizable

### Plataformas maduras (probadas en emergencias reales)

- **[Ushahidi](https://www.ushahidi.com/)** — crowdsourcing de reportes + mapa. El estándar
  histórico (Haití 2010). Fuerte en ingesta ciudadana (SMS, WhatsApp, web), débil en
  gestión geoespacial profunda y en logística.
- **[Sahana Eden](https://sahanafoundation.org/)** — gestión de información humanitaria:
  incidentes, organizaciones, RRHH, **bodegas, albergues, activos, proyectos**.
  Supera a Ushahidi en manejo geoespacial y de recursos. Es el más cercano a
  "logística de ayuda". Contra: pesado, stack viejo (Python/web2py), curva alta.
- **[KoboToolbox](https://www.kobotoolbox.org/)** — estándar de facto para **recolección de
  datos en terreno offline** (censos, EDAN). Lo usan ONU/OCHA/Cruz Roja. No es una app de
  coordinación, es el formulario offline. **Muy relevante para el censo de damnificados.**
- **[HOT / OpenStreetMap](https://www.hotosm.org/)** + [OSM Colombia](https://github.com/OSM-Colombia/) —
  mapeo colaborativo de la zona. Base cartográfica.

### Proyectos menores en GitHub (referencia, no producción)

`OpenSalve`, `DisasterConnect`, `kapwa-help` (PWA offline-first en free tier),
`Localized-Disaster-Preparedness-and-Assistance-Network`, `DisasterRecord`.
Útiles como referencia de modelo de datos; ninguno con adopción real.

### Curaduría

- **[awesome-disastertech](https://github.com/DisasterTechCrew/awesome-disastertech)** —
  catálogo de proyectos, organizaciones y herramientas de crisis. Punto de partida obligado.

## 4. Precedente clave: México 19S (2017)

`CodeandoMexico/terremoto-cdmx` + `#Verificado19s`. 500+ voluntarios, 20.000 datos
procesados en 10 días, 8 mapas unificados. Su propio *hacklog* documenta:

**Qué funcionó**
- Verificación humana en dos pasos: reporte web → *fact-checking* → **confirmación por
  voluntario presente en el sitio**. Nada se publicaba sin confirmación en terreno.
- Coordinación por canales que la gente ya usaba (Slack, redes sociales).
- Una **API de acopios** con productos necesarios (no un mapa más).

**Qué NO funcionó — leer dos veces**
- *"Tenemos muchas listas de centros de acopio"* sin dueño designado → bases
  descentralizadas que se desincronizan.
- **Desarrollar apps nuevas desde cero bajo presión**: *"no hay tiempo ni capacidad de
  bajar y alimentar apps"*. La gente en emergencia no instala nada.
- Falta de documentación → imposible sumar voluntarios rápido.

**Lecciones:** designar dueño de datos, reutilizar canales existentes, documentar desde
el día 1, roles claros.

## 5. Taxonomía de problemas en este escenario

Ordenados por qué tan bien cubiertos están hoy:

| # | Problema | Cobertura actual |
|---|---|---|
| 1 | Búsqueda y rescate | Institucional (USAR). No es software ciudadano. |
| 2 | Reunificación familiar / desaparecidos | ✅ Cubierto (Colombia Te Busca, terremotocolombia.co) |
| 3 | Dónde donar / dónde hay acopios | ✅ Muy cubierto (3 plataformas) |
| 4 | Mapa de daños e infraestructura | ✅ Muy cubierto (mapadelterremoto.com) |
| 5 | Desinformación / cadenas de WhatsApp | 🟡 Parcial (cuidarcolombia) |
| 6 | **Censo de damnificados fuera de albergues** | 🔴 **Hueco** — el subsidio depende del censo, y hay gente en carpas en la calle |
| 7 | **Matching necesidad ↔ oferta con cierre de ciclo** | 🟡 Parcial ("Tengo/Pido" existe, pero sin estado ni confirmación de entrega) |
| 8 | **Duplicidad de ayuda / última milla** | 🔴 **Hueco** — ABACO pide avisar con 1 día de anticipación justamente "para evitar duplicidades" |
| 9 | Coordinación de voluntarios en sitio (turnos, tareas) | 🔴 **Hueco** — hay 1.000 voluntarios/día clasificando donaciones, coordinados a mano |
| 10 | Seguimiento de damnificados en el tiempo (reconstrucción) | 🔴 Hueco, pero es problema de mediano plazo |

## 6. Sobre la idea inicial (mapa + chat por zonas)

- **Mapa de sitios afectados y concentración de ayuda** → ya existe, y mejor de lo que
  podríamos hacer en una semana. Recomendación: **consumir** esos datos, no re-crearlos.
- **Chat grupal por zona** → el canal real ya es **WhatsApp**, y compite con la inercia de
  toda la población. Un chat nuevo arranca vacío y muere vacío. Además implica moderación
  24/7, riesgo de desinformación y de datos sensibles. Recomendación: **no construir chat**;
  si acaso, *enlazar* comunidades de WhatsApp existentes por zona.

Esto no invalida la intuición de fondo — **la falta de coordinación es real** — solo
mueve el punto de ataque de "informar" a "operar".

## 7. Dónde está el hueco real

> El problema no es *saber dónde donar*. Es que **nadie sabe si la ayuda comprometida
> efectivamente llegó, a quién, y qué sigue faltando**.

Hoy el flujo es: acopio recibe → sale un camión → se entrega → y el registro de eso vive
en una hoja de cálculo, un grupo de WhatsApp o la cabeza de alguien. Resultado:
un albergue recibe agua tres veces y otro ninguna; 1.000 voluntarios se coordinan a gritos;
la familia en carpa no aparece en ningún censo, y por lo tanto no accede al subsidio.

**Eso es logística de última milla + trazabilidad, no información.**

## 8. Referencias

- ONU: [El terremoto en Colombia deja 224 muertos y afecta a 13 departamentos](https://news.un.org/es/story/2026/08/1541802)
- [Wikipedia — Terremoto de Colombia de 2026](https://es.wikipedia.org/wiki/Terremoto_de_Colombia_de_2026)
- [Entre albergues y carpas en las calles (El Colombiano)](https://www.elcolombiano.com/inicio/afectados-por-terremoto-en-pereira-colombia-que-perdieron-sus-casas-pasan-la-noche-en-albergues-y-carpas-en-las-calles-AD39901054)
- [Terremoto en el Eje Cafetero: Pereira, Dosquebradas, La Virginia (Pulzo)](https://www.pulzo.com/nacion/terremoto-en-pereira-y-eje-cafetero-cifras-de-afectados-danos-y-medidas-de-emergencia-PP5271151A)
- [Empresas y corredor humanitario / ABACO (El Tiempo)](https://www.eltiempo.com/amp/economia/empresas/empresas-despliegan-ayuda-humanitaria-para-atender-a-los-afectados-por-el-terremoto-asi-puede-sumarse-a-las-donaciones-3577479)
- [CodeandoMexico/terremoto-cdmx — HACKLOG](https://github.com/CodeandoMexico/terremoto-cdmx/blob/master/HACKLOG.md)
- [Verificado19s (Ruta Cívica)](https://www.rutacivica.org/project/verificado19s/)
- [Ushahidi y Sahana Eden: comparación geoespacial (Springer)](https://link.springer.com/chapter/10.1007/978-3-319-03644-1_12)
- [awesome-disastertech](https://github.com/DisasterTechCrew/awesome-disastertech)
