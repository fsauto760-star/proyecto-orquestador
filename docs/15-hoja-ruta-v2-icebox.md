# 15 — Horizonte 2: Backlog Icebox (Versión 2)

| Campo | Valor |
| --- | --- |
| Documento | `docs/15-hoja-ruta-v2-icebox.md` |
| Deriva de | Blueprint §7 |
| Estado | Backlog — no se implementa en el MVP |
| Audiencia | Dupla, stakeholders |

---

## 1. Regla del Icebox

El Icebox no es una lista de deseos: es un **contrato de disciplina**. Su función es permitir que una idea
buena se registre sin contaminar el MVP.

```mermaid
flowchart LR
    IDEA["Idea nueva"] --> Q{"¿Necesaria para<br/>cerrar el MVP?"}
    Q -->|sí| MVP["Issue MVP"]
    Q -->|no| ICE["Icebox V2<br/>con prioridad"]
    ICE --> REV["Revisión al cerrar MVP"]
    REV -->|aprobada| V2["Roadmap V2"]
    REV -->|no| ARCH["Archivada"]
```

Criterios para mover algo del Icebox al roadmap:

1. El MVP está cerrado y estable.
2. Existe un usuario concreto que lo necesita.
3. Se conoce el costo operativo (RAM, dependencias, mantenimiento).
4. No obliga a reescribir contratos del MVP.
5. Tiene ADR de activación.

## 2. Mapa de módulos V2

```mermaid
flowchart TB
    subgraph V2["Versión 2"]
        D["Descubrimiento GitHub"]
        S["Generador de Skills"]
        C["Contable y Logístico"]
        G["Motor Espacial"]
        H["Optimización Hardware"]
        V["Visores 3D / Mapas"]
    end
    MVP["MVP estable"] --> D
    D --> S
    MVP --> C
    MVP --> G
    G --> V
    S --> H
```

## 3. Módulo A — Descubrimiento en GitHub

### A.1 Rastreador de soluciones

| Aspecto | Detalle |
| --- | --- |
| Problema | Reinventar librerías que ya existen |
| Entrada | Requerimiento del Prompt Padre |
| Salida | Lista comparada de repositorios con pros/contras |
| Datos evaluados | Estrellas, actividad (últimos 90 días), licencia, issues abiertos, CVE, compatibilidad con el stack |
| Aprobación | Humana explícita; nunca automática |
| Riesgo | Recomendar código malicioso o abandonado |
| Mitigación | Filtro de licencia, análisis de actividad y revisión humana obligatoria |

### A.2 Generador de `SKILL.md`

| Aspecto | Detalle |
| --- | --- |
| Entrada | Prompt Padre + rutas + documentación de librerías aprobadas |
| Salida | `.agents/skills/<nombre>/SKILL.md` |
| Formato | YAML `name`/`description` + `# Objetivo y Alcance` + `# Reglas Obligatorias` + `# Checklist` |
| Restricción | Toda skill se subordina a `agents.md`; no puede relajar reglas |
| Riesgo | Skill que contradice la constitución |
| Mitigación | Validador que compara reglas generadas contra `agents.md` |

## 4. Módulo B — Skills por enfoque científico

| Perfil | Exige | Verificación |
| --- | --- | --- |
| **Matemática** | Modelo exacto, invariantes, aritmética decimal, cotas de error, complejidad | Pruebas de invariante y de error numérico |
| **Física** | Leyes reales, conservación, unidades SI | Test dimensional y de conservación |
| **Geomática** | CRS explícito, planar vs. geodésico, topología OGC, LAS/LAZ | Test con punto conocido y geometría válida |
| **Teórica** | Abstracción formal antes de codificar (FSM, grafos, gramáticas) | Diagrama + test de propiedades |
| **Hardware** | Presupuesto de RAM, chunking, vectorización, Rust para parsing | Benchmark contra umbral |

## 5. Módulo C — Contable y logístico

### C.1 Costos

$$
CF = \text{infraestructura} + \text{licencias} + \text{depreciación}
$$

$$
CV = \text{horas Rol A} + \text{horas Rol B} + \text{tokens} + \text{cloud}
$$

### C.2 Margen por hito

$$
\text{Margen Neto} = \text{Ingreso del Hito} - (CF_{\text{prorrateado}} + CV_{\text{real}})
$$

### C.3 Reglas

| Regla | Detalle |
| --- | --- |
| Aritmética | `Decimal` / `NUMERIC(18,4)`; prohibido float |
| Partida doble | `debe = haber` por asiento |
| Alerta | Costo acumulado > 80 % del presupuesto |
| Cierre | Acta con commit/tag de `main` + docs + balance |
| Trazabilidad | Cada PR mergeado alimenta el costo real del módulo |

### C.4 Modelo reservado

Ver `docs/09-modelo-datos.md` §6 (`accounting_entries`, `milestones`, `cost_entries`).

## 6. Módulo D — Motor espacial

| Capacidad | Tecnología | Requisito previo |
| --- | --- | --- |
| Reproyección | PyProj | Contratos con `SpatialRef` estables |
| Geometrías | Shapely | Validación topológica |
| Persistencia espacial | PostGIS + GiST | Migración y backup |
| Nubes de puntos | PDAL / Laspy | Presupuesto de RAM definido |
| 3D | Open3D | Caso de uso concreto |
| Visualización | MapLibre GL / Three.js | API de geometría estable |

**Restricción de diseño ya cumplida en el MVP:** toda entidad territorial reserva `srid`/`epsg` desde el
contrato (`GEO-01`), de modo que añadir PostGIS no obliga a migrar datos existentes.

## 7. Módulo E — Optimización por hardware

| Técnica | Cuándo | Métrica |
| --- | --- | --- |
| Chunking | Archivos o datasets grandes | RAM pico |
| Vectorización | Cálculo numérico | Tiempo por lote |
| Rust + stdio | Parsing que excede el presupuesto | ms/archivo |
| Cache por hash | Archivos sin cambios | Tiempo de re-auditoría |
| Lazy loading | Frontend | Bundle inicial |

## 8. Módulo F — Visores técnicos

- MapLibre GL para geometrías 2D.
- Three.js para mallas 3D.
- Carga diferida (lazy) para no afectar el bundle del MVP.
- Contratos `GeoJSONView` y `SceneView` reservados en `extensions.contract.ts`.

## 9. Priorización propuesta

| Prioridad | Módulo | Justificación |
| --- | --- | --- |
| P1 | Descubrimiento GitHub | Reduce retrabajo desde el primer proyecto nuevo |
| P2 | Generador de Skills | Amplifica el valor de la gobernanza |
| P3 | Contable | Requiere datos de uso real del MVP |
| P4 | Espacial | Requiere contratos estables y caso de uso concreto |
| P5 | Visores | Depende del módulo espacial |
| P6 | Optimización avanzada | Solo si el rendimiento del MVP lo exige |

## 10. Costos y esfuerzo estimados (orden de magnitud)

| Módulo | Esfuerzo | Riesgo | Dependencias |
| --- | --- | --- | --- |
| Descubrimiento | M | Medio (calidad de datos) | GitHub API, MVP cerrado |
| Skills | M | Alto (coherencia con `agents.md`) | Descubrimiento |
| Contable | L | Medio (exactitud) | Datos de uso reales |
| Espacial | L | Alto (geodesia, rendimiento) | Contratos + caso de uso |
| Visores | M | Bajo | Espacial |
| Hardware | M | Medio | Perfilado real |

## 11. Lo que nunca se hará

- Escribir en GitHub sin aprobación humana.
- Ejecutar código de repositorios auditados.
- Usar `float` para dinero.
- Persistir geometría sin CRS.
- Activar un MCP sin límite de salida.
- Implementar V2 antes de cerrar el MVP.

## 12. Frontera con el sistema de retroalimentación

El bucle de retroalimentación **no es V2**: es un módulo del MVP (`docs/20`). Lo que pertenece al Icebox es su
automatización:

| Capacidad | MVP (ya planificado) | V2 (Icebox) |
| --- | --- | --- |
| Captura de señales | Formulario, Issue y botón de falso positivo | Ingesta automática de CVE y releases |
| Triaje | Manual con SLA | Priorización asistida |
| Evaluación | Ficha manual + score determinista | Borrador automático de ficha |
| Radar | `tech-radar.json` versionado | Sincronización con GitHub |
| Propagación | Manual guiada por matriz | PR de adaptación generado |
| Verificación | Auditoría + ventana de observación | Canary y rollback automático |
| *Rule packs* | Solo TypeScript/JavaScript | Packs por lenguaje/framework |

**Regla de alcance:** el MVP registra y decide; la V2 automatiza. Automatizar antes de tener datos de uso
sería sobre-ingeniería y rompería la reproducibilidad.

## 13. Enlaces

- Alcance MVP: [`01-vision-alcance.md`](01-vision-alcance.md)
- Retroalimentación (MVP): [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Extensiones de contrato: [`06-contratos.md`](06-contratos.md) §5
- Reservas de datos: [`09-modelo-datos.md`](09-modelo-datos.md) §6
