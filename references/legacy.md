# Reconocimiento de un proyecto existente

## Qué relevar (y cómo)
| Tema | Cómo averiguarlo |
|---|---|
| Lenguaje, framework y versiones | Archivos de configuración, composer.json, package.json, encabezados del código |
| Estructura de carpetas y capas | Recorrer el árbol: dónde están controladores, modelos, vistas, idioma |
| Recorrido de una pantalla típica | Seguir una pantalla de punta a punta: ruta → controlador → modelo → SQL → plantilla |
| Acceso a datos | Cómo se arman las consultas, cómo se escapan los valores, prefijo de tablas, transacciones |
| Permisos y seguridad | Cómo se validan permisos en el servidor |
| Textos | Si usa archivos de idioma y cómo se nombran las claves |
| Estilo | Nombres de funciones y variables, indentación, formato de comentarios y docblocks |
| Utilidades existentes | Helpers de fechas, monedas, exportación, PDF, AJAX |
| Git | git log para el formato de los mensajes, nombres de ramas, ramas base y destino de los PR |
| Pruebas | Si hay tests automáticos o solo pruebas manuales |
| Ambientes | Configuración local vs. QA vs. producción; nada local debe apuntar a producción |

## Resultado
Un resumen de una página con lo relevado y 3 o 4 ejemplos de archivos que sirven de modelo. Se guarda en el contexto del proyecto con el OK de la persona.

## Cuando aparece algo que no cierra
- Código que contradice la convención general: preguntá si es la excepción o la nueva regla.
- Funciones duplicadas: usá la más reciente o la más usada, y avisá.
- Deuda técnica: anotala aparte; no se arregla dentro de una tarea que no la pide.
