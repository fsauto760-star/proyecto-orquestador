# ADR-0005 — Aritmética decimal exacta para dinero

- **Estado:** Aceptado
- **Fecha:** 2026-12-03
- **Decisores:** Rol A, Rol B

## Contexto

El módulo contable de la V2 calculará costos, márgenes y balances. Usar `float` (IEEE 754) introduce errores
de redondeo acumulativos: `0.1 + 0.2 !== 0.3`. En contabilidad, un centavo de diferencia invalida un cierre.

## Decisión

1. **Prohibido** `float`/`double`/`number` para dinero, impuestos, saldos o inventario.
2. **MVP:** enteros en centavos (`centavos: bigint`) con nombre de campo terminado en `Centavos`.
3. **V2:** `Decimal` en Python y `NUMERIC(18,4)` en PostgreSQL.
4. El redondeo se aplica en un único módulo con política explícita (`HALF_UP` por defecto para moneda).
5. La comparación de importes es exacta sobre enteros.

## Alternativas consideradas

| Alternativa | Por qué se rechazó |
| --- | --- |
| `number` con redondeo a 2 decimales | Error acumulativo; no auditable |
| `string` libre | Sin aritmética; errores de formato |
| Librería decimal en el MVP | Dependencia innecesaria si se usan centavos |
| `NUMERIC` sin política de redondeo | Resultados inconsistentes entre módulos |

## Consecuencias

**Positivas**

- Exactitud demostrable.
- El auditor detecta violaciones (`NUM-01`).
- Compatible con doble partida.

**Negativas**

- Conversión en los bordes (entrada/salida).
- `bigint` no se serializa directo a JSON (requiere string).
- Más verboso que `number`.

**Mitigaciones**

- Contrato `Money` con `centavos: bigint` y serialización a string.
- Utilidad única de conversión y formato.
- Pruebas de suma, resta y redondeo.

## Cumplimiento

- Reglas `NUM-01` a `NUM-05` en `agents.md`.
- `MoneySchema` en `extensions.contract.ts`.
- `NUMERIC(18,4)` reservado en `docs/09-modelo-datos.md`.
