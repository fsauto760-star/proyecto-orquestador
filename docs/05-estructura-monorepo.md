# 05 — Estructura del Monorepo

| Campo | Valor |
| --- | --- |
| Documento | `docs/05-estructura-monorepo.md` |
| Deriva de | Blueprint §5 |
| Estado | Aprobado |
| Audiencia | Dupla, agentes de IA |

---

## 1. Árbol oficial

```text
proyecto-orquestador/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── feature-contrato.md
│   │   ├── bug-qa.md
│   │   └── senal-tecnologica.md
│   └── pull_request_template.md
├── .agents/
│   └── skills/
│       └── .gitkeep
├── contracts/
│   ├── project.contract.ts
│   ├── audit.contract.ts
│   ├── extensions.contract.ts
│   ├── feedback.contract.ts
│   └── index.ts
├── src/
│   ├── frontend/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   └── main.tsx
│   ├── backend/
│   │   ├── auditor/
│   │   │   ├── rules/
│   │   │   ├── parsers/
│   │   │   ├── graph.ts
│   │   │   ├── report.ts
│   │   │   └── index.ts
│   │   ├── github-service/
│   │   ├── api/
│   │   ├── db/
│   │   │   ├── migrations/
│   │   │   └── queries/
│   │   └── main.ts
│   └── mcp-bridges/
│       └── audit-server.ts
├── tests/
│   ├── contracts/
│   ├── auditor/
│   ├── api/
│   └── fixtures/
├── docs/
│   ├── 00-master-blueprint.md
│   ├── 01-vision-alcance.md
│   ├── … (00 a 20)
│   ├── adr/
│   ├── plantillas/
│   └── ejemplos/
├── agents.md
├── opencode.json
├── tech-radar.json
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── README.md
├── package.json
├── tsconfig.json
└── vitest.config.ts
```

## 2. Regla de propiedad por carpeta

| Ruta | Dueño | Quién puede editarla | Revisión requerida |
| --- | --- | --- | --- |
| `contracts/` | Rol A | Rol A | Rol B (viabilidad) |
| `tech-radar.json` | Rol A | Ambos con decisión registrada | Rol B |
| `agents.md` | Rol A | Rol A | Rol B |
| `docs/` | Rol A | Ambos (con aviso) | Rol A |
| `src/frontend/` | Rol B | Rol B | Rol A |
| `src/backend/` | Rol B | Rol B | Rol A |
| `src/mcp-bridges/` | Rol B | Rol B | Rol A |
| `tests/` | Ambos | Ambos | Quien no escribió |
| `opencode.json`, `.env.example` | Rol B | Rol B | Rol A |
| `tech-radar.json` | Rol A | Ambos (con decisión) | Rol B |
| `.github/` | Rol A | Rol A | Rol B |

## 3. Qué va en cada carpeta

### 3.1 `contracts/`

Solo tipos, esquemas Zod, constantes de dominio y funciones puras de normalización. **Nunca** importa de
`src/`, nunca hace I/O, nunca depende de Express, React o `pg`.

| Archivo | Contenido |
| --- | --- |
| `project.contract.ts` | Proyecto, Prompt Padre, criterios de aceptación, etapas, reglas de frontera |
| `audit.contract.ts` | Entrada/salida de auditoría, hallazgos, severidades, reglas |
| `extensions.contract.ts` | Interfaces reservadas V2 (dinero, espacio, skills, contabilidad) |
| `feedback.contract.ts` | Señal, radar tecnológico y decisión de adaptación (MVP) |
| `index.ts` | Reexporta los tres anteriores; es el único punto de import recomendado |

### 3.2 `src/frontend/`

| Subcarpeta | Contenido | Prohibido |
| --- | --- | --- |
| `components/` | Componentes presentacionales reutilizables | Llamadas HTTP, acceso a estado global de negocio |
| `pages/` | Pantallas y composición de flujo | SQL, imports de backend |
| `services/` | Clientes HTTP tipados con contratos | Lógica de dominio, secretos |
| `styles/` | Tailwind y estilos globales | Estilos inline masivos |

### 3.3 `src/backend/`

| Subcarpeta | Contenido | Prohibido |
| --- | --- | --- |
| `auditor/` | Reglas, parsers, grafo, reporte | HTTP, BD, red |
| `github-service/` | Cliente GitHub read-only | Escritura, tokens en logs |
| `api/` | Rutas, validación, mapeo de errores | Lógica de auditoría duplicada |
| `db/` | Migraciones, consultas parametrizadas | Concatenación de SQL |

### 3.4 `src/mcp-bridges/`

Servidores MCP. Un archivo por servidor. Solo transporte y adaptación: la lógica vive en `backend/auditor`.

### 3.5 `tests/`

| Subcarpeta | Contenido |
| --- | --- |
| `contracts/` | Válidos e inválidos por esquema |
| `auditor/` | Casos de violación y de no-violación |
| `api/` | Contratos HTTP (entrada/salida/errores) |
| `fixtures/` | Repositorios de ejemplo mínimos, sin código real sensible |

## 4. Convenciones de nombres

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Archivos TS | `kebab-case` con sufijo de rol | `audit-report.mapper.ts` |
| Contratos | `<dominio>.contract.ts` | `project.contract.ts` |
| Componentes React | `PascalCase.tsx` | `PromptEditor.tsx` |
| Hooks | `use` + `PascalCase` | `useProjects.ts` |
| Tipos e interfaces | `PascalCase` | `AuditReport` |
| Esquemas Zod | `<Tipo>Schema` | `AuditReportSchema` |
| Constantes | `SCREAMING_SNAKE_CASE` | `MAX_FILE_BYTES` |
| Reglas de auditoría | `<AREA>-<NN>` | `FR-02`, `NUM-01` |
| Tablas SQL | `snake_case` plural | `audit_findings` |
| Variables de entorno | `ORQUESTADOR_*` | `ORQUESTADOR_READONLY` |

## 5. Reglas para agregar estructura

1. Una carpeta nueva en `src/` requiere actualizar este documento **en el mismo PR**.
2. Una carpeta nueva debe declarar su capa, su dueño y sus prohibiciones.
3. Prohibido crear carpetas "temporales" (`tmp/`, `misc/`, `old/`) dentro de `src/`.
4. Los archivos de prueba viven en `tests/`, nunca junto al código productivo.
5. Los fixtures no contienen datos reales de clientes ni credenciales.

## 6. Configuración raíz

| Archivo | Propósito | Versionado |
| --- | --- | --- |
| `opencode.json` | Servidores MCP de OpenCode | Sí |
| `.env.example` | Variables documentadas con valores ficticios | Sí |
| `.env` | Valores reales locales | **No** |
| `.gitignore` | Exclusiones | Sí |
| `tsconfig.json` | Configuración TypeScript estricta | Sí |
| `vitest.config.ts` | Pruebas | Sí |
| `package.json` | Dependencias y scripts | Sí |
| `tech-radar.json` | Snapshot del radar tecnológico (dato versionado) | Sí |

## 7. `.gitignore` mínimo esperado

```gitignore
node_modules/
dist/
coverage/
.venv/
__pycache__/
.env
.env.*
!.env.example
*.log
.DS_Store
Thumbs.db
```

## 8. Enlaces

- Reglas de capa: [`../agents.md`](../agents.md)
- Stack: [`04-stack-tecnologico.md`](04-stack-tecnologico.md)
- Contratos: [`06-contratos.md`](06-contratos.md)
- Radar tecnológico: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
