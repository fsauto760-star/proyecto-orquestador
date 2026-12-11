# 12 — Etapa 1A: Cimientos, Contratos y Configuración Base

| Campo | Valor |
| --- | --- |
| Documento | `docs/12-etapa-1a-cimientos.md` |
| Horizonte | 1 — MVP |
| Duración estimada | 3–5 sesiones de trabajo |
| Responsable | Rol B (ejecución) · Rol A (contratos, revisión) |
| Estado | Listo para ejecutar |

---

## 1. Objetivo

Dejar el repositorio **gobernado y bloqueado** antes de escribir lógica de negocio: ramas, plantillas,
constitución, contratos y configuración MCP. Al terminar, cualquier agente que abra el proyecto sabe qué
puede hacer y qué no.

## 2. Resultado esperado

```text
Al cerrar 1A:
  ✓ main y develop existen y están protegidas
  ✓ agents.md v1.0 aprobado
  ✓ contracts/ con 4 archivos + índice + pruebas de esquema
  ✓ opencode.json válido y audit-server "vacío" que arranca
  ✓ .env.example documentado, .env ignorado
  ✓ plantillas de Issue/PR activas
  ✓ npm run check (lint + tipos + tests de contratos) en verde
```

## 3. Tareas ordenadas

### T1A-01 — Inicializar repositorio y ramas

| Campo | Detalle |
| --- | --- |
| Responsable | Rol B |
| Depende de | — |
| Entregable | Repo con `main`, `develop`, `.gitignore`, `README.md` |
| Criterio | `git branch -a` muestra ambas ramas; `main` protegida en GitHub |

Pasos:

1. `git init` y commit inicial en `main`.
2. Crear `develop` desde `main`.
3. Configurar protección: sin push directo, requiere PR y 1 aprobación.
4. Añadir `.gitignore` según `docs/05-estructura-monorepo.md` §7.

### T1A-02 — Plantillas de Issue y PR

| Campo | Detalle |
| --- | --- |
| Responsable | Rol A |
| Depende de | T1A-01 |
| Entregable | `.github/ISSUE_TEMPLATE/feature-contrato.md`, `bug-qa.md`, `pull_request_template.md` |
| Criterio | GitHub muestra las plantillas al crear Issue/PR |

Contenido mínimo: objetivo, contrato afectado, criterios de aceptación, capa, checklist de frontera,
declaración de alcance (MVP/V2).

### T1A-03 — `agents.md` v1.0

| Campo | Detalle |
| --- | --- |
| Responsable | Rol A |
| Depende de | T1A-01 |
| Entregable | `agents.md` con reglas `FR`, `CT`, `NUM`, `GEO`, `MCP`, `SEC`, `GIT`, `DOC` |
| Criterio | Toda regla tiene ID, enunciado y ejemplo; revisado por Rol B |

Este documento ya existe en el repositorio. La tarea es **revisarlo y aprobarlo**, no reescribirlo.

### T1A-04 — Contratos base

| Campo | Detalle |
| --- | --- |
| Responsable | Rol A (diseño) + Rol B (implementación) |
| Depende de | T1A-03 |
| Entregable | `contracts/project.contract.ts`, `audit.contract.ts`, `extensions.contract.ts`, `feedback.contract.ts`, `index.ts` |
| Criterio | `npm run check` compila; cada esquema tiene pruebas de válido/inválido |

Orden de implementación:

1. `project.contract.ts` — etapas, reglas, prompt, proyecto, inputs.
2. `audit.contract.ts` — severidad, fuente, hallazgo, reporte, `AuditRule`.
3. `extensions.contract.ts` — `Money`, `SpatialRef`, `SkillSpec`, `AsientoContable`, `HardwareBudget`.
4. `feedback.contract.ts` — señal, radar y decisión de adaptación (`docs/06-contratos.md` §6).
5. `index.ts` — reexportaciones.

**Prohibido en esta tarea:** implementar lógica de auditoría, endpoints o componentes.

### T1A-05 — Pruebas de contratos

| Campo | Detalle |
| --- | --- |
| Responsable | Rol B |
| Depende de | T1A-04 |
| Entregable | `tests/contracts/*.spec.ts` |
| Criterio | ≥ 1 caso válido y ≥ 3 inválidos por esquema; cobertura de ramas ≥ 90 % en `contracts/` |

Casos obligatorios: ver `docs/06-contratos.md` §9.

### T1A-06 — Configuración del proyecto Node

| Campo | Detalle |
| --- | --- |
| Responsable | Rol B |
| Depende de | T1A-01 |
| Entregable | `package.json`, `tsconfig.json`, `vitest.config.ts`, ESLint/Prettier |
| Criterio | `npm run check` ejecuta tipos, lint y tests sin errores |

`tsconfig` estricto: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`,
`noImplicitOverride`.

Scripts previstos:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "check": "tsc --noEmit && eslint . && vitest run",
    "test": "vitest",
    "audit:local": "node ./dist/mcp-bridges/audit-server.js --self-check"
  }
}
```

### T1A-07 — `opencode.json` y `audit-server` mínimo

| Campo | Detalle |
| --- | --- |
| Responsable | Rol B |
| Depende de | T1A-04, T1A-06 |
| Entregable | `opencode.json` + `src/mcp-bridges/audit-server.ts` que arranca y expone `get_contracts` |
| Criterio | OpenCode lista el servidor y `get_contracts` devuelve los 4 contratos |

En 1A el servidor solo implementa `get_contracts`. `run_audit` se completa en 1B.

### T1A-08 — Entorno y secretos

| Campo | Detalle |
| --- | --- |
| Responsable | Rol B |
| Depende de | T1A-06 |
| Entregable | `.env.example` documentado; `.env` local ignorado |
| Criterio | `git check-ignore .env` confirma exclusión; ninguna credencial en el historial |

Variables mínimas:

```bash
# .env.example
DATABASE_URL=postgresql://orquestador:orquestador@127.0.0.1:5432/orquestador
GITHUB_TOKEN=ghp_valor_ficticio_solo_lectura
GITHUB_API_BASE=https://api.github.com
ORQUESTADOR_READONLY=1
ORQUESTADOR_TOOLSET=minimal
ORQUESTADOR_MAX_OUTPUT_BYTES=32768
PORT=3000
```

### T1A-09 — CI mínima

| Campo | Detalle |
| --- | --- |
| Responsable | Rol B |
| Depende de | T1A-06 |
| Entregable | Workflow que ejecuta `npm ci && npm run check` en PR |
| Criterio | Un PR con test roto no puede mergearse |

### T1A-10 — Revisión de cierre de 1A

| Campo | Detalle |
| --- | --- |
| Responsable | Rol A |
| Depende de | T1A-01 … T1A-09 |
| Entregable | Checklist de cierre firmado en el PR de etapa |
| Criterio | Todos los ítems de §4 marcados |

## 4. Checklist de cierre de Etapa 1A

- [ ] `main` y `develop` existen, protegidas y con PR obligatorio.
- [ ] Plantillas de Issue y PR visibles en GitHub.
- [ ] `agents.md` aprobado con todas las familias de reglas.
- [ ] `contracts/` compila y exporta tipos + esquemas (incluye `feedback.contract.ts`).
- [ ] Pruebas de contratos verdes y cobertura ≥ 90 % en `contracts/`.
- [ ] `opencode.json` válido contra el esquema de OpenCode.
- [ ] `audit-server` arranca por stdio y responde `get_contracts`.
- [ ] `tech-radar.json` inicial existe y valida contra `TechRadarSnapshotSchema`.
- [ ] `.env.example` completo; `.env` ignorado.
- [ ] CI ejecuta `check` en cada PR.
- [ ] `README.md` explica cómo arrancar.
- [ ] `CHANGELOG.md` registra `0.1.0 — Etapa 1A`.

## 5. Riesgos de la etapa

| Riesgo | Probabilidad | Mitigación |
| --- | --- | --- |
| Contratos sobre-diseñados | Media | Solo campos usados por el MVP + extensiones declaradas |
| `opencode.json` con esquema incorrecto | Media | Validar contra `$schema`; probar arranque real |
| Deriva entre `agents.md` y contratos | Media | Revisión cruzada en T1A-10 |
| Configuración de Windows distinta a Linux | Baja | Rutas POSIX internas, scripts npm portables |

## 6. Lo que NO se hace en 1A

- Endpoints HTTP.
- Motor de auditoría.
- Componentes React.
- Conexión real a GitHub.
- Migraciones de base de datos (se crean en 1B).
- Cualquier elemento de V2.

## 7. Enlaces

- Contratos: [`06-contratos.md`](06-contratos.md)
- Estructura: [`05-estructura-monorepo.md`](05-estructura-monorepo.md)
- Retroalimentación: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Siguiente etapa: [`13-etapa-1b-nucleo.md`](13-etapa-1b-nucleo.md)
