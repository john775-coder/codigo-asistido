# Priorización

## Categorías

| Categoría | Criterio | Ejemplos |
|---|---|---|
| **Urgente hoy** | Vence hoy, bloquea a otra persona o es un rechazo de QA del sprint en curso | Tarea rechazada con el cierre de sprint hoy; PR que otro necesita para avanzar |
| **Importante** | Suma valor y tiene fecha cercana, pero no bloquea a nadie hoy | Tarea nueva del sprint; mejora pedida por quien define |
| **Puede esperar** | Sin fecha o de baja prioridad | Deuda técnica, limpieza, mejoras propias |
| **Bloqueada** | Depende de una respuesta o de otra tarea | Regla de negocio sin definir; esperando review |

## Orden sugerido dentro de "Urgente hoy"
1. Lo que bloquea a otras personas (reviews pedidas, respuestas pendientes).
2. Rechazos de QA (el trabajo ya hecho que volvió).
3. Lo que vence hoy.
4. Lo nuevo.

## Formato de la lista
Una línea por tarea:
`[Urgente hoy] Proyecto · Tarea · Qué falta · Por qué es urgente`

## Señales de alerta para avisar
- Tareas que figuran vencidas pero ya están hechas (el estado no está al día).
- Tareas "Bloqueadas" hace más de dos días: sugerir un recordatorio a quien tiene que responder.
- Más de tres tareas "Urgente hoy": decirlo y proponer qué se negocia para mañana.
