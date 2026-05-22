# AIOS Intake

Este es el archivo de source-of-truth para tu AIOS. Llénalo escribiendo, pegando dictado por voz (Whisper Flow / dictado del sistema operativo), o corriendo `/onboard` para una conversación guiada. En cualquier modo, este archivo es lo que `/onboard` lee para armar tu setup del Día 1.

**Tope duro: 7 preguntas.** Cada una se contesta en menos de 60 segundos. No le pienses de más — puedes editar y re-correr `/onboard` cuando quieras.

---

## Q1 — ¿Quién eres, qué vendes y a quién se lo vendes?

Identidad, oferta, perfil de cliente ideal. Un párrafo cada uno está bien.

```
[Tu respuesta aquí]
```

---

## Q2 — Pega 1-2 cosas que hayas escrito recientemente. No las edites.

Un correo, un post de LinkedIn, un DM, un doc — cualquier cosa que suene a ti cuando no estás tratando. **Pega verbatim.** No las escribas a media conversación con Claude — las muestras con forma de chat son peores que no tener muestras (contamina la voz).

```
[Muestra 1 — pega cruda]
```

```
[Muestra 2 — pega cruda]
```

---

## Q3 — ¿Cuáles son tus 2-3 prioridades más grandes para los próximos 90 días?

Prioridades trimestrales. No aspiraciones anuales. Cosas que, si no se hacen para julio, te harían decir "desperdicié el Q2".

```
1. [Prioridad 1]
2. [Prioridad 2]
3. [Prioridad 3]
```

---

## Q4 — ¿Dónde aterriza realmente tu ingreso, y dónde se rastrea?

Múltiples respuestas OK. ¿Stripe? ¿Skool? ¿GoHighLevel? ¿QuickBooks? ¿Una hoja de cálculo? ¿Conta facturación local (factura.com, ContPaqi, Aspel)?

```
[Tu respuesta aquí]
```

---

## Q5 — ¿Dónde hablas con clientes, tu equipo y el mundo exterior día a día?

¿Correo (¿cuál — Gmail / Outlook?)? ¿Slack? ¿Teams? ¿WhatsApp? ¿DMs (Skool / Discord / iMessage)? ¿Teléfono?

```
[Tu respuesta aquí]
```

---

## Q6 — ¿Dónde viven las grabaciones de juntas, notas y documentos importantes?

¿Granola? ¿Otter? ¿Fireflies? ¿Google Drive? ¿Notion? ¿Dropbox? ¿Una carpeta del Desktop que llevas meses queriendo organizar?

```
[Tu respuesta aquí]
```

---

## Q7 — ¿Cuál es la tarea que se come tu semana, y dónde llevas tracking de trabajo actualmente?

El más grande sumidero de tiempo o el trabajo repetitivo pesado. Más dónde viven tareas/proyectos (ClickUp / Asana / Linear / Notion / una libreta).

```
[Tu respuesta aquí]
```

---

Cuando este archivo esté lleno, corre `/onboard` (o re-córrela) y el wizard arma el set de archivos del Día 1: `context/`, `references/voice.md`, `connections.md` poblado y un `CLAUDE.md` lleno.
