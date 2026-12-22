# Buenas prácticas para revisar el código de la persona

## Comentarios
- Comentar **el porqué**: la regla de negocio, el caso borde, la decisión que no es obvia.
- No comentar lo evidente (`// suma 1 a i`).
- Funciones nuevas con docblock: qué hace, parámetros, qué devuelve.
- Seguir el formato de comentarios que ya usa el proyecto.

Ejemplo:
```php
/**
 * Indica si el pago no lleva complemento: tiene facturas y ninguna es a crédito (PPD).
 * Manda el término de pago de cada factura, no el del proveedor.
 *
 * @param int $payment_id
 * @return bool
 */
```

## Código
- El cambio más chico que resuelve la tarea. Sin refactors ni "mejoras" que nadie pidió.
- Nombres claros, en el idioma y estilo del proyecto.
- Una función, una responsabilidad.
- Reutilizar lo que ya existe antes de escribir algo nuevo.

## Seguridad
- Toda entrada del usuario se escapa o va parametrizada en SQL (evita la inyección SQL).
- Permisos y validaciones en el servidor, no solo en la pantalla: una acción también se puede llamar directo por URL.
- Nada de credenciales en el código ni en el repo. Configuración por ambiente fuera del control de versiones.
- Ningún ambiente local apunta a producción.

## Datos y dinero
- Montos y tipos de cambio: guardar con toda la precisión y redondear solo al mostrar.
- Comparar saldos con tolerancia (por ejemplo, menor a 0.01) y no con `== 0`.
- Monedas distintas: convertir antes de sumar o restar.

## Pruebas
- Probar el caso feliz, los bordes (vacío, mixto, otra moneda) y el caso que reportó QA o el cliente.
- Probar como lo usa el usuario (pantalla, impresión, exportación), no solo el código.
- Decir explícitamente lo que no se pudo probar.
