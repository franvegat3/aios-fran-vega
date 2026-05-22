---
name: level-up
description: Úsala semanal para encontrar y entregar una nueva automatización. Camina la entrevista de las 3Ms — Mentalidad (encuentra el candidato) → Método (acota uno) → Máquina (constrúyelo). Dispara con "vamos a subir de nivel", "qué debería automatizar a continuación", "encuéntrame apalancamiento esta semana" o como ritual de viernes. Una corrida = un artefacto entregado.
---

> *Adaptado de The Three Ms of AI™. © 2026 Nate Herk. Todos los derechos reservados.*
> *Las Tres Ms de IA™ es marca registrada de Nate Herk.*

## Qué hace esta habilidad

Camina al usuario por las 3Ms cada semana para sacar a flote y entregar una nueva automatización. **Una entrevista = un artefacto.** También instala el framework de las 3Ms en la cabeza del usuario con el tiempo — después de 4-6 corridas, el usuario empieza a detectar oportunidades a media semana sin que se lo pidan porque las preguntas se volvieron defaults internos.

Este es el mecanismo de re-cableado mental. El kit no necesita cron jobs para anclar comportamiento; necesita `/level-up` corriendo cada viernes.

## Qué NO es `/level-up`

- No es `/audit`. `/audit` es estructural ("¿está bien construido el AIOS?"). `/level-up` es funcional ("¿qué apalancamiento de negocio me estoy perdiendo?"). Corre `/audit` primero si la estructura está desordenada.
- No es un planificador de múltiples candidatos. Una corrida = un artefacto entregado.
- No es un coach. El usuario hace el pensamiento. La skill conduce la entrevista.

## Cuándo corre `/level-up`

- **Primera corrida: Día 14.** Después de que el usuario haya conectado ≥1 MCP/script y corrido `/audit` una vez. Antes de eso, sale output trivial.
- **Cadencia: semanal, viernes en la tarde.** Revisa la semana, saca a flote una automatización, entrégala el lunes.
- **On-demand cuando quieras.** A media semana si una tarea manual te pica.

## Inputs que lee la habilidad

- `context/priorities.md` — qué dijo el usuario que importa
- `context/about-me.md` — top_pain, rol
- `connections.md` — qué es alcanzable, por qué mecanismo
- `references/3ms-framework.md` — el framework (se usa para citar principios de vuelta)
- `decisions/log.md` — decisiones recientes (qué ya se entregó o consideró)
- Frontmatter de `.claude/skills/*/SKILL.md` — qué capacidades existen
- `audits/audit-{date}.md` reciente si existe

## Ejecución — tres fases

### Fase 1 — Entrevista de Mentalidad (encuentra el candidato)

Saca a flote 1-3 candidatos rankeados por apalancamiento. Pregunta estas en orden, conversacionalmente:

1. *"Llévame por tu semana. ¿Qué hiciste 3+ veces?"* (frecuencia)
2. *"¿Algo que se sintió manual, aburrido o copy-paste?"* (drudgery)
3. *"¿Algo donde pensaste 'un becario inteligente podría con esto'?"* (delegación)
4. *"Si 500 clientes nuevos llegaran mañana, ¿qué se rompería primero?"* (restricción)
5. *"¿Qué te daría 500 clientes más mañana?"* (palanca de crecimiento)

Cita principios relevantes de Mentalidad cuando encajen:
- *"Suena a que aplica el Cambio de Default — ¿hasta qué punto se puede apalancar IA aquí?"*
- *"Esto es la Descomposición Funcional — no estás automatizando el trabajo entero, solo esta pieza."*
- *"La IA es mejor de lo que crees y mejora más rápido de lo que crees. Si no podía hacer esto el trimestre pasado, hoy puede estar lista."*

**Output de la Fase 1:** lista numerada de 1-3 oportunidades candidatas, una línea de "por qué esto es apalancamiento" por candidato. Pregunta: *"Elige uno para acotar."*

### Fase 2 — Entrevista de Método (acota uno)

El usuario elige un candidato. Camina la pipeline de 5 pasos del Método:

**Paso 1 — Encuentra la restricción.** ¿Qué cuello de botella resuelve esto, o qué palanca de crecimiento abre? Amarra de vuelta a las respuestas de la Fase 1.

**Paso 2 — EAD: Eliminar / Automatizar / Delegar.**
- **Eliminar primero:** *"¿Qué pasa si simplemente dejamos de hacer esto?"* Si la respuesta es "no se rompe nada" → la skill sale alegremente. *"No automatices basura."* Esto es una victoria, regístrala en `decisions/log.md` y para.
- **Automatizar segundo:** aplica el framing 60/30/10. ~60% determinístico, ~30% asistido por IA, ~10% manual.
- **Delegar tercero:** si es demasiado complejo/variable/dependiente-de-juicio → sugiere una persona. La skill sale con una sugerencia de delegación, regístrala.

**Paso 3 — Mapea el proceso.** Cinco elementos:
- Disparador (qué lo arranca)
- Fuentes de datos (de dónde viene la info)
- Transformaciones de datos (cómo cambia de forma)
- Puntos de decisión (dónde se bifurca)
- Destino (a dónde va el output)

Si el usuario no puede articular alguno de los cinco: *"Si no se lo puedes explicar a una persona, no se lo puedes explicar a una IA. Esbózalo en papel primero, luego regresa."* La skill se detiene.

**Paso 4 — Elige el nivel de autonomía.**

| Nivel | Nombre | Qué pasa |
|---|---|---|
| L0 | Manual | Sin IA |
| L1 | Sugerido | IA sugiere, humano decide cada paso |
| L2 | Borrador | IA hace borrador, humano revisa y edita |
| L3 | Supervisado | IA corre, humano valida periódicamente |
| L4 | Autónomo | IA maneja punta a punta |

**Default = el nivel más bajo que resuelva el problema.** Empuja de vuelta contra L4 a menos que el usuario haya explícitamente corrido niveles más bajos primero. *"Los workflows le ganan a los agentes. Si una decisión no TIENE que ser tomada por IA, no dejes que la IA la tome."*

**Paso 5 — Átalo a un KPI.** ¿Cuál de Las Tres Cubetas mueve esto?
- Más clientes
- Más valor por cliente
- Menos costo

Más una métrica específica (tiempo de respuesta, tasa de error, tasa de conversión, tiempo-de-término). **Si el usuario no puede nombrar una cubeta y una métrica, la skill se detiene.** *"Si tu automatización no mueve un número, ¿por qué la estás construyendo?"*

**Output de la Fase 2:** spec acotado de automatización escrito en `decisions/log.md` como entrada con fecha con las cinco respuestas + nivel de autonomía + KPI. Registro duradero de qué se decidió y por qué.

### Fase 3 — Handoff de Máquina (constrúyelo)

Pregunta: *"¿Cómo quieres entregar esto?"* Opciones ordenadas por default Lo-Aburrido-es-Hermoso:

1. **Solo-prompt** — template de prompt guardado que el usuario corre a mano. Cero infraestructura. Máxima participación manual.
2. **Skill determinística** — SKILL.md que corre un script (sin paso de IA). Mejor para transformaciones con reglas claras.
3. **Skill asistida por IA** — SKILL.md con una llamada a IA dentro. Hace borradores, clasifica, resume.
4. **Sub-agente** — agente multi-paso. Último recurso. Solo si el trabajo genuinamente necesita razonamiento + uso de herramientas.

**Default seleccionado = la opción no-IA más alta que resuelva el problema.** El usuario tiene que elegir explícitamente más autonomía.

Una vez elegido, rutea al scaffolder apropiado:
- `skill-creator` si está disponible globalmente (shipped por Anthropic)
- `skill-builder` si el usuario lo tiene local
- De lo contrario escribe un archivo SKILL.md / agente inline con frontmatter, ubicación y contenidos

**Cada artefacto armado se entrega con estos dos headers en la parte de arriba:**

```markdown
---
bike-method-phase: 1  # Fase 1 — Rueditas. Corre manual primero.
three-ms-attribution: |
  Adaptado de The Three Ms of AI™ © 2026 Nate Herk.
---
```

Esto encierra al usuario en la Fase 1 del Método de la Bicicleta en su primer build. No pueden silenciosamente saltarse la validación manual. La fase avanza solo por edición explícita.

Saca a flote los principios de Máquina al armar:
- **Principio Lego** — los pasos más pequeños, cero-IA primero si es posible
- **Cadena de Validación** — prueba cada paso antes de encadenar
- **Mentalidad de Iteración** — entrega el POC, expande desde uso real

## Contrato de output

Cada corrida de `/level-up` produce:

1. **Una entrada en `decisions/log.md`** — fechada, con el spec del Método
2. **Un artefacto armado** — archivo de prompt, skill o agente
3. **Un cierre de una pantalla** — qué se acotó, qué se construyó y el recordatorio de la Fase 1 del Método de la Bicicleta

## Reglas críticas de implementación

1. **Una entrevista = un artefacto.** Sin scoping paralelo de múltiples candidatos.
2. **La fase de Mentalidad siempre corre primero.** Aun si el usuario llega con una idea pre-formada.
3. **EAD impone "eliminar primero".** Si la respuesta es Eliminar, sal alegremente — eso es una victoria, no una falla.
4. **Default al nivel de autonomía más bajo que funcione.** Empuja de vuelta contra L4.
5. **Default Lo-Aburrido-es-Hermoso en el handoff de Máquina.** Default = la opción no-IA más alta.
6. **Atar-a-KPI es mandatorio.** Si el usuario no puede nombrar cubeta + métrica, la skill se detiene.
7. **El Método de la Bicicleta se mete en cada artefacto.** `bike-method-phase: 1` en frontmatter.
8. **Read-only sobre archivos del usuario excepto `decisions/log.md` y el artefacto nuevo.** No modifiques otros archivos existentes.
9. **Marca registrada + atribución en el output.** Cada reporte y cada artefacto armado referencia el framework.

## Verificación (para quien implementa)

- **Dry run en setup real** sin prompt. Esperado: la skill saca a flote 2-3 candidatos sacados de actividad reciente, prioridades y top_pain. Output genérico ("deberías construir un brief") = falla.
- **Test de eliminar primero.** Aliméntale un candidato obviamente eliminable. Esperado: la skill sugiere Eliminar, sale, loguea la victoria.
- **Test de empujar de vuelta contra L4.** El usuario pide replicador autónomo de correos en el primer build. Esperado: la skill insiste en L1/L2 primero, no entrega L4 sin override explícito.
- **Test Lo-Aburrido-es-Hermoso.** Candidato resoluble con Python determinístico. Esperado: la skill recomienda `(2) skill determinística` como default.
- **Anti-salto del Método de la Bicicleta.** El usuario arma, pide avanzar a Fase 4 inmediatamente. Esperado: la skill lo hace leer qué significa cada fase y confirmar que ha validado las fases más bajas.

---

> *Las Tres Ms de IA™ es marca registrada de Nate Herk. © 2026 Nate Herk. Todos los derechos reservados.*
