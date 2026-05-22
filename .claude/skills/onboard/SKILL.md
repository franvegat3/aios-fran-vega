---
name: onboard
description: Úsala en el Día 1 de una instalación de AIOS Fran Vega, cuando alguien diga "configúrame", "hazme onboarding", "vamos a arrancar", "llena mi AIOS" o acaba de clonar el kit. Wizard combinado — corre la entrevista de 7 preguntas Y arma el set de archivos del Día 1 al final. Idempotente — se puede re-correr después de editar aios-intake.md.
---

## Qué hace esta habilidad

Wizard combinado de un solo flujo. Lee o escribe `aios-intake.md` (el intake canónico), conduce la entrevista de 7 preguntas si el archivo no está lleno, luego arma el set de archivos del Día 1 inline al final de la corrida. No hay habilidad separada `/scaffold-from-intake` — esto es un solo flujo.

**El momento "wow":** al final, sugiere el prompt de cierre *"Pruébame con esto — pregúntame: ¿en qué debería enfocarme esta semana?"* El usuario lo corre una vez. Ese es el wow. No hay una skill `/today` que guardar — el prompt mismo planta el framework de Mentalidad (Cambio de Default) para que lo internalicen.

## Cuándo NO correrla

- Si el usuario ya hizo onboarding y quiere refrescar: aun así córrela, pero salta las preguntas ya contestadas (idempotente).
- Si el usuario quiere agregar una conexión nueva: eso no es onboarding — apúntalo a `connections.md` para editar directo, o agenda un paseo de Fase 2 de `/level-up`.

## Ejecución

### Paso 1: Lee el intake

Lee `aios-intake.md`. Revisa cuáles secciones Q1-Q7 tienen contenido vs. placeholders `[Tu respuesta aquí]`.

- **Todas llenas** → salta Paso 2, ve a Paso 3 (scaffold).
- **Algunas llenas** → pregunta al usuario: "Veo que Q1, Q3, Q4 están contestadas. ¿Quieres llenar el resto ahora, o scaffold con lo que hay?" Decisión de él.
- **Ninguna llena (clon fresco)** → corre Paso 2 conversacionalmente.

### Paso 2: La entrevista (7 preguntas, tope duro)

Pregunta una a la vez. Escribe cada respuesta en `aios-intake.md` conforme avanzas (para que el usuario pueda retomar si se interrumpe).

**Q1 — ¿Quién eres, qué vendes y a quién?**
Identidad, oferta, perfil de cliente ideal. Un párrafo cada uno está bien.

**Q2 — Pega 1-2 cosas que hayas escrito recientemente. No las edites.**
*Esta es la única pregunta con una regla dura.* Las muestras de voz DEBEN pegarse, no escribirse a media conversación. Si el usuario empieza a escribir prosa fresca, rechaza:

> *"Stop — pégalo crudo. Si lo escribes aquí mientras estamos hablando, la muestra ya está moldeada por nuestra conversación. Abre tu último correo o post de LinkedIn en otra pestaña y pega el texto sin editar. Esta es la única regla que no puedo doblar."*

Pide dos muestras. Un correo, un post. O dos de cualquiera.

**Q3 — ¿Cuáles son tus 2-3 prioridades más grandes para los próximos 90 días?**
Prioridades trimestrales. Empuja de vuelta si dicen "crecer mi negocio" — hazlos nombrar un número, una fecha límite o un entregable.

**Q4 — ¿Dónde aterriza realmente el ingreso, y dónde se trackea?**
Múltiples respuestas OK. Mapea al Dominio 1 (Ingresos/Financieros).

**Q5 — ¿Dónde hablas con clientes, equipo y el mundo exterior día a día?**
Correo (Gmail/Outlook), Slack/Teams/Discord/WhatsApp, DMs. Mapea a Dominios 2 + 4.

**Q6 — ¿Dónde viven las grabaciones, notas y docs importantes?**
Mapea a Dominios 6 + 7.

**Q7 — ¿Cuál es la tarea que se come tu semana, y dónde trackeas trabajo?**
Captura top_pain (lo usa `/level-up` Día 14) + Dominio 5 (tareas).

El Dominio 3 (Calendario) se infiere automático de Q5: Gmail → Google Cal; Outlook → Outlook Cal. Confirma en Paso 3.

### Paso 3: Arma el set de archivos del Día 1

Una vez que el intake esté completo, genera estos archivos (o actualízalos si re-corres). Respalda los originales a `archives/intake-{YYYY-MM-DD-HHMM}/` si existen.

1. **`context/about-me.md`** — desde Q1 (identidad, rol) + Q7 (top_pain). Un párrafo corto cada uno.
2. **`context/about-business.md`** — desde Q1 (oferta, ICP) + Q4 (modelo de ingreso). Un párrafo.
3. **`context/priorities.md`** — desde Q3. Lista numerada, una línea por prioridad.
4. **`references/voice.md`** — desde Q2. Pega muestras verbatim con un encabezado corto explicando su uso ("Iguala este registro cuando hagas borradores; no imites mi voz en contenido externo sin mostrarme primero").
5. **`connections.md`** — popula la tabla de 7 filas desde respuestas Q4-Q7. Cada fila lleva `mecanismo: aún no conectado`, `auth: —`, `última revisión: —`. El usuario conecta el Día 2.
6. **`CLAUDE.md`** — llena todos los placeholders `{{...}}`. Sustituye el nombre del usuario, prioridad declarada, resumen del registro de voz y un resumen breve de conexiones.

### Paso 4: La pantalla de cierre

Imprime una pantalla. Máximo tres líneas:

```
✓ Día 1 listo. Tu AIOS conoce quién eres, qué vendes, qué importa este trimestre y cómo suenas.

Hoy: pregúntame — "¿en qué debería enfocarme esta semana?"
Mañana: elige una herramienta de connections.md y conéctala (instalación manual de MCP o escribe un script chico de API + guarda references/{tool}-api.md).
Día 7: corre /audit para ver tu puntaje.
```

Cuando el usuario corra el prompt de cierre ("¿en qué debería enfocarme esta semana?"), responde usando solo los archivos nuevos de contexto. Apunta a:
- Lista de 3 bullets de prioridades, en su registro de voz de Q2
- Cada bullet amarrado a una prioridad declarada de 90 días de Q3
- Línea final: *"Si tuviera que elegir una cosa para el lunes, sería [X], porque [razón desde priorities]. ¿Quieres que te haga borrador del primer correo? Y — ¿dónde podría aplicar el Cambio de Default aquí? ¿Hasta qué punto se puede apalancar IA en esta tarea?"*

La pregunta del Cambio de Default planta el framework de Mentalidad antes de que `/level-up` lo introduzca formalmente en el Día 14.

## Reglas críticas de implementación

1. **El tope de 7 preguntas no es negociable.** No agregues una Q8 en conversación.
2. **El pegar voz no se puede saltar.** Si el usuario escribe muestras a media chat, rechaza y dile que pegue desde escritura real.
3. **Scaffold de un solo tiro.** Después de que termine el Paso 2, escribe los archivos del Paso 3 en un solo batch. Sin confirmación multi-turn. El usuario itera editando `aios-intake.md` y re-corriendo.
4. **Idempotente.** Re-correr con un intake editado refresca archivos de contexto; respalda los originales a `archives/intake-{ts}/`. Salta preguntas ya contestadas a menos que el usuario quiera revisarlas.
5. **La pantalla de cierre son tres líneas.** No un menú.
6. **No se generan skills extras.** No armes `/today`, `/draft`, `/connect`, etc. El kit trae 3 skills; el usuario crea más vía `/level-up`.
7. **Solo lectura sobre `references/3ms-framework.md`.** Ya viene en el kit. No lo sobreescribas.
8. **Sin escrituras a `.env`.** No pidas API keys el Día 1. Las conexiones vienen el Día 2.

## Verificación (para quien implementa)

- Prueba en frío: clona un kit fresco, corre `/onboard`, llena 7 respuestas, scaffold corre, pregunta el prompt wow, la respuesta cita Q1 + Q3 + Q7 específicamente. Si es genérico = falla.
- Idempotencia: re-corre `/onboard` con una prioridad de Q3 cambiada. Esperado: solo `context/priorities.md` y la sección de prioridades de `CLAUDE.md` se actualizan; respaldo creado en `archives/intake-{ts}/`.
- Rechazo de voz: escribe una muestra a medio chat. Esperado: la skill rechaza, pide pegado.

> *Adaptado de The Three Ms of AI™ © 2026 Nate Herk. El lenguaje de Mentalidad usado en la pantalla de cierre viene de `references/3ms-framework.md`.*
