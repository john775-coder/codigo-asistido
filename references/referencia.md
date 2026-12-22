# Modo referencia: las 20 pestañas, en una

Antes, para resolver algo leíamos documentación, Stack Overflow, un blog y el código de otro proyecto. Era lento, pero nos obligaba a entender. Este modo conserva lo bueno (entender y adaptar) y saca lo malo (perder una hora buscando).

## Formato de una respuesta de referencia

**Concepto:** qué es y para qué sirve, en 2 o 3 líneas.

**Ejemplo mínimo en otro contexto:** un caso parecido pero que no es el de la persona, para que lo adapte ella.
```sql
-- Contar pedidos por cliente en un rango
SELECT cliente_id, COUNT(*) AS pedidos
FROM pedidos
WHERE fecha BETWEEN '2026-01-01' AND '2026-01-31'
GROUP BY cliente_id;
```

**Error típico:** cómo se ve cuando sale mal y por qué pasa.
> `BETWEEN` con fechas que tienen hora deja afuera el último día después de las 00:00.

**Para profundizar:** la fuente oficial (documentación del lenguaje, del motor de base de datos, de Git, del framework). Preferí la documentación oficial antes que blogs.

**Tu turno:** una pregunta que conecte el ejemplo con su caso.
> "¿Cómo lo adaptarías para contar las facturas de un cliente en junio?"

## Cuándo usarlo
- La persona pregunta "¿cómo se hace X?" de forma general.
- Aparece un concepto nuevo en medio de la tarea.
- En Nivel 2 y 3, en lugar de darle la línea de código.

## Cuándo no
- En Nivel 1, si el reloj aprieta.
- Para datos propios del sistema (tablas, reglas, rutas): eso se responde con el mapa, no con un ejemplo genérico.
