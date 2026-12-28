# AplicacionContable — Ingeniería Inversa 

Proyecto Java reconstruido a partir de `AplicacionContable.jar` 

## Error identificado

- **Clase:** `contable.Calculadora`
- **Método:** `calcular(BigDecimal precioUnitario, int cantidad)`
- **Causa original:** `BigDecimal iva = subtotal.multiply(new BigDecimal("0.15")).setScale(2, RoundingMode.HALF_UP);`
- **Corrección:** `BigDecimal iva = baseImponible.multiply(new BigDecimal("0.15")).setScale(2, RoundingMode.HALF_UP);`



