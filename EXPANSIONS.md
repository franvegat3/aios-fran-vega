# EXPANSIONES — qué agregar conforme crezcas

El kit viene ligero a propósito. Tres habilidades, seis carpetas, una referencia de framework. Eso es todo. Conforme lo uses, te quedará chico el set base — esta guía te dice qué agregar, cuándo y por qué.

La estructura de tu AIOS debe verse como un negocio chico bien llevado. No como el sótano de un acumulador.

---

## Qué viene en el kit (no quitar)

| Carpeta / archivo | Propósito |
|---|---|
| `context/` | Sobre ti, tu negocio, tus prioridades. Lo llena `/onboard`. |
| `references/` | Frameworks, muestras de voz, guías de API, SOPs conforme las construyas. |
| `decisions/log.md` | Registro append-only de qué se decidió y por qué. |
| `archives/` | Archivos viejos. No borres — mueve aquí. |
| `connections.md` | Registro de cada sistema al que tu AIOS llega. |
| `.claude/skills/` | Tus habilidades: `/onboard`, `/audit`, `/level-up`. Agrega más vía `/level-up`. |
| `aios-intake.md` | Source-of-truth para `/onboard`. Edita y re-corre cuando quieras. |
| `CLAUDE.md` | Manual operativo raíz. Lo llena `/onboard`. Edita cuando tu rol/voz cambien. |

---

## Qué agregar conforme crezcas

| Carpeta / archivo | Agrega cuando | Por qué |
|---|---|---|
| `projects/` | Empiezas a correr 2+ flujos de trabajo en curso con su propio contexto | Proyectos activos necesitan contexto acotado separado de los archivos evergreen de `context/` |
| `templates/` | Te cachas copiando-pegando los mismos prompts o esqueletos de docs | Puntos de arranque reutilizables y parametrizados; reduce el drift |
| `brand-assets/` | Generas contenido visual (carruseles, slides, miniaturas, imágenes) | Centraliza logos, paletas, tipografías, voz/tono — el AIOS lo consulta en vez de adivinar |
| `references/sops/` | Documentas cómo corren procesos recurrentes | Procedimientos operativos estándar que el AIOS lee para correr cosas consistentemente |
| `references/{tool}-api.md` | Conectas una nueva API o MCP y entiendes cómo funciona | Investigado-una-vez-guardado-para-siempre. `/audit` premia esto; las skills futuras no re-investigan. |
| `scripts/` | Escribes Python o Bash para pegarle a APIs no cubiertas por MCPs | La segunda conexión de la mayoría es un script, no un MCP |
| `.claude/agents/` | Necesitas un sub-asistente para investigación/escritura repetible y de varios pasos | Los agentes corren en modelos más baratos en su propio contexto — mantiene tu sesión principal ligera |
| Sub-OS folders (ej. `youtube-os/`) | Tienes un vertical con sus propios datos, sheets, transcripts, scripts | Patrón de aislamiento — los workflows verticales obtienen su propio manual operativo + habilidades acotados |

---

## Cadencias sugeridas

Cuándo se toca de forma rutinaria cada superficie:

- `decisions/log.md` — cada decisión significativa (la Fase 2 de `/level-up` las captura automáticamente)
- `archives/` — limpieza trimestral; mueve proyectos viejos, skills deprecadas, versiones viejas del intake
- `references/sops/` — cuando alguien nuevo va a re-correr un proceso, escribe el SOP
- `connections.md` — cada vez que conectes una herramienta nueva, agrega una fila
- `references/{tool}-api.md` — al mismo tiempo que actualizas `connections.md`; captura la API una vez
- `CLAUDE.md` — revisión trimestral; reescribe la sección de persona/prioridades después de un `/level-up` Q90

---

## Qué NO agregar

Anti-patrones. Se ven útiles pero pudren la estructura:

- **No tires archivos crudos de correo/Slack en `references/`.** El wiki no es un depósito de docs. Solo hechos interpretados.
- **No construyas carpetas-dentro-de-carpetas por teatro de organización.** Plano con buenos nombres le gana al anidamiento profundo. Si necesitas jerarquía para encontrar algo, tienes un problema de búsqueda, no de organización.
- **No agregues `notes/`, `misc/`, `tmp/` o `inbox/`.** Son cementerios. Usa `archives/` si es viejo, escribe un archivo real en el lugar correcto si es nuevo.
- **No pre-crees carpetas que no necesitas todavía.** Las carpetas vacías son ruido. El AIOS te dirá cuándo es momento.
- **No tengas un `decisions.md` y un `decisions/log.md` en paralelo.** Escoge uno. El kit trae `decisions/log.md`.
- **No bifurques tu manual operativo.** Un `CLAUDE.md` en la raíz. Las carpetas Sub-OS pueden tener su propio CLAUDE.md acotado, pero el raíz es el canónico.

---

## Cómo saber cuándo es momento de agregar una carpeta

Hazte tres preguntas:

1. **¿Es conceptualmente nuevo?** ¿O encaja en algo existente?
2. **¿Voy a tocar esto 3+ veces en el próximo mes?** Si no, es prematuro.
3. **¿Podría `/level-up` ruteear una skill futura hacia aquí naturalmente?** Si sí, el AIOS lo va a usar. Si no, estás organizando para ti, no para el sistema.

Dos síes = agrega. Un sí = espera.

---

> *La estructura de tu AIOS debe verse como un negocio chico bien llevado — no como el sótano de un acumulador. Cuando no encuentras algo, esa es la señal para consolidar, no para agregar otra carpeta.*
