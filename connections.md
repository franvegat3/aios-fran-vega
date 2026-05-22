# Conexiones

Registro de cada sistema al que tu AIOS llega. Lo llena `/onboard` desde las respuestas Q4-Q7; se expande con el tiempo conforme cableas nuevas herramientas. `/audit` revisa este archivo para cobertura de dominios y frescura.

| # | Dominio | Herramienta | Mecanismo | Auth | Última revisión |
|---|---|---|---|---|---|
| 1 | Ingresos / Financieros | _lo llena /onboard_ | aún no conectado | — | — |
| 2 | Interacciones con clientes | _lo llena /onboard_ | aún no conectado | — | — |
| 3 | Calendario | _lo llena /onboard_ | aún no conectado | — | — |
| 4 | Comunicación | _lo llena /onboard_ | aún no conectado | — | — |
| 5 | Tareas / Proyectos | _lo llena /onboard_ | aún no conectado | — | — |
| 6 | Inteligencia de juntas | _lo llena /onboard_ | aún no conectado | — | — |
| 7 | Conocimiento / archivos | _lo llena /onboard_ | aún no conectado | — | — |

**Opciones de mecanismo:** `mcp` (servidor MCP), `script` (Python/Bash pegándole a una API, en `scripts/`), `export` (pipeline de dump CSV/JSON), `key+ref` (key en `.env` + guía en `references/{tool}-api.md`), `aún no conectado`.

Cuando cableas una herramienta nueva, también guarda `references/{tool}-api.md` capturando endpoints, flujo de auth y consultas comunes — investigado-una-vez-guardado-para-siempre.
