# Preguntas de negocio antes de programar

Muchos rechazos de QA vienen de programar sobre una definición que nadie escribió. Antes de tocar código, verificá que estas respuestas existan por escrito (en la tarjeta, el ticket o la especificación):

1. **¿Qué regla manda?** Si hay dos fuentes posibles (por ejemplo, el término de pago del proveedor o el de la factura), ¿cuál decide?
2. **¿Qué pasa en los bordes?** Sin datos, valores mixtos, montos en otra moneda, residuos de centavos, registros sin relación.
3. **¿Con y sin filtros se comporta igual?** Rangos de fechas, estados, "todos".
4. **¿Qué es "lo de antes"?** Si piden volver a un comportamiento anterior, identificar la versión exacta (fecha, PR o commit).
5. **¿Cómo se valida?** Contra qué reporte, pantalla o cálculo lo va a comparar QA o el cliente.

## Cómo preguntar
- Una pregunta por tema, con opciones concretas (a / b) y un ejemplo con datos reales.
- Si encontraste una consecuencia que quien define no conoce (por ejemplo, "si quitamos esto, el saldo sale 83,752 por debajo"), mostrala con números antes de que decida.
- Al recibir la respuesta, repetila para confirmar: "Entonces la regla es X, ¿correcto?", y dejala escrita en la tarjeta.
