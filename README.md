# 🧠 Segundo Cerebro: mi agente personal de IA

Un agente de IA que conecta **Notion** y **Google Calendar** para capturar mis ideas, planes, negocios, metas y tareas **en lenguaje natural**, organizarlos y agendarlos sin chocar con mi rutina.

> Lo diseñé yo y lo construí con **Claude Code** (noviembre 2026). Soy analista de mercado, no programadora: este proyecto es mi primer agente de IA.

---

## 😩 El problema

Trabajo de 8 a. m. a 6 p. m., paso 4 horas al día en el bus y, además, estudio Machine Learning, aprendo GitHub, avanzo mi tesis y tengo citas personales. Mis ideas quedaban sueltas en notas y mi calendario no reflejaba lo que realmente quería avanzar.

## 💡 La idea y solución

Le escribo al agente como le escribiría a una asistente:

> **Yo:** "Hacer curso de machine learning de proyectos de Instagram u otro que me recomiendes"
>
> **Agente:** lo guarda como 🗺️ Plan en el área Estudio, recomienda opciones gratuitas (Kaggle Learn, Andrew Ng), revisa mi calendario, ve que de lunes a viernes no tengo huecos (trabajo + bus) y propone 8 sesiones de 1 h 30 min en fines de semana. Cuando le digo "sí", crea los 8 eventos y 8 tareas en Notion enlazadas al plan.

> **Yo:** "El sábado de 8 a 10 tengo una cita médica"
>
> **Agente:** crea el evento, detecta que choca con mi bloque de tesis de las 9:00, lo mueve solo ese sábado a las 3 p. m. y me prepara una lista de preguntas para la consulta.

> **Yo:** "No pude hacer las clases, hay que reprogramar todo"
>
> **Agente:** encuentra las tareas vencidas, corre todo el plan una semana (calendario + Notion) y retrasa el recordatorio de GitHub hasta después de crear mi cuenta.

## ⚙️ Qué hace

| Función | Cómo |
|---|---|
| **Capturar** | Divide el mensaje en elementos, infiere tipo, área, prioridad, fecha y un *próximo paso* accionable |
| **Organizar** | Una sola base de Notion con relaciones meta → plan → tarea |
| **Agendar** | Elige el calendario según el área (trabajo, estudio, personal…) y revisa choques antes de crear eventos |
| **Reprogramar** | Mueve tareas y eventos juntos cuando algo cambia |
| **Resumen diario** ☀️ | Tarea programada (L–V): agenda del día, vencidos y top 3 con huecos libres sugeridos |
| **Revisión semanal** 📅 | Tarea programada (domingos): logros, metas estancadas y bloques propuestos para la semana |

## 🏗️ Arquitectura

```mermaid
flowchart LR
    U[Yo, en lenguaje natural] --> A[Agente en Claude Code<br/>skill /cerebro]
    A -->|MCP de Notion| N[(Base Notion<br/>Segundo Cerebro)]
    A -->|Notion Calendar| G[Google Calendar<br/>calendarios por área]
    S[Tareas programadas<br/>diaria y semanal] --> A
    N --> A
    G --> A
```

- **Claude Code skills:** archivos Markdown con las instrucciones del agente ([`skills/cerebro/SKILL.md`](skills/cerebro/SKILL.md)).
- **Conector MCP de Notion:** lee y escribe la base de datos y el calendario.
- **Tareas programadas:** [`tareas-programadas/`](tareas-programadas/) ejecutan el resumen diario y la revisión semanal.
- **Esquema de la base:** [`notion/esquema.md`](notion/esquema.md).

## 📚 Qué aprendí

- A **diseñar un agente**: definir modos (capturar, consultar, actualizar, desglosar), reglas y formato de respuesta.
- Que el valor no está solo en la IA sino en las **reglas de negocio**: revisar choques, nunca borrar (marcar como descartado), no invitar a nadie, un próximo paso concreto siempre.
- A modelar datos en Notion (estados, prioridades, relaciones consigo misma).
- Mis primeros pasos con **Git y GitHub**: este repositorio lo subí yo. 🟩

## 🔜 Próximos pasos

- [ ] Agregar capturas de pantalla del agente funcionando
- [ ] Medir cuántas tareas completo por semana con y sin el agente
- [ ] Conectar mis proyectos de Machine Learning

---

*Los identificadores de mi Notion y mis calendarios están reemplazados por marcadores como `<DATA_SOURCE_ID>`.*
