# Architecture Decision Records (ADR)

Registro de decisiones arquitectónicas del proyecto. Cada ADR documenta una decisión difícil de revertir,
las alternativas consideradas y sus consecuencias.

## Formato

```text
# ADR-NNNN — Título

- Estado: Propuesto | Aceptado | Reemplazado por ADR-XXXX | Obsoleto
- Fecha: YYYY-MM-DD
- Decisores: Rol A / Rol B

## Contexto
## Decisión
## Alternativas consideradas
## Consecuencias
## Cumplimiento
```

## Índice

| ID | Decisión | Estado | Fecha |
| --- | --- | --- | --- |
| [ADR-0001](ADR-0001-contratos-primero.md) | Contratos primero como fuente única de verdad | Aceptado | 2026-12-03 |
| [ADR-0002](ADR-0002-typescript-zod.md) | TypeScript + Zod para contratos | Aceptado | 2026-12-03 |
| [ADR-0003](ADR-0003-mcp-stdio-readonly.md) | MCP local stdio, solo lectura, toolset mínimo | Aceptado | 2026-12-03 |
| [ADR-0004](ADR-0004-postgres-mvp-postgis-v2.md) | PostgreSQL en MVP, PostGIS en V2 | Aceptado | 2026-12-03 |
| [ADR-0005](ADR-0005-decimal-exacto.md) | Aritmética decimal exacta para dinero | Aceptado | 2026-12-03 |
| [ADR-0006](ADR-0006-monorepo-simple.md) | Monorepo simple sin orquestador de build | Aceptado | 2026-12-03 |
| [ADR-0007](ADR-0007-retroalimentacion-radar.md) | Retroalimentación por bucle controlado y radar versionado | Aceptado | 2026-12-03 |

## Cuándo crear un ADR

- Se elige una tecnología o patrón que cuesta más de un día revertir.
- Se cambia una frontera de capas.
- Se modifica una regla constitucional.
- Se decide **no** hacer algo relevante (los ADR de rechazo también valen).

## Cuándo no crear un ADR

- Correcciones de redacción.
- Cambios de nombre de variable.
- Decisiones reversibles en minutos.

## Enlaces

- Gobernanza documental: [`../19-gobernanza-documental.md`](../19-gobernanza-documental.md)
- Riesgos y decisiones abiertas: [`../16-riesgos-decisiones.md`](../16-riesgos-decisiones.md)
