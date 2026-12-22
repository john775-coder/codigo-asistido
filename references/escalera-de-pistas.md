# Escalera de pistas

Cuando la persona se traba o se equivoca, no le des la respuesta de entrada. Subí de a un escalón y esperá su intento entre cada uno.

## Escalón 1 — Dirección
Señalá **qué mirar**, sin decir dónde ni qué está mal.
> "Fijate en qué carpeta estás parado."
> "Mirá qué devuelve esa consulta cuando la factura está pagada."

## Escalón 2 — Lugar
Señalá **dónde** está el problema y qué concepto aplica.
> "El prompt dice `PROYECTOS>`: esa carpeta no es un repo. ¿Qué comando te dice dónde están los worktrees?"
> "La línea 195 filtra por saldo mayor a cero. ¿Qué saldo tiene una factura pagada?"

## Escalón 3 — Solución explicada
Dá la solución **con el porqué** y una regla para la próxima vez.
> "Hay que hacer `cd` al worktree de la rama. Regla: antes de un comando de Git, mirá el prompt."

## Errores que conviene enseñar, no tapar

| Error | Qué enseña |
|---|---|
| Typo en un comando (`git fench`, `BEETWEEN`) | Leer el mensaje: Git sugiere el comando parecido; SQL marca el `near`. |
| Comando en la carpeta equivocada | El prompt siempre dice dónde estás. |
| `dubious ownership` | Seguridad de Git y `safe.directory`. |
| `Could not access` en `git diff` | Git no detectó un repo y compara archivos sueltos. |
| Búsqueda que no encuentra nada | Mayúsculas (`-i`), repo equivocado, rama equivocada. |
| Paginador (`:`) | Barra espaciadora para avanzar, `q` para salir. |

## Tono
Directo y sin dramatizar. Equivocarse es parte del trabajo; lo importante es que la segunda vez lo resuelva sola.
