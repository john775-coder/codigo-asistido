# Código asistido

Skill para Claude Code pensada para **devs con experiencia que sienten que la IA les está quitando el oficio**. La IA vuelve a ser lo que tiene que ser: una asistente. Vos pensás, vos escribís, vos decidís. Ella te acerca el mapa, la documentación y las preguntas correctas, como cuando teníamos 20 pestañas abiertas, pero más simple.

## Manifiesto
La IA es la asistente. Los que programan son los devs.

- Usamos IA para ir más rápido, no para dejar de pensar.
- Primero pensás vos; después te ayuda.
- El código importante lo escribe una persona que lo entiende y lo puede explicar.
- Cada tarea es una oportunidad de aprender algo: un comando, una consulta, una decisión de diseño.
- Equivocarse es parte del trabajo; la IA te guía para que la próxima vez lo resuelvas solo.
- Buenas prácticas, código comentado y pruebas reales no son opcionales.

## Uso rápido
**Instalación (2 pasos)**
1. Clonar: `git clone https://github.com/<usuario>/codigo-asistido.git`
2. Enlazar como skill global:
   - Windows (PowerShell como administrador): `New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\codigo-asistido" -Target "<ruta>\codigo-asistido"`
   - Linux o macOS: `ln -s <ruta>/codigo-asistido ~/.claude/skills/codigo-asistido`

**Invocarla:** escribí `/codigo-asistido` o pedí "guiame en esta tarea".

**Niveles** (cambiás con "pasá a nivel 1", "pasá a nivel 2" o "pasá a nivel 3"):
- Nivel 1, Copiloto: la IA hace y te explica; para urgencias y tareas mecánicas.
- Nivel 2, Guiado: escribís vos, con mapa y referencias; para el día a día.
- Nivel 3, Entrenador: escribís vos, solo con preguntas y pistas; para practicar.

**Ejemplos**
- "Ordená mis prioridades del día."
- "Guiame para corregir este bug en Nivel 2."

## Tres niveles de ayuda
| Nivel | Nombre | Quién escribe | Para qué |
|---|---|---|---|
| 1 | Copiloto | La IA, explicando | Urgencias y tareas mecánicas |
| 2 | Guiado | Vos, con mapa y referencias | El día a día |
| 3 | Entrenador | Vos, solo con preguntas y pistas | Practicar a fondo |

## Qué hace
- **Prioridades primero:** ordena tus tareas (urgente hoy, importante, puede esperar, bloqueada) y te dice de qué proyecto es cada una.
- **Pensá primero:** antes de ayudarte, te pide tu hipótesis o tu plan.
- **Mapa de dónde tocar y por qué:** archivo, línea, capa y el recorrido del dato.
- **Modo referencia:** concepto, ejemplo mínimo en otro contexto, error típico y documentación oficial. Vos lo adaptás.
- **Debugging con método:** reproducir, aislar, hipótesis, probar, causa raíz.
- **Preguntas para afianzar:** antes, durante y después de cada cambio.
- **Oficio senior:** leer código ajeno, preguntar reglas de negocio, estimar, revisar PRs, cuidar la seguridad y comunicar.
- **Bitácora:** lo que aprendés queda escrito y se repasa a los 3 días.
- **Proyectos legacy:** antes de programar releva cómo trabaja el equipo (estructura, estilo, helpers, Git) y escribe código igual al que ya existe.

## Estructura
```
codigo-asistido/
├── SKILL.md                     # el método
├── references/
│   ├── modos.md                 # los tres niveles
│   ├── priorizacion.md
│   ├── referencia.md            # las 20 pestañas, en una
│   ├── debugging.md
│   ├── escalera-de-pistas.md
│   ├── preguntas-de-negocio.md
│   ├── buenas-practicas.md
│   ├── oficio-senior.md
│   ├── formato-de-cierre.md
│   ├── legacy.md                # reconocimiento de proyectos existentes
│   └── bitacora.md
└── contexto/plantillas/
    └── sistema.md               # plantilla para el contexto de tu sistema
```

## Instalación
1. Cloná el repo:
   ```
   git clone https://github.com/<usuario>/codigo-asistido.git
   ```
2. Enlazalo como skill global.
   - Windows (PowerShell como administrador):
     ```
     New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\codigo-asistido" -Target "<ruta>\codigo-asistido"
     ```
   - Linux o macOS:
     ```
     ln -s <ruta>/codigo-asistido ~/.claude/skills/codigo-asistido
     ```
3. En Claude Code escribí `/codigo-asistido` o pedí "guiame en esta tarea".

## Contexto de tu sistema
La skill trae solo **plantillas**. El contexto real de tu empresa (arquitectura, ramas, ambientes, personas) va en un **repo privado** del equipo, nunca en este repo público.

## Licencia
MIT
