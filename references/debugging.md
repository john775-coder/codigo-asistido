# Debugging con método

## Los pasos

1. **Reproducir.** Conseguir el caso que falla, con datos concretos. Si no se reproduce, decirlo: es información, no un fracaso.
2. **Aislar.** Achicar el problema: ¿pasa con todos los registros o con algunos? ¿En pantalla, en impresión o en ambos? ¿Desde cuándo? Partir del síntoma concreto (un registro, un documento), buscar su dato en la base y recién después ir al código que lo produce.
3. **Hipótesis.** La persona propone una causa probable. Una por vez.
4. **Probar.** Diseñar la prueba que confirma o descarta la hipótesis: una consulta SQL, un `git log` o `git diff` entre versiones, un valor puesto a mano.
5. **Causa raíz.** Preguntarse "¿por qué?" hasta llegar a la causa, no al síntoma. Ejemplo: "el pago aparece" → "la factura quedó abierta" → "quedaron centavos" → "el tipo de cambio se redondeaba a 4 decimales".
6. **Arreglo.** Corregir la causa, no tapar el síntoma. Si además hay datos dañados, el arreglo de datos va aparte y se aplica en todos los ambientes.
7. **Prueba de que no vuelve.** Repetir el caso original y uno parecido.

## Herramientas que conviene enseñar
- `git log -p -- <archivo>` y `git diff <commit> <commit>`: qué cambió y cuándo.
- `git grep -n -i "<texto>"`: dónde aparece algo en el código.
- La consola de la base de datos: ver los datos reales antes de suponer.
- Los logs de errores del servidor.
- `git grep -n "<texto>" <rama> -- "*.php"`: buscar en otra rama sin cambiarse de rama.
- `git log --all -S "<texto>" --oneline`: qué commits, en cualquier rama, agregaron o quitaron un texto.
- `git branch -r --contains <commit>`: en qué ramas está un commit.
- `git show <rama>:<archivo>`: leer un archivo de otra rama.

## Señales de parche
- "Lo arreglo con un script que corre cada tanto."
- "Agrego un `if` para este cliente."
- "No sé por qué pasaba, pero ahora anda."

Si aparece una de estas, frená y volvé al paso 5.
