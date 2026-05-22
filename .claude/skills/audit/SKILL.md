---
name: audit
description: Úsala cuando alguien pida un audit de AIOS, pida puntuar su setup contra las Cuatro Cs, o diga "¿está funcionando mi AIOS?" / "audita mi setup" / "encuentra huecos en mi AIOS". Produce un scoreboard de las Cuatro Cs con top-3 arreglos rankeados por apalancamiento.
---

## Qué hace esta habilidad

Corre el **Audit de las Cuatro Cs** sobre el proyecto actual de Claude Code. Lee (nunca escribe) el manual operativo del proyecto, memoria, habilidades, agentes, MCPs, decisiones y referencias. Puntúa cada una de las Cuatro Cs sobre 25. Saca a flote fortalezas y los top 3 huecos rankeados por apalancamiento con próximos pasos concretos.

**El alcance es estructural — "¿está bien construido el AIOS?"** NO es un planificador de capacidades. Los huecos de capacidades ("podrías construir un brief diario si conectaras calendario") pertenecen a `/level-up`. El audit responde: ¿están los archivos, carpetas, registros y conexiones en buena forma?

La primera corrida es la línea base. Re-correr semanalmente para ver cómo sube el puntaje. Ese es el gancho de composición.

## Contexto de hoy

- **Fecha:** !`date +%Y-%m-%d`
- **Raíz del proyecto:** el directorio de trabajo actual

## Las Cuatro Cs (puntuadas 25 cada una = 100 total)

| Capa | Prueba |
|---|---|
| **Contexto** | Conoce el negocio — identidad, equipo, voz, decisiones, referencias |
| **Conexiones** | Llega a las cosas del usuario — MCPs, integraciones, fuentes de datos |
| **Capacidades** | Sabe cómo hacer trabajo — skills + agentes |
| **Cadencia** | Corre sin que se lo pidan — schedules, hooks, rituales recurrentes |

## Ejecución

### Paso 1: Descubre la forma del proyecto

El audit busca **patrones e intención**, no rutas exactas. Los nombres de archivo varían. Usa Glob y Read para revisar:

**Manual operativo:** `CLAUDE.md` (raíz), `CLAUDE.local.md` (gitignored).
**Memoria:** `MEMORY.md` (raíz), `~/.claude/projects/<id>/memory/MEMORY.md`, o carpeta `memory/`.
**Skills:** `.claude/skills/*/SKILL.md` — conteo + frontmatter.
**Agentes:** `.claude/agents/*.md` — conteo + frontmatter.
**Mecanismos de conexión** (cualquiera de estos = "alcanzable"):
- MCPs: `.mcp.json`, `.claude/settings.json` (key mcpServers), `.claude/settings.local.json`
- Scripts de API: `scripts/*.py|.js|.ts` documentados en CLAUDE.md
- Pipelines de export: `data/`, `imports/`, `exports/` con script de refresh + timestamp de última corrida
- API keys + guía de referencia: entradas en `.env` + `references/{tool}-api.md` correspondiente

**Registro de conexiones:** `connections.md` (en cualquier parte).
**Guías de referencia:** `references/{tool}-api.md`, `references/*-reference.md` o equivalente.
**Decisiones:** `decisions/log.md`, `decisions.md` o cualquier archivo append-only de decisiones.
**Referencias / SOPs:** carpetas `references/`, `docs/`, `sops/`.
**Templates:** `templates/`, `.claude/templates/`.
**Hooks / jobs programados:** key hooks en `.claude/settings.json`, o nombres de skill que matchean `morning-*`, `weekly-*`, `daily-*`, `monthly-*`, `standup`.

No castigues por nombres no canónicos si la intención equivalente está capturada en otra parte.

### Paso 2: Puntúa cada C (25 pts cada una)

#### Contexto (25 pts)

| Criterio | Puntos | Cómo detectarlo |
|---|---|---|
| Manual operativo existe y es sustancial (>200 palabras) | 5 | Lee CLAUDE.md, cuenta palabras |
| Identidad / rol / voz capturados | 5 | CLAUDE.md menciona quién es el usuario + rol/misión, O existen `.claude/rules/*.md` |
| Memoria persistente existe con varias entradas | 5 | MEMORY.md existe con >3 entradas, O `memory/` tiene >3 archivos |
| Docs de referencia existen | 5 | `references/`, `docs/` o `sops/` tiene ≥1 archivo |
| Decisiones capturadas | 5 | `decisions/log.md` o equivalente tiene ≥1 entrada |

#### Conexiones (25 pts) — consciente de dominios, agnóstica de mecanismo

Una conexión "alcanzable" cuenta vía CUALQUIER mecanismo: MCP, script, pipeline de export o `.env` key + `references/{tool}-api.md`. El kit es API-first; el audit no prefiere MCPs.

**Los 7 Dominios Universales Tier-1 de Datos:**

| # | Dominio | Ejemplos |
|---|---|---|
| 1 | Ingresos / Financieros | Stripe, Skool, GoHighLevel, QuickBooks, factura.com, ContPaqi |
| 2 | Interacciones con clientes | HubSpot, Salesforce, Close.io, Gmail-como-CRM, Skool DMs |
| 3 | Calendario | Google Cal, Outlook, Calendly |
| 4 | Comunicación | Gmail, Outlook, Slack, Teams, WhatsApp |
| 5 | Tareas / Proyectos | ClickUp, Asana, Linear, Notion DB, Jira |
| 6 | Inteligencia de juntas | Granola, Otter, Fireflies, Gong, Zoom |
| 7 | Conocimiento / archivos | Notion, Drive, Dropbox, Confluence, SharePoint |

**Tier-2 (bonus):** API keys de servicios de IA (OpenRouter, Anthropic, OpenAI), decisiones/historia, contenido/publishing.

| Criterio | Puntos | Cómo detectarlo |
|---|---|---|
| Cobertura de dominios Tier-1 | 10 | 1.4 pts por dominio tier-1 alcanzable. Redondea a 0.5. Tope 10. |
| Presencia de guía de referencia | 5 | -1 por herramienta conectada sin `references/{tool}-api.md`. Piso 0. |
| Frescura de auth / pipeline | 5 | -1 por conexión en estado `needs-auth`/`expired`, o script sin corrida en 30 días. Piso 0. |
| Documentación en `connections.md` | 3 | 0 si falta; 1 si esparcido; 2 si casi todo; 3 si cubre todo lo alcanzable. |
| Balance lectura-Y-escritura | 2 | Al menos una conexión puede ESCRIBIR (mandar correo, postear update, etc.). 0 si todas son read-only — el AIOS es un visor, no un OS. |

#### Capacidades (25 pts)

| Criterio | Puntos | Cómo detectarlo |
|---|---|---|
| 3+ skills instaladas | 10 | Cuenta `.claude/skills/*/SKILL.md` |
| 1+ skill construida por el usuario | 10 | Nombres de skill que NO están en: `onboard`, `audit`, `level-up`, `skill-creator`, `skill-builder`, `decision`, `connect`, `connect-check`, `memory-prune`, `scaffold-skill`, `scaffold-agent`, `draft`, `standup` (skills canónicas de AIOS + Anthropic) |
| 1+ agente definido | 5 | Cuenta `.claude/agents/*.md` ≥ 1 |

#### Cadencia (25 pts)

| Criterio | Puntos | Cómo detectarlo |
|---|---|---|
| 1+ trigger recurrente/programado | 10 | Hooks en `.claude/settings.json`, O nombre de skill matchea `morning-*` / `daily-*` / `weekly-*` / `monthly-*` / `standup` |
| Señal de actividad/uso reciente | 10 | Archivos en `.claude/skills/` modificados en últimos 30 días, O `decisions/log.md` tiene entrada en últimos 30 días |
| Carpeta de templates poblada | 5 | `templates/` o `.claude/templates/` tiene ≥1 archivo |

### Paso 3: Identifica los top 3 huecos por apalancamiento

Para cada criterio que perdió puntos: apalancamiento = (puntos perdidos) × (multiplicador de impacto).

**Multiplicadores de impacto:**
- 0 dominios tier-1 alcanzables: **4x** (el AIOS está ciego al negocio)
- Manual operativo ausente o delgado: **3x** (cimiento)
- ≤2 dominios tier-1 alcanzables: **3x** (Conexiones es la puerta a datos en vivo)
- 0 skills: **2x** (sin Capacidades = sin AIOS)
- Sin trigger recurrente: **2x** (sin Cadencia = sin autonomía)
- Todas las conexiones son read-only: **2x** (visor, no OS)
- 0 guías de referencia para herramientas conectadas: **1.5x** (cada skill futura re-investiga las mismas APIs)
- Sin log de decisiones: **1.5x**
- Todos los demás: **1x**

Ordena huecos por apalancamiento descendente. Toma top 3. Para cada uno, escribe un próximo paso concreto en una línea:
- **¿Necesita una skill nueva?** Recomienda `skill-creator` (Anthropic) o `skill-builder` (si local), o "escribe SKILL.md en `.claude/skills/<name>/SKILL.md` con frontmatter YAML."
- **¿Necesita loguear una decisión?** "Agrega al final de `decisions/log.md`."
- **¿Necesita alcanzar un dominio tier-1?** Prefiere API+script (escribe `scripts/{tool}_api.py` + guarda `references/{tool}-api.md`). Recomienda `claude mcp add` solo si no hay ruta de API.
- **¿Herramienta conectada sin guía de referencia?** "Investiga la API una vez, guarda endpoints + auth + queries comunes en `references/{tool}-api.md`."
- **¿Necesita un trigger recurrente?** "Agrega un hook a `.claude/settings.json`, o escribe una skill llamada `daily-*` que corras cada mañana."

### Paso 4: Output del reporte

Imprime directo en chat (Markdown). Formato:

```
# Audit del AIOS — {fecha}
**Puntaje: {total}/100** ({etapa})

Umbrales de etapa:
- 0-39 → Etapa 0: Cimiento
- 40-69 → Etapa 1: Construido
- 70-89 → Etapa 2: Componiendo
- 90-100 → Etapa 3: Autónomo

## Scoreboard

Contexto       {bar}  {n}/25  {label}
Conexiones     {bar}  {n}/25  {label}
Capacidades    {bar}  {n}/25  {label}
Cadencia       {bar}  {n}/25  {label}

(bar = ## por cada 5 pts; label = "Fuerte" ≥20, "Sólido" 15-19, "Delgado" 8-14, "Falta" <8)

## Fortalezas
- {1-3 bullets cortos desde los criterios mejor puntuados}

## Top 3 Huecos (rankeados por apalancamiento)
1. **{nombre del hueco}** (-{puntos} × {multiplicador})
   → {próximo paso concreto}
2. **{nombre del hueco}** (-{puntos} × {multiplicador})
   → {próximo paso concreto}
3. **{nombre del hueco}** (-{puntos} × {multiplicador})
   → {próximo paso concreto}

## Sugerido a continuación: {la acción individual con más apalancamiento}

---
Solo huecos estructurales. Para explorar huecos de CAPACIDAD (qué podría HACER tu AIOS que aún no puede), corre /level-up después de este audit.
```

### Paso 5: Ofrece guardar el reporte

Después de imprimir, pregunta: "¿Guardo este audit en `audits/audit-{fecha}.md` para que puedas trackear el puntaje en el tiempo?" Si sí, escríbelo (crea carpeta `audits/` si no existe). Este es el único efecto secundario de escritura.

## Notas

- **Read-only por default.** Nunca modifiques CLAUDE.md, memoria, skills o cualquier archivo del proyecto. La única escritura opcional es el reporte del audit.
- **Sé flexible con nombres de archivo.** No castigues por usar nombres no canónicos si la intención está capturada.
- **Sé honesto, no generoso.** Un 95/100 es para presumir. La mayoría de los setups caen en 40-70.
- **No sugieras skills que no existen.** Apunta a lo que está realmente disponible.
- **La velocidad importa.** Reporta en menos de 60 segundos de reloj. Lee archivos targeted, cuenta carpetas de skill sin leerlas completas (solo frontmatter).
- **Detección de cadencia es difusa.** Infiere de nombres de skill si la data de hooks/cron no está limpiamente disponible.
