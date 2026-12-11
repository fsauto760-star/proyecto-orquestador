# 03 — Arquitectura del Sistema

| Campo | Valor |
| --- | --- |
| Documento | `docs/03-arquitectura.md` |
| Deriva de | Blueprint §3, §6 |
| Estado | Aprobado |
| Audiencia | Dupla, agentes de IA |

---

## 1. Vista de contexto

```mermaid
flowchart TB
    subgraph PERSONAS["Personas"]
        A["Rol A — Arquitecto / QA"]
        B["Rol B — Dev / Infra"]
    end

    subgraph HERRAMIENTAS["Herramientas de trabajo"]
        OC["OpenCode CLI"]
        GH["GitHub (Issues, PR, API)"]
    end

    subgraph SISTEMA["Proyecto Orquestador (MVP)"]
        WEB["Consola Web<br/>React + Vite"]
        API["API Backend<br/>Node.js + TypeScript"]
        AUD["Motor de Auditoría<br/>(estático)"]
        DB[("PostgreSQL 16")]
        MCP["audit-server<br/>(MCP stdio)"]
    end

    A --> WEB
    B --> OC
    OC --> MCP
    MCP --> AUD
    WEB -->|HTTP/JSON tipado| API
    API --> AUD
    API --> DB
    API -->|solo lectura| GH
    A --> GH
    B --> GH
```

**Frontera del sistema:** el MVP no ejecuta el código auditado, no escribe en GitHub y no genera skills. Solo
lee, analiza, registra y presenta.

## 2. Capas y responsabilidades

| Capa | Componente | Responsabilidad única | No hace |
| --- | --- | --- | --- |
| Gobernanza | `contracts/`, `agents.md`, `docs/` | Definir verdad y reglas | Ejecutar lógica |
| Presentación | `src/frontend/` | Editar Prompt Padre, ver contratos y reportes | Hablar con la BD, decidir reglas |
| Aplicación | `src/backend/api/` | Orquestar casos de uso, validar entrada | Analizar código |
| Dominio | `src/backend/auditor/` | Detectar violaciones y producir hallazgos | Persistir, servir HTTP |
| Evolución | `src/backend/feedback/` | Registrar señales, calcular score y gestionar radar y decisiones | Consultar red o actualizar dependencias |
| Integración | `src/backend/github-service/` | Leer árboles, ramas y SHAs | Escribir en GitHub |
| Adaptador | `src/mcp-bridges/` | Exponer herramientas MCP acotadas | Acceder a la BD |
| Persistencia | PostgreSQL | Guardar proyectos, contratos, auditorías, SHAs | Contener reglas de negocio |

## 3. Grafo de dependencias (formal)

Sea $C$ el conjunto de capas $\{contracts, frontend, backend, mcp, tests\}$. La relación permitida es:

$$
E = \{(frontend, contracts),\ (backend, contracts),\ (mcp, contracts),\ (mcp, backend_{pub}),\ (tests, \cdot)\}
$$

Donde $backend_{pub}$ es exclusivamente la API pública del auditor (`src/backend/auditor/index.ts`).

**Invariante de arquitectura:** el grafo $(C, E)$ es un DAG y no existe camino desde `contracts` hacia
ninguna otra capa. Una violación es un ciclo o una arista fuera de $E$.

```mermaid
flowchart LR
    CT[contracts] --> FE[frontend]
    CT --> BE[backend]
    CT --> MC[mcp-bridges]
    CT --> TS[tests]
    BE -->|API pública auditor| MC
    FE --> TS
    BE --> TS
    MC --> TS
```

> Nota: las flechas indican "es importado por". `contracts` no importa nada.

## 4. Componentes del núcleo

### 4.1 Motor de auditoría (`src/backend/auditor/`)

```text
auditor/
├── index.ts              # API pública: auditProject(input): AuditReport
├── rules/
│   ├── index.ts          # Registro de reglas
│   ├── fr-rules.ts       # Fronteras de capa
│   ├── ct-rules.ts       # Contratos
│   ├── num-rules.ts      # Higiene numérica
│   └── geo-rules.ts      # Metadatos espaciales
├── parsers/
│   ├── import-parser.ts  # Extrae imports y resuelve rutas
│   └── file-scanner.ts   # Recorre el árbol con límites
├── graph.ts              # Construye y valida el grafo de capas
└── report.ts             # Normaliza, ordena y firma el reporte
```

**Contrato de entrada/salida:** definido en `contracts/audit.contract.ts`. El motor es una función pura:

```ts
auditProject(input: AuditInput): AuditReport
```

Sin red, sin reloj, sin aleatoriedad, sin escritura en disco.

### 4.2 Servicio GitHub (`src/backend/github-service/`)

- `getTree(owner, repo, ref)` — árbol recursivo, truncado si excede el límite.
- `getBranch(owner, repo, branch)` — SHA de la cabeza.
- `getFile(owner, repo, path, ref)` — contenido para auditoría remota.
- `verifySha(expected, actual)` — comparación estricta; falla cerrado.

Reglas: token de solo lectura, `User-Agent` identificable, reintentos con backoff acotado, sin escritura.

### 4.3 API (`src/backend/api/`)

- Validación de entrada con Zod en el borde.
- Errores normalizados (`{ code, message, details }`).
- Sin lógica de auditoría: delega en el motor.
- Sin acceso directo a GitHub desde el frontend.

### 4.4 Puente MCP (`src/mcp-bridges/audit-server.ts`)

Expone tres herramientas como máximo en el toolset `minimal`:

| Herramienta | Entrada | Salida | Límite |
| --- | --- | --- | --- |
| `get_contracts` | — | Lista de contratos y versiones | 8 KB |
| `run_audit` | ruta o `owner/repo@sha` | Reporte resumido | 32 KB |
| `get_rules` | — | Catálogo de reglas activas | 8 KB |

### 4.5 Consola web (`src/frontend/`)

- Rutas: `/proyectos`, `/proyectos/:id`, `/proyectos/:id/prompt`, `/proyectos/:id/contratos`,
  `/proyectos/:id/auditorias`, `/proyectos/:id/etapas`.
- Estado de servidor con cliente HTTP tipado contra `contracts/`.
- Sin lógica de negocio: solo presentación y validación de formulario.

## 5. Flujos principales

### 5.1 Ejecutar una auditoría

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant FE as Consola Web
    participant API as API
    participant AUD as Motor Auditor
    participant DB as PostgreSQL
    participant GH as GitHub (read-only)

    U->>FE: Selecciona proyecto y fuente
    FE->>API: POST /api/projects/:id/audits {source}
    API->>API: Valida con AuditInputSchema
    alt fuente = github
        API->>GH: getTree(owner, repo, ref)
        GH-->>API: árbol + sha
        API->>API: verifySha(esperado, actual)
    else fuente = local
        API->>API: resuelve ruta confinada
    end
    API->>AUD: auditProject(input)
    AUD-->>API: AuditReport
    API->>DB: INSERT audit_run + findings
    API-->>FE: 201 {auditId, resumen}
    FE-->>U: Tabla de hallazgos por severidad
```

### 5.2 Actualizar el Prompt Padre

```mermaid
sequenceDiagram
    autonumber
    actor A as Rol A
    participant FE as Consola Web
    participant API as API
    participant DB as PostgreSQL

    A->>FE: Edita prompt y criterios
    FE->>API: PUT /api/projects/:id/prompt {content, expectedVersion}
    API->>API: Valida PromptPadreSchema
    API->>DB: SELECT version FOR UPDATE
    alt version != expectedVersion
        API-->>FE: 409 CONFLICT
    else ok
        API->>DB: INSERT prompt_version (n+1)
        API-->>FE: 200 {version}
    end
```

Control optimista obligatorio: dos ediciones concurrentes no se pisan.

### 5.3 Transición de etapa

```mermaid
stateDiagram-v2
    [*] --> ETAPA_1A
    ETAPA_1A --> ETAPA_1B: sin hallazgos BLOCKER + checklist 1A
    ETAPA_1B --> MVP_CERRADO: sin hallazgos BLOCKER + DoD completo
    ETAPA_1A --> ETAPA_1A: hallazgos abiertos
    ETAPA_1B --> ETAPA_1B: hallazgos abiertos
    MVP_CERRADO --> ICEBOX_V2: nueva idea fuera de alcance
```

La transición es una operación del backend que verifica: (a) no hay auditorías `BLOCKER` abiertas, (b) el
SHA registrado coincide con el auditado, (c) el checklist de la etapa está completo.

## 6. Puntos de extensión para V2

Diseñados ahora, implementados después. Ninguno altera el núcleo.

| Punto de extensión | Dónde vive | Contrato | Activación |
| --- | --- | --- | --- |
| Reglas de auditoría adicionales | `auditor/rules/` | `AuditRule` | Registro por configuración |
| Fuente de código remota | `github-service/` | `CodeSource` | Nueva implementación de la interfaz |
| Generador de skills | `src/backend/skills/` (reservado) | `SkillSpec` en `extensions.contract.ts` | Servicio independiente |
| Motor espacial | `src/backend/geo/` (reservado) | `SpatialRef` | Servicio Python vía MCP |
| Contabilidad | `src/backend/accounting/` (reservado) | `AccountingEntry`, `Money` | Módulo aislado |
| Visores 3D/mapa | `src/frontend/` (reservado) | `GeoJSONView`, `SceneView` | Componente lazy |

**Regla:** un punto de extensión del MVP es solo una interfaz + un test de tipado. No incluye
implementación, ni dependencia, ni ruta activa.

## 7. Atributos de calidad

| Atributo | Requisito | Mecanismo |
| --- | --- | --- |
| Determinismo | Mismo input ⇒ mismo reporte byte a byte | Orden estable, sin reloj, hash del reporte |
| Rendimiento | < 5 s / 1 000 archivos | Escaneo en streaming, sin AST completo en MVP |
| Memoria | < 256 MB en auditoría | Lectura por archivo, límite de tamaño, sin cache global |
| Contexto del agente | < 32 KB por respuesta MCP | Paginación y resúmenes |
| Seguridad | Sin escritura externa | Token read-only, verificación de SHA |
| Auditabilidad | Todo reporte firmado | `reportHash` + `sha` del repositorio |
| Portabilidad | Windows/macOS/Linux | Rutas normalizadas, sin shell específico |

## 8. Modos de fallo previstos

| Fallo | Detección | Respuesta |
| --- | --- | --- |
| Repo inaccesible | Error HTTP de GitHub | `502 UPSTREAM_UNAVAILABLE`, sin reintento infinito |
| SHA distinto | `verifySha` | `409 SHA_MISMATCH`, auditoría abortada |
| Archivo binario gigante | Límite de tamaño | Se omite y se reporta `INFO` |
| Import no resoluble | Resolución de rutas | Hallazgo `INFO`, no bloquea |
| Contrato inválido | Zod | `422 CONTRACT_INVALID` |
| BD caída | Health check | `503`, la UI muestra estado degradado |

## 9. Despliegue del MVP (local)

```mermaid
flowchart LR
    subgraph HOST["Máquina del desarrollador"]
        FE["Vite dev server :5173"]
        API["Node API :3000"]
        PG[("PostgreSQL :5432")]
        MCP["audit-server (stdio)"]
    end
    BROWSER["Navegador"] --> FE
    FE -->|proxy /api| API
    API --> PG
    OPENCODE["OpenCode CLI"] -->|stdio| MCP
    MCP --> API
```

Sin contenedores obligatorios en el MVP; Docker Compose es opcional para PostgreSQL.

## 10. Decisiones registradas

- [ADR-0001](adr/ADR-0001-contratos-primero.md) — Contratos primero como fuente única de verdad.
- [ADR-0002](adr/ADR-0002-typescript-zod.md) — TypeScript + Zod como mecanismo de contrato.
- [ADR-0003](adr/ADR-0003-mcp-stdio-readonly.md) — MCP local stdio, solo lectura, toolset mínimo.
- [ADR-0004](adr/ADR-0004-postgres-mvp-postgis-v2.md) — PostgreSQL en MVP, PostGIS reservado a V2.
- [ADR-0005](adr/ADR-0005-decimal-exacto.md) — Aritmética decimal exacta para dinero.
- [ADR-0006](adr/ADR-0006-monorepo-simple.md) — Monorepo simple sin orquestador de build.
- [ADR-0007](adr/ADR-0007-retroalimentacion-radar.md) — Retroalimentación por bucle controlado y radar versionado.

## 11. Enlaces

- Contratos: [`06-contratos.md`](06-contratos.md)
- Reglas del auditor: [`07-motor-auditoria.md`](07-motor-auditoria.md)
- Retroalimentación: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- MCP: [`08-mcp-interoperabilidad.md`](08-mcp-interoperabilidad.md)
- Modelo de datos: [`09-modelo-datos.md`](09-modelo-datos.md)
