# ADR-0006 — Monorepo simple sin orquestador de build

- **Estado:** Aceptado
- **Fecha:** 2026-12-03
- **Decisores:** Rol A, Rol B

## Contexto

El proyecto tiene tres artefactos (frontend, backend, mcp-bridge) que comparten contratos. Se podría usar un
monorepo con Turborepo, Nx o workspaces múltiples. Sin embargo, el equipo es de dos personas y el volumen de
paquetes es bajo. Añadir orquestación de build aumenta la configuración y la curva de aprendizaje sin
beneficio proporcional.

## Decisión

Un solo `package.json` en la raíz, un `tsconfig.json` con paths, y un `vitest.config.ts`. Las carpetas
`src/frontend`, `src/backend`, `src/mcp-bridges` y `contracts` son módulos lógicos, no paquetes publicables.
El build produce `dist/frontend`, `dist/backend` y `dist/mcp-bridges`.

## Alternativas consideradas

| Alternativa | Por qué se rechazó |
| --- | --- |
| Turborepo | Cache y pipelines innecesarios para 3 artefactos |
| Nx | Curva de aprendizaje y configuración alta |
| npm workspaces con 4 paquetes | Complejidad de resolución y versionado interno |
| Repos separados | Sincronización de contratos costosa; rompe la SSOT |

## Consecuencias

**Positivas**

- Configuración mínima.
- Un solo `npm ci`, un solo `check`.
- Contratos compartidos sin publicación.

**Negativas**

- Sin cache de build incremental sofisticado.
- Un cambio en `contracts/` recompila todo.
- Escalabilidad limitada si el proyecto crece mucho.

**Mitigaciones**

- `tsc -b` con project references si el tiempo de build se vuelve problema.
- Migración a workspaces documentada como decisión futura (nuevo ADR).

## Cumplimiento

- `docs/05-estructura-monorepo.md`.
- `package.json` único.
- CI con `npm ci && npm run check`.
