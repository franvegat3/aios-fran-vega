# AIOS Fran Vega — Kit de Sistema Operativo de IA para Claude Code

Un kit gratuito en español, con licencia MIT, que convierte Claude Code en tu **Sistema Operativo de IA (AIOS)** personal. Para quien construye automatizaciones: emprendedores en solitario, operadores de negocios pequeños, gerentes, creadores y consultores de IA en LATAM.

El kit se personaliza solo: corres `/onboard` (una entrevista de 7 preguntas) y luego tienes dos habilidades recurrentes (`/audit` y `/level-up`) para seguir construyendo apalancamiento semana tras semana.

> Este repositorio es una adaptación al español del kit [AIS-OS](https://github.com/nateherkai/AIS-OS) de Nate Herk, traducido y enfocado a operadores hispanohablantes por **Fran Vega**. Ver [créditos](#créditos-y-atribución) abajo.

---

## La prueba ácida

> **"Mientras tú no estás en tu escritorio, tu AIOS observa un evento real del mundo y produce un output más rápido y más exacto que el que tú harías a mano."**

Cada decisión de diseño en este kit apunta a esa prueba. Si una capa, habilidad o plantilla no contribuye a eso, no se queda.

---

## Cómo sabes que está funcionando

Tres **indicadores percibidos** de éxito te dicen si el AIOS realmente está cambiando cómo trabajas. No son KPIs — no hay métrica objetiva. Son experiencias vividas que aparecen en tu semana.

**1. Tu equipo te busca menos:**

> *"Un compañero te manda una pregunta. Te das cuenta de que tu AIOS la respondería mejor, más rápido y con fuentes exactas — aun si estuvieras despierto y libre. Así que tú también le preguntas a tu AIOS. Ese es el momento en que dejas de ser el cuello de botella de tu propio conocimiento."*

**2. Reducción de context-switching:**

> *"Dejas de abrir pestañas nuevas. Dejas de abrir la app de escritorio. Cuando llega algo nuevo, tu primer impulso es preguntarle al AIOS, no abrir seis cosas. La superficie por defecto del pensamiento cambia. Silencioso. Compuesto."*

**3. El conocimiento sale de tu cabeza:**

> *"Dejas de tratar de recordar datos del negocio. No ensayas mentalmente qué decidiste el trimestre pasado o qué dijo tu cliente en esa junta. Confías en la recuperación. El AIOS sostiene la verdad, tú sostienes las preguntas."*

**Cimiento personal → empresa lista para IA.** Una vez que estos indicadores aparecen en una persona, la misma arquitectura de datos sirve para todo lo demás. Dashboards custom sobre la data que ya recolectas. Automatizaciones sobre las conexiones que ya tienes cableadas. Roll-out al equipo donde cada quien tiene el suyo. *Una empresa donde cada operador corre su AIOS personal es una empresa que de verdad está lista para IA.*

El kit te enseña primero el AIOS personal. Todo lo demás se escala desde ahí.

---

## Dos frameworks

El kit usa dos frameworks complementarios. **Primero las Tres Ms, después las Cuatro Cs.** Sin la re-cableada mental, la arquitectura es solo una estructura de carpetas.

### Las Tres Ms — cerebro del operador (cómo piensas)

| M | En una línea |
|---|---|
| **Mentalidad** | Cambio de Default, Descomposición Funcional, Regla de Curiosidad. *¿Hasta qué punto se puede apalancar IA aquí?* |
| **Método** | Encontrar la Restricción → EAD (Eliminar, Automatizar, Delegar) → Mapear el Proceso → Elegir Nivel de Autonomía → Atar a un KPI. |
| **Máquina** | Principio Lego, Cadena de Validación, Método de la Bicicleta, Regla del Becario, Botón de Apagado. *Lo aburrido es hermoso. Los workflows le ganan a los agentes.* |

Desglose completo en `references/3ms-framework.md`. La habilidad `/level-up` te lleva por las tres cada semana.

> *Las Tres Ms de IA™ es marca registrada de Nate Herk. © 2026 Nate Herk.*

### Las Cuatro Cs — arquitectura (qué construyes)

| # | Capa | En una línea | Prueba "esta capa está lista" |
|---|---|---|---|
| 1 | **Contexto** | Conoce tu negocio | Una sesión nueva de Claude responde "¿qué hace este negocio y quién trabaja aquí?" sin buscar en internet |
| 2 | **Conexiones** | Alcanza tus cosas | "¿Qué tengo mañana en mi calendario y qué tareas están vencidas?" → datos en vivo, sin pegar nada |
| 3 | **Capacidades** | Sabe cómo hacer el trabajo | Una frase corta dispara un workflow de varios pasos que produce un artefacto |
| 4 | **Cadencia** | Corre sin que se lo pidas | Cierras la laptop. Llega un brief a tu bandeja. Un compañero pregunta y obtiene respuesta real |

**Línea de marca:** Contexto. Conexiones. Capacidades. Cadencia.

> *Las Cuatro Cs de un AIOS™ es marca registrada de Nate Herk. © 2026 Nate Herk.*

Grafo de dependencias: Contexto no se puede saltar. Conexiones y Capacidades pueden construirse en paralelo. Cadencia va al final — no automatices workflows que no funcionan manualmente.

---

## Qué incluye — 3 habilidades

El kit es intencionalmente ligero. Las habilidades aquí son prompts de ideación y herramientas de pensamiento, no automatizaciones pesadas. Tú construyes encima de la estructura.

| Habilidad | Tipo | Cuándo correrla |
|---|---|---|
| `/onboard` | Wizard de setup (una vez) | Día 1, inmediatamente después de clonar. Entrevista de 7 preguntas. Genera el set de archivos del Día 1 + llena `CLAUDE.md`. |
| `/audit` | Habilidad recurrente de pensamiento | Día 7, después semanal. Reporte de huecos de las Cuatro Cs. Read-only. Ves cómo sube tu puntaje. |
| `/level-up` | Habilidad recurrente de pensamiento | Día 14, después semanal. Entrevista de las Tres Ms (Mentalidad → Método → Máquina). Una corrida = un artefacto entregado. |

`/audit` pregunta *"¿está bien construido el AIOS?"* (forma). `/level-up` pregunta *"¿qué apalancamiento de negocio me estoy perdiendo?"* (función). Trabajan en serie — arregla la estructura primero, luego la planeación de capacidades empieza a tener sentido.

---

## Arranque rápido

1. **Clona el repo** a una carpeta de trabajo en tu máquina.
2. **Ábrelo en Claude Code** y corre `/onboard`. Contesta las 7 preguntas honestamente. Las muestras de voz deben **pegarse**, no describirse. Toma ~15 minutos. El set de archivos del Día 1 cae al final.
3. **Úsalo durante una semana.** Tráele preguntas reales. Toma decisiones reales. Regístralas con `/decision` (o simplemente agrega al final de `decisions/log.md`).
4. **Día 7:** corre `/audit`. Lee el reporte de huecos de las Cuatro Cs. Elige un hueco para cerrar.
5. **Día 14:** corre `/level-up`. La entrevista de las Tres Ms saca a flote una automatización para construir. Constrúyela.
6. **Semana 3+:** ritual semanal de `/level-up`. Un artefacto entregado por semana.

---

## Estructura del repo

```
aios-fran-vega/
├── README.md
├── CLAUDE.md                        ← Tu manual operativo (lo llena /onboard)
├── EXPANSIONS.md                    ← Qué agregar conforme crezcas
├── LICENSE
├── .gitignore
├── aios-intake.md                   ← Source-of-truth para /onboard. Edita y re-corre cuando quieras.
├── connections.md                   ← Registro de cada sistema al que llega tu AIOS
├── context/                         ← Sobre ti, tu negocio (lo llena /onboard)
├── references/
│   └── 3ms-framework.md             ← El cerebro del operador
├── decisions/
│   └── log.md                       ← Registro append-only de qué se decidió y por qué
├── archives/                        ← Cosas viejas. No borres. Mueve aquí.
└── .claude/
    └── skills/
        ├── onboard/SKILL.md
        ├── audit/SKILL.md
        └── level-up/SKILL.md
```

Ver `EXPANSIONS.md` para qué agregar conforme crezcas (`projects/`, `templates/`, `scripts/`, `.claude/agents/`, sub-OS folders, etc.).

---

## Créditos y atribución

Este repositorio es una traducción y adaptación al español del kit original [AIS-OS](https://github.com/nateherkai/AIS-OS) de **Nate Herk** (MIT 2026). El trabajo de traducción, localización y adaptación al contexto hispanohablante es de **Fran Vega**.

Los frameworks **Las Tres Ms de IA™** y **Las Cuatro Cs de un AIOS™** son marcas registradas de Nate Herk. Se incluyen en este repo con atribución completa en cada archivo donde aparecen. Úsalos libremente; no los rempaquetes como tuyos.

**Licencia:** MIT (ver `LICENSE`).

Si te sirvió este kit y quieres ir más profundo en el material original en inglés, te recomiendo seguir directamente a Nate en su canal de YouTube y su comunidad gratuita [AI Automation Society](https://www.skool.com/ai-automation-society).
