# Esquema de la base "🧠 Segundo Cerebro" (Notion)

Una sola base para todo. Las relaciones consigo misma permiten armar jerarquías: **meta → plan → tarea**.

| Propiedad | Tipo | Valores |
|---|---|---|
| Nombre | Título | |
| Tipo | Select | 💡 Idea · 🗺️ Plan · 💼 Negocio · 🎯 Meta · ✅ Tarea |
| Estado | Status | Bandeja · Por hacer · En curso · En pausa · Hecho · Descartado |
| Prioridad | Select | 🔥 Alta · Media · Baja |
| Área | Select | Trabajo · Estudio · Personal · Negocios · Finanzas · Idiomas · Salud · Relación · Extracurricular |
| Fecha | Date | Fecha u hora, con rango opcional |
| Próximo paso | Texto | Siempre una acción concreta |
| Notas | Texto | |
| Evento calendario | URL | Enlace al evento de Google Calendar |
| Pertenece a / Incluye | Relación (misma base) | Tarea → Plan → Meta |
| Creado | Fecha de creación | Automático |

## SQL usado para crearla

```sql
CREATE TABLE (
  "Nombre" TITLE,
  "Tipo" SELECT('💡 Idea':yellow, '🗺️ Plan':blue, '💼 Negocio':green, '🎯 Meta':purple, '✅ Tarea':gray),
  "Estado" STATUS('Bandeja':gray:to_do, 'Por hacer':orange:to_do, 'En curso':blue:in_progress,
                  'En pausa':yellow:in_progress, 'Hecho':green:complete, 'Descartado':red:complete),
  "Prioridad" SELECT('🔥 Alta':red, 'Media':orange, 'Baja':gray),
  "Área" SELECT('Trabajo':blue, 'Estudio':purple, 'Personal':pink, 'Negocios':green, 'Finanzas':yellow,
                'Idiomas':orange, 'Salud':red, 'Relación':pink, 'Extracurricular':brown),
  "Fecha" DATE,
  "Próximo paso" RICH_TEXT,
  "Notas" RICH_TEXT,
  "Evento calendario" URL,
  "Creado" CREATED_TIME
);
-- Después: ADD COLUMN "Pertenece a" RELATION('<DATA_SOURCE_ID>', DUAL 'Incluye' 'incluye')
```
