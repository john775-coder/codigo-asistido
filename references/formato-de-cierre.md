# Formato de cierre

## Commits
- Chicos y con un solo propósito. Mensaje en infinitivo: "Validar el complemento en pagos de contado".
- Nunca `git add .`: se agregan los archivos de la tarea, uno por uno.
- Excepción: un revert va en un solo commit, porque partirlo deja estados rotos.
- Después del push, confirmar que `git log origin/<rama>..HEAD` quede vacío.

## PR
- Qué se hizo y por qué (la regla de negocio).
- Cómo se probó, con datos concretos.
- Qué no se verificó, dicho explícitamente.
- Riesgos y cambios de base de datos (o "ninguno").

## Comentario para QA o para quien define
- Qué cambió en pantalla, en lenguaje de usuario.
- Cómo probarlo paso a paso.
- Link del PR.

## Explicación de la persona (3 líneas)
Al final de la tarea, la persona escribe con sus palabras:
1. Qué problema había.
2. Dónde estaba en el código y por qué pasaba.
3. Qué cambió y cómo lo comprobó.

Si no puede explicarlo, el ciclo no terminó: volvé al paso que quedó flojo.
