# 09 — Modelo de Datos

| Campo | Valor |
| --- | --- |
| Documento | `docs/09-modelo-datos.md` |
| Deriva de | Blueprint §4, §6.2, §7.2 |
| Estado | Aprobado |
| Audiencia | Rol B (implementación), Rol A (QA) |

---

## 1. Principios

1. **PostgreSQL 16** en el MVP, sin ORM, con SQL parametrizado.
2. **Migraciones versionadas** en `src/backend/db/migrations/NNNN_descripcion.sql`.
3. **Nada se borra físicamente** en entidades auditables: se usa `deleted_at` o estado.
4. **Toda escritura es transaccional** cuando afecta más de una tabla.
5. **Reservas V2** se declaran como comentarios y tipos, no como tablas activas.

## 2. Diagrama entidad-relación (MVP)

```mermaid
erDiagram
    projects ||--o{ prompt_versions : tiene
    projects ||--o{ project_rules : define
    projects ||--o{ audits : registra
    audits ||--o{ audit_findings : contiene
    projects ||--o{ stage_transitions : avanza
    projects ||--o{ github_snapshots : referencia
    projects ||--o{ feedback_signals : origina
    feedback_signals ||--o{ adaptation_decision_signals : vincula
    adaptation_decisions ||--o{ adaptation_decision_signals : agrupa
    tech_radar_entries ||--o{ adaptation_decisions : referencia

    projects {
        uuid id PK
        text nombre
        text repositorio_url
        text rama_activa
        char40 ultimo_sha_validado
        text etapa_actual
        timestamptz creado_en
        timestamptz actualizado_en
        timestamptz deleted_at
    }

    prompt_versions {
        uuid id PK
        uuid project_id FK
        int version
        text contenido
        jsonb criterios
        text autor
        timestamptz creado_en
    }

    project_rules {
        uuid id PK
        uuid project_id FK
        text regla_id
        text capa_origen
        jsonb rutas_prohibidas
        text descripcion
        boolean activa
    }

    audits {
        uuid id PK
        uuid project_id FK
        text estado
        char40 sha
        jsonb resumen
        int archivos_analizados
        int duracion_ms
        char64 report_hash
        timestamptz generado_en
    }

    audit_findings {
        uuid id PK
        uuid audit_id FK
        text regla_id
        text severidad
        text archivo
        int linea
        int columna
        text mensaje
        text evidencia
        text sugerencia
    }

    stage_transitions {
        uuid id PK
        uuid project_id FK
        text etapa_origen
        text etapa_destino
        uuid audit_id FK
        text actor
        timestamptz creado_en
    }

    github_snapshots {
        uuid id PK
        uuid project_id FK
        text owner
        text repo
        text ref
        char40 sha
        timestamptz consultado_en
    }

    feedback_signals {
        uuid id PK
        uuid project_id FK
        text tipo
        text ambito
        text impacto
        text urgencia
        text titulo
        text descripcion
        text evidencia
        text regla_id
        text estado
        timestamptz creado_en
    }

    tech_radar_entries {
        uuid id PK
        text nombre
        text version_objetivo
        text estado
        text ambito
        text categoria
        date desde
        text evidencia
        int score_bp
    }

    adaptation_decisions {
        uuid id PK
        uuid radar_entry_id FK
        text estado
        text alcance
        text plan
        text rollback
        int ventana_observacion_dias
        text owner
        text evidencia
        timestamptz creado_en
    }

    adaptation_decision_signals {
        uuid decision_id FK
        uuid signal_id FK
    }
```

## 3. DDL de referencia

### 3.1 `projects`

```sql
CREATE TABLE projects (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  nombre              TEXT NOT NULL CHECK (char_length(nombre) BETWEEN 3 AND 120),
  repositorio_url     TEXT NOT NULL CHECK (repositorio_url ~ '^https://github\.com/'),
  rama_activa         TEXT NOT NULL DEFAULT 'develop',
  ultimo_sha_validado CHAR(40) CHECK (ultimo_sha_validado ~ '^[0-9a-f]{40}$'),
  etapa_actual        TEXT NOT NULL DEFAULT 'ETAPA_1A'
                      CHECK (etapa_actual IN ('ETAPA_1A','ETAPA_1B','MVP_CERRADO','ICEBOX_V2')),
  creado_en           TIMESTAMPTZ NOT NULL DEFAULT now(),
  actualizado_en      TIMESTAMPTZ NOT NULL DEFAULT now(),
  deleted_at          TIMESTAMPTZ
);

CREATE INDEX idx_projects_etapa ON projects (etapa_actual) WHERE deleted_at IS NULL;
```

### 3.2 `prompt_versions`

```sql
CREATE TABLE prompt_versions (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id  UUID NOT NULL REFERENCES projects(id) ON DELETE RESTRICT,
  version     INTEGER NOT NULL CHECK (version > 0),
  contenido   TEXT NOT NULL CHECK (char_length(contenido) BETWEEN 50 AND 50000),
  criterios   JSONB NOT NULL CHECK (jsonb_array_length(criterios) >= 1),
  autor       TEXT NOT NULL,
  creado_en   TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (project_id, version)
);

CREATE INDEX idx_prompt_versions_project ON prompt_versions (project_id, version DESC);
```

**Inmutabilidad:** no existe `UPDATE` sobre esta tabla. Una corrección crea una versión nueva. Se aplica con
un trigger que rechaza `UPDATE` y `DELETE`.

### 3.3 `project_rules`

```sql
CREATE TABLE project_rules (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  regla_id        TEXT NOT NULL CHECK (regla_id ~ '^FR-[0-9]{2}$'),
  capa_origen     TEXT NOT NULL CHECK (capa_origen IN ('frontend','backend','mcp-bridges')),
  rutas_prohibidas JSONB NOT NULL,
  descripcion     TEXT NOT NULL CHECK (char_length(descripcion) BETWEEN 10 AND 280),
  activa          BOOLEAN NOT NULL DEFAULT TRUE,
  UNIQUE (project_id, regla_id, capa_origen)
);
```

### 3.4 `audits`

```sql
CREATE TABLE audits (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id          UUID NOT NULL REFERENCES projects(id) ON DELETE RESTRICT,
  estado              TEXT NOT NULL
                      CHECK (estado IN ('PENDIENTE','APROBADA','RECHAZADA','ERROR')),
  sha                 CHAR(40) CHECK (sha ~ '^[0-9a-f]{40}$'),
  resumen             JSONB NOT NULL,
  archivos_analizados INTEGER NOT NULL CHECK (archivos_analizados >= 0),
  duracion_ms         INTEGER NOT NULL CHECK (duracion_ms >= 0),
  report_hash         CHAR(64) NOT NULL CHECK (report_hash ~ '^[0-9a-f]{64}$'),
  generado_en         TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audits_project_fecha ON audits (project_id, generado_en DESC);
CREATE INDEX idx_audits_sha ON audits (sha) WHERE sha IS NOT NULL;
```

### 3.5 `audit_findings`

```sql
CREATE TABLE audit_findings (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  audit_id    UUID NOT NULL REFERENCES audits(id) ON DELETE CASCADE,
  regla_id    TEXT NOT NULL CHECK (regla_id ~ '^[A-Z]{2,4}-[0-9]{2}$'),
  severidad   TEXT NOT NULL CHECK (severidad IN ('BLOCKER','MAJOR','MINOR','INFO')),
  archivo     TEXT NOT NULL,
  linea       INTEGER CHECK (linea IS NULL OR linea > 0),
  columna     INTEGER CHECK (columna IS NULL OR columna > 0),
  mensaje     TEXT NOT NULL CHECK (char_length(mensaje) BETWEEN 10 AND 500),
  evidencia   TEXT,
  sugerencia  TEXT
);

CREATE INDEX idx_findings_audit ON audit_findings (audit_id);
CREATE INDEX idx_findings_severidad ON audit_findings (audit_id, severidad);
```

### 3.6 `stage_transitions`

```sql
CREATE TABLE stage_transitions (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id     UUID NOT NULL REFERENCES projects(id) ON DELETE RESTRICT,
  etapa_origen   TEXT NOT NULL,
  etapa_destino  TEXT NOT NULL,
  audit_id       UUID REFERENCES audits(id),
  actor          TEXT NOT NULL,
  creado_en      TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (etapa_origen <> etapa_destino)
);
```

### 3.7 `github_snapshots`

```sql
CREATE TABLE github_snapshots (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id    UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  owner         TEXT NOT NULL,
  repo          TEXT NOT NULL,
  ref           TEXT NOT NULL,
  sha           CHAR(40) NOT NULL CHECK (sha ~ '^[0-9a-f]{40}$'),
  consultado_en TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_snapshots_project ON github_snapshots (project_id, consultado_en DESC);
```

### 3.8 `feedback_signals`

```sql
CREATE TABLE feedback_signals (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id   UUID REFERENCES projects(id) ON DELETE SET NULL,
  tipo         TEXT NOT NULL CHECK (tipo IN (
                 'FALLO_AUDITORIA','FRICCION_USUARIO','OBSOLESCENCIA','VULNERABILIDAD',
                 'NUEVA_TECNOLOGIA','CAMBIO_NORMATIVO','CAMBIO_PROVEEDOR')),
  ambito       TEXT NOT NULL CHECK (ambito IN ('HERRAMIENTA','PROYECTO_AUDITADO')),
  impacto      TEXT NOT NULL CHECK (impacto IN (
                 'CONTRATO','REGLA','STACK','DATOS','UI','PROCESO','SEGURIDAD')),
  urgencia     TEXT NOT NULL CHECK (urgencia IN ('CRITICA','ALTA','NORMAL','BAJA')),
  titulo       TEXT NOT NULL CHECK (char_length(titulo) BETWEEN 10 AND 160),
  descripcion  TEXT NOT NULL CHECK (char_length(descripcion) BETWEEN 20 AND 4000),
  evidencia    TEXT NOT NULL CHECK (char_length(evidencia) >= 5),
  regla_id     TEXT CHECK (regla_id ~ '^[A-Z]{2,4}-[0-9]{2}$'),
  estado       TEXT NOT NULL DEFAULT 'NUEVA'
               CHECK (estado IN ('NUEVA','EN_TRIAJE','ACEPTADA','DUPLICADA','DESCARTADA','CERRADA')),
  creado_en    TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (tipo <> 'FALLO_AUDITORIA' OR regla_id IS NOT NULL)
);

CREATE INDEX idx_signals_estado ON feedback_signals (estado, urgencia);
CREATE INDEX idx_signals_project ON feedback_signals (project_id, creado_en DESC);
```

**Invariante:** una señal `FALLO_AUDITORIA` sin `regla_id` es rechazada por la base, no solo por el contrato.

### 3.9 `tech_radar_entries`

```sql
CREATE TABLE tech_radar_entries (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  nombre           TEXT NOT NULL CHECK (char_length(nombre) BETWEEN 1 AND 120),
  version_objetivo TEXT NOT NULL CHECK (char_length(version_objetivo) BETWEEN 1 AND 40),
  estado           TEXT NOT NULL CHECK (estado IN ('ADOPTAR','PROBAR','EVALUAR','MANTENER','RETIRAR')),
  ambito           TEXT NOT NULL CHECK (ambito IN ('HERRAMIENTA','PROYECTO_AUDITADO')),
  categoria        TEXT NOT NULL CHECK (char_length(categoria) BETWEEN 2 AND 60),
  desde            DATE NOT NULL,
  evidencia        TEXT NOT NULL CHECK (char_length(evidencia) >= 5),
  score_bp         INTEGER CHECK (score_bp IS NULL OR score_bp BETWEEN 0 AND 10000),
  UNIQUE (nombre, ambito)
);
```

**Invariante:** `score_bp` es entero en puntos base; la base rechaza cualquier valor decimal. El snapshot
versionado `tech-radar.json` se deriva de esta tabla y es el que lee el auditor sin red.

### 3.10 `adaptation_decisions`

```sql
CREATE TABLE adaptation_decisions (
  id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  radar_entry_id            UUID NOT NULL REFERENCES tech_radar_entries(id) ON DELETE RESTRICT,
  estado                    TEXT NOT NULL DEFAULT 'PROPUESTA'
                            CHECK (estado IN ('PROPUESTA','APROBADA','EN_CURSO','VERIFICADA','RECHAZADA','REVERTIDA')),
  alcance                   TEXT NOT NULL CHECK (alcance IN (
                              'CONTRATO','REGLA','STACK','DATOS','UI','PROCESO','SEGURIDAD')),
  plan                      TEXT NOT NULL CHECK (char_length(plan) >= 20),
  rollback                  TEXT NOT NULL CHECK (char_length(rollback) >= 20),
  ventana_observacion_dias  INTEGER NOT NULL CHECK (ventana_observacion_dias BETWEEN 7 AND 90),
  owner                     TEXT NOT NULL CHECK (char_length(owner) BETWEEN 2 AND 120),
  evidencia                 TEXT NOT NULL CHECK (char_length(evidencia) >= 5),
  creado_en                 TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_decisions_estado ON adaptation_decisions (estado, creado_en DESC);
```

**Invariante:** una decisión no se aprueba sin `plan` y `rollback` reales. La ventana mínima de 14 días para
`ADOPTAR` se valida en el caso de uso, porque depende del estado del radar en el momento de la transición.

### 3.11 `adaptation_decision_signals`

```sql
CREATE TABLE adaptation_decision_signals (
  decision_id UUID NOT NULL REFERENCES adaptation_decisions(id) ON DELETE CASCADE,
  signal_id   UUID NOT NULL REFERENCES feedback_signals(id) ON DELETE RESTRICT,
  PRIMARY KEY (decision_id, signal_id)
);
```

Tabla de unión: una decisión puede responder a varias señales y una señal puede alimentar varias decisiones
(por ejemplo, una CVE y una obsolescencia que apuntan al mismo reemplazo).

## 4. Invariantes de datos

| Invariante | Verificación |
| --- | --- |
| `projects.ultimo_sha_validado` solo se actualiza con auditoría `APROBADA` | Trigger o transacción en el caso de uso |
| `prompt_versions` es inmutable | Trigger `BEFORE UPDATE OR DELETE` |
| `audits.resumen.total` = filas de `audit_findings` | Verificación en la transacción de inserción |
| `audits.estado = 'APROBADA'` ⇒ 0 blockers y 0 majors | Check en aplicación + consulta de control |
| `stage_transitions.audit_id` obligatorio si destino ≠ origen | Check de aplicación |
| Un proyecto no retrocede de etapa sin transición explícita | Check en el caso de uso |
| Toda señal `FALLO_AUDITORIA` tiene `regla_id` | `CHECK` en la tabla |
| `tech_radar_entries.score_bp` es entero entre 0 y 10 000 | `CHECK` en la tabla |
| `(nombre, ambito)` del radar es único | `UNIQUE` en la tabla |
| Toda decisión tiene al menos una señal asociada | Verificación en la transacción de inserción |
| Una decisión `VERIFICADA` tiene evidencia de auditoría | Check de aplicación |

## 5. Estrategia de migraciones

```text
src/backend/db/migrations/
├── 0001_init_projects.sql
├── 0002_prompt_versions.sql
├── 0003_project_rules.sql
├── 0004_audits.sql
├── 0005_audit_findings.sql
├── 0006_stage_transitions.sql
├── 0007_github_snapshots.sql
├── 0008_feedback_signals.sql
├── 0009_tech_radar_entries.sql
├── 0010_adaptation_decisions.sql
└── 0011_decision_signals.sql
```

Reglas:

- Numeración secuencial de 4 dígitos; nunca se reutiliza un número.
- Cada migración tiene su `down` documentado en comentario (aunque el MVP no lo ejecute).
- Migraciones idempotentes cuando sea posible (`IF NOT EXISTS`).
- Sin `DROP` en el MVP.
- Toda migración se prueba sobre base vacía y sobre base con datos.

## 6. Reservas para V2

No se crean tablas activas. Se documentan para que el diseño no las contradiga.

| Reserva | Tabla futura | Tipo clave | Nota |
| --- | --- | --- | --- |
| Geometrías | `geo_entities` | `GEOMETRY(Geometry, 4326)` | Requiere PostGIS e índice GiST |
| Contabilidad | `accounting_entries` | `NUMERIC(18,4)` | Doble partida, `CHECK (debe = haber)` |
| Hitos | `milestones` | `UUID` | Presupuesto y cierre |
| Costos | `cost_entries` | `NUMERIC(18,4)` | Fijos y variables por Issue |
| Skills | `skill_specs` | `JSONB` | Generadas por el módulo V2 |
| Descubrimiento | `github_candidates` | `JSONB` | Repos evaluados y aprobados |

**Regla:** ninguna consulta del MVP referencia estas tablas. Se añaden por migración cuando se active V2.

> El sistema de retroalimentación (`feedback_signals`, `tech_radar_entries`, `adaptation_decisions`) **no**
> es una reserva: es parte del MVP y se implementa en la Etapa 1B (T1B-12). Lo que queda en V2 es la
> automatización del bucle, no su registro.

## 7. Operación

| Tarea | Comando (previsto) |
| --- | --- |
| Crear base | `createdb orquestador` |
| Aplicar migraciones | `npm run db:migrate` |
| Revertir última | `npm run db:rollback` |
| Sembrar datos de ejemplo | `npm run db:seed` |
| Verificar integridad | `npm run db:check` |

## 8. Enlaces

- Contratos que mapean estas tablas: [`06-contratos.md`](06-contratos.md)
- API: [`10-api-rest.md`](10-api-rest.md)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- V2 contable/espacial: [`15-hoja-ruta-v2-icebox.md`](15-hoja-ruta-v2-icebox.md)
