# QA propio antes de entregar

El objetivo: que QA no encuentre nada que pudiste encontrar vos.

## 1. Revisión del código
- El diff contiene solo lo de la tarea: nada de archivos ajenos, debug ni código comentado de más.
- Entradas escapadas o parametrizadas, permisos validados en el servidor, nada de credenciales.
- Comentarios del porqué en lo que no es obvio; estilo igual al del proyecto.
- Sin errores de sintaxis (linter o equivalente del lenguaje).
- Efectos colaterales: qué más usa la función o tabla que tocaste.

## 2. Prueba en la interfaz, en local
- Se prueba en el navegador, como lo usa una persona. Una llamada por consola o curl no reemplaza la prueba visual.
- Nada local apunta a producción: verificarlo antes de arrancar.
- Con datos de prueba propios, que se limpian al terminar.

## 3. Informe (✅ / ❌ en cada punto)
1. Pedidos: cada pedido de la tarea y de cada comentario (también los viejos), cubierto o no, y cómo se verificó.
2. Casos de QA: los ejemplos exactos que dio QA o quien reportó, o el mismo patrón si los datos no existen en local.
3. Bordes: vacío, un solo registro, otra moneda o formato, filtros combinados, usuario con permisos limitados.
4. Regresión: lo que ya funcionaba sigue igual (pantalla, impresión, exportación, otros filtros, otros módulos que usan lo mismo).
5. Visual: comparado con el diseño, captura o mockup pedido: orden, alineación, textos.
6. Origen: si el problema lo introdujo el cambio propio o ya venía así.
7. No verificado: lista explícita de lo que no se pudo probar y por qué.

## 4. Si algo da ❌
Se corrige y se repite el QA completo. Recién con todo en ✅ se pide el OK para entregar.

## 5. Antes de programar, para no fallar después
- Leer todos los comentarios de la tarea, no solo el último.
- Si una regla es ambigua, preguntar antes de programar (`references/preguntas-de-negocio.md`).
- Si es posible, pedir a QA cómo va a probar la tarea y usar sus mismos casos.
