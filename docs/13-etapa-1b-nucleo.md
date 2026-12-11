# 13 — Etapa 1B: Motor de Auditoría, GitHub Read-Only y Consola Web

| Campo | Valor |
| --- | --- |
| Documento | `docs/13-etapa-1b-nucleo.md` |
| Horizonte | 1 — MVP |
| Duración estimada | 8–12 sesiones de trabajo |
| Responsable | Rol B (ejecución) · Rol A (QA y aceptación) |
| Estado | Planificado — depende del cierre de 1A |

---

## 1. Objetivo

Cerrar el ciclo completo: un proyecto se registra, se audita, se visualiza y avanza de etapa con evidencia
verificable.

```mermaid
flowchart LR
    A["Proyecto + Prompt"] --> B["Auditoría"]
    B --> C["Reporte"]
    C --> D{"¿Sin blockers?"}
    D -->|sí| E["Transición de etapa"]
    D -->|no| F["Corrección"]
    F --> B
```

## 2. Orden de construcción

El orden no es negociable: cada bloque depende del anterior.

```text
1B-01  Base de datos y migraciones
1B-02  Motor de auditoría: escaneo + imports
1B-03  Motor de auditoría: reglas FR y CT
1B-04  Motor de auditoría: reglas NUM y GEO
1B-05  Reporte determinista + hash
1B-06  API de proyectos y prompt
1B-07  API de auditorías
1B-08  GitHub read-only + verificación de SHA
1B-09  Servidor MCP completo
1B-10  Consola web
1B-11  Transición de etapa
1B-12  Retroalimentación, radar y adaptación
1B-13  QA de cierre
```

## 3. Tareas detalladas

### T1B-01 — Base de datos y migraciones

| Campo | Detalle |
| --- | --- |
| Entregable | 11 migraciones según `docs/09-modelo-datos.md` |
| Criterio | `npm run db:migrate` sobre base vacía deja el esquema completo; `npm run db:check` valida invariantes |

Incluye trigger de inmutabilidad de `prompt_versions` y verificación de `resumen.total`.

### T1B-02 — Escaneo e imports

| Campo | Detalle |
| --- | --- |
| Entregable | `file-scanner.ts`, `import-parser.ts`, `graph.ts` |
| Criterio | Escanea 1 000 archivos en < 1 s; resuelve imports relativos y bare specifiers; respeta exclusiones |

Casos: rutas con espacios, mayúsculas en Windows, archivos sin extensión, imports multilínea, `require`,
`import()` dinámico.

### T1B-03 — Reglas `FR` y `CT`

| Campo | Detalle |
| --- | --- |
| Entregable | `rules/fr-rules.ts`, `rules/ct-rules.ts` |
| Criterio | Cada regla tiene ≥ 2 fixtures (violación y no violación); sin falsos positivos en el proyecto limpio |

Implementar primero `FR-02`, `FR-01`, `FR-05`, luego `CT-02`, `CT-04`.

### T1B-04 — Reglas `NUM` y `GEO`

| Campo | Detalle |
| --- | --- |
| Entregable | `rules/num-rules.ts`, `rules/geo-rules.ts` |
| Criterio | `NUM-01` detecta dinero flotante sin falsos positivos en `totalElementos`; `GEO-01` detecta entidad sin CRS |

### T1B-05 — Reporte determinista

| Campo | Detalle |
| --- | --- |
| Entregable | `report.ts` con normalización, orden, deduplicación y `reportHash` |
| Criterio | Dos ejecuciones sobre el mismo fixture producen el mismo `reportHash`; test de idempotencia en CI |

### T1B-06 — API de proyectos y prompt

| Campo | Detalle |
| --- | --- |
| Entregable | Endpoints de `docs/10-api-rest.md` §3.2–3.5 |
| Criterio | Validación Zod en el borde; `409` en versión desactualizada; pruebas HTTP verdes |

### T1B-07 — API de auditorías

| Campo | Detalle |
| --- | --- |
| Entregable | `POST/GET /projects/:id/audits`, `GET /audits/:id` |
| Criterio | Persiste auditoría y hallazgos en una transacción; `reportHash` coincide con el del motor |

### T1B-08 — GitHub read-only

| Campo | Detalle |
| --- | --- |
| Entregable | `github-service/` con `getTree`, `getBranch`, `getFile`, `verifySha` |
| Criterio | Token sin permisos de escritura; `409 SHA_MISMATCH` probado; timeout y reintento acotado |

Reglas: `User-Agent: proyecto-orquestador`, máximo 3 reintentos con backoff exponencial (250 ms, 500 ms,
1 s), timeout 10 s.

### T1B-09 — MCP completo

| Campo | Detalle |
| --- | --- |
| Entregable | `run_audit` y `get_rules` además de `get_contracts` |
| Criterio | Toolset `minimal` con exactamente 3 herramientas; respuesta ≤ 32 KB; confinamiento de rutas probado |

### T1B-10 — Consola web

| Campo | Detalle |
| --- | --- |
| Entregable | 7 rutas de `docs/11-consola-web.md` |
| Criterio | Criterios de aceptación de la consola completos; auditoría `FR-02` limpia sobre el propio frontend |

### T1B-11 — Transición de etapa

| Campo | Detalle |
| --- | --- |
| Entregable | `POST /projects/:id/transitions` + pantalla de transición |
| Criterio | Bloquea con blockers abiertos o SHA no verificado; registra actor y auditoría |

### T1B-12 — Retroalimentación, radar y adaptación

| Campo | Detalle |
| --- | --- |
| Entregable | Tablas y endpoints de `docs/20` §14; reglas `DEP-01`, `DEP-02`, `SYS-04`, `SYS-05`; `tech-radar.json` |
| Criterio | Una señal se registra, se tria y produce una decisión con plan y rollback; `DEP-01` detecta una dependencia en `RETIRAR`; el radar se lee sin red |

Incluye:

1. Migraciones `0008`–`0011` (`feedback_signals`, `tech_radar_entries`, `adaptation_decisions`,
   `adaptation_decision_signals`).
2. API `/feedback`, `/radar`, `/adaptations` (`docs/10` §3.11–3.13).
3. Pantallas `/senales`, `/radar`, `/adaptaciones` (`docs/11` §4.8–4.10).
4. Reglas `DEP-01`, `DEP-02`, `SYS-04`, `SYS-05` con fixtures de violación y no violación.
5. `tech-radar.json` inicial derivado del stack del MVP.

**Fuera de esta tarea:** ingesta automática de CVE, generación automática de PR de adaptación, *rule packs*
por lenguaje y regeneración de skills. Eso es V2 (`docs/20` §13).

### T1B-13 — QA de cierre

| Campo | Detalle |
| --- | --- |
| Entregable | Informe de QA + acta de cierre de MVP |
| Criterio | Matriz de `docs/14-dod-qa.md` completa; sin hallazgos `BLOCKER` en el propio repositorio |

## 4. Checklist de cierre de Etapa 1B

- [ ] Las 11 migraciones aplican y revierten en entorno limpio.
- [ ] El motor detecta las violaciones de la matriz de pruebas, incluidas `DEP-01` y `DEP-02`.
- [ ] `reportHash` es estable entre ejecuciones.
- [ ] API responde según contrato en todos los casos de `docs/10-api-rest.md` §9.
- [ ] GitHub read-only funciona con token sin escritura y rechaza SHA distinto.
- [ ] MCP expone 3 herramientas y respeta el límite de 32 KB.
- [ ] Consola cubre las 10 rutas con estados `loading`/`empty`/`error`.
- [ ] Transición de etapa bloquea correctamente.
- [ ] Una señal recorre captura → triaje → decisión → verificación con evidencia.
- [ ] El radar se lee sin red y `edadRadar` se calcula correctamente.
- [ ] El propio repositorio pasa su auditoría sin `BLOCKER`.
- [ ] `CHANGELOG.md` registra `0.2.0 — MVP`.
- [ ] Acta de cierre firmada por ambos roles.

## 5. Secuencia de PRs recomendada

| PR | Contenido | Revisor |
| --- | --- | --- |
| #1 | Migraciones + `db/` | Rol A |
| #2 | Escáner + parser + grafo | Rol A |
| #3 | Reglas `FR`/`CT` + fixtures | Rol A |
| #4 | Reglas `NUM`/`GEO` + fixtures | Rol A |
| #5 | Reporte + hash + determinismo | Rol A |
| #6 | API proyectos/prompt | Rol A |
| #7 | API auditorías | Rol A |
| #8 | GitHub read-only | Rol A |
| #9 | MCP completo | Rol A |
| #10 | Consola web | Rol A |
| #11 | Transición de etapa | Rol A |
| #12 | Retroalimentación, radar y reglas `DEP` | Rol A |
| #13 | QA + docs + release | Ambos |

Cada PR ≤ 400 líneas netas de código productivo (`GIT-04`).

## 6. Riesgos de la etapa

| Riesgo | Impacto | Mitigación |
| --- | --- | --- |
| Falsos positivos del auditor | Alto (pierde confianza) | Fixtures de no-violación obligatorios |
| Parser de imports frágil | Alto | Casos de Windows, multilínea y `require` |
| Acoplamiento frontend/backend por prisa | Alto | Auditoría `FR-02` en CI del propio repo |
| API de GitHub con rate limit | Medio | Cache de árbol por SHA, backoff, token read-only |
| Consola que bloquea la UI | Medio | Auditoría asíncrona con estado `PENDING` |
| Radar desactualizado (> 31 días) | Medio | Aviso en consola + señal automática de `OBSOLESCENCIA` |
| Fatiga de señales | Medio | SLA por urgencia + deduplicación en triaje |
| Crecimiento del alcance | Alto | Regla de Icebox; cualquier extra se documenta y se difiere |

## 7. Fuera de alcance de 1B

- Generación de `SKILL.md`.
- Descubrimiento de repositorios.
- Contabilidad, costos y hitos.
- Geometría, mapas, 3D.
- Multiusuario y autenticación.
- Escritura en GitHub.
- Automatización del bucle de retroalimentación (ingesta de CVE, PR automático, *rule packs*).

## 8. Enlaces

- Motor: [`07-motor-auditoria.md`](07-motor-auditoria.md)
- API: [`10-api-rest.md`](10-api-rest.md)
- Consola: [`11-consola-web.md`](11-consola-web.md)
- Retroalimentación: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- DoD: [`14-dod-qa.md`](14-dod-qa.md)
