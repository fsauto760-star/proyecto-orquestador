# 16 — Riesgos, Supuestos y Decisiones Abiertas

| Campo | Valor |
| --- | --- |
| Documento | `docs/16-riesgos-decisiones.md` |
| Estado | Vivo — se actualiza en cada cierre de etapa |
| Audiencia | Dupla |

---

## 1. Registro de riesgos

Escala: probabilidad e impacto `Baja` / `Media` / `Alta`.

| ID | Riesgo | Prob. | Impacto | Mitigación | Dueño |
| --- | --- | --- | --- | --- | --- |
| R-01 | Sobre-ingeniería en el MVP | Alta | Alto | Regla del Icebox + revisión de alcance en cada PR | Rol A |
| R-02 | Falsos positivos del auditor | Media | Alto | Fixtures de no-violación obligatorios | Rol B |
| R-03 | Deriva entre `agents.md` y código real | Media | Alto | Auditoría del propio repo en CI | Rol A |
| R-04 | Parser de imports frágil en Windows | Media | Medio | Casos de ruta y mayúsculas en tests | Rol B |
| R-05 | Rate limit de GitHub | Media | Medio | Cache por SHA + backoff | Rol B |
| R-06 | Contratos que cambian a mitad de etapa | Media | Alto | Versionado semver + `expectedVersion` | Rol A |
| R-07 | Pérdida de contexto entre sesiones de IA | Alta | Medio | Documentación como fuente de verdad + `docs/19` | Rol A |
| R-08 | Credenciales filtradas | Baja | Alto | `.env` ignorado + `SEC-01` + revisión de PR | Rol B |
| R-09 | Complejidad oculta en auditoría de repos grandes | Media | Medio | Límites duros + `SYS-01` | Rol B |
| R-10 | Dependencia de una sola persona en un rol | Media | Alto | Documentación + revisión cruzada + ADRs | Ambos |
| R-11 | Consola que se convierte en IDE | Baja | Medio | No-objetivos explícitos en `docs/11` | Rol A |
| R-12 | Migración futura a PostGIS costosa | Baja | Alto | `srid`/`epsg` obligatorios desde el MVP | Rol A |
| R-13 | Uso de `float` para dinero por comodidad | Media | Alto | `NUM-01` + revisión de contrato | Rol A |
| R-14 | Servidor MCP local con permisos excesivos | Baja | Alto | Solo binarios del repo + readonly + auditoría | Rol B |
| R-15 | Alcance del MVP crece por pedidos externos | Alta | Alto | Acta de alcance + Icebox + aprobación conjunta | Rol A |
| R-16 | Radar tecnológico desactualizado | Media | Alto | Revisión mensual + aviso a los 31 días + señal `OBSOLESCENCIA` | Rol A |
| R-17 | Fatiga de señales y triaje ignorado | Media | Medio | SLA por urgencia + deduplicación + bandeja ordenada | Rol A |
| R-18 | Adaptación sin rollback viable | Baja | Alto | `FB-03`: plan y rollback obligatorios antes de aprobar | Rol B |
| R-19 | Score tecnológico tomado como decisión automática | Media | Medio | El score propone; la dupla decide y firma | Rol A |

## 2. Supuestos

| ID | Supuesto | Si falla |
| --- | --- | --- |
| S-01 | Node.js 20+ disponible en ambas máquinas | Se fija versión y se documenta instalación |
| S-02 | PostgreSQL 16 local o en contenedor | Se evalúa contenedor obligatorio |
| S-03 | Token de GitHub de solo lectura | Se solicita token con scope mínimo |
| S-04 | El repositorio auditado es accesible en disco o API | Se limita el MVP a fuentes soportadas |
| S-05 | La dupla puede sincronizar 15 min al día | Se sustituye por asíncrono con registro escrito |
| S-06 | No hay requisitos regulatorios en el MVP | Se reevalúa alcance antes de continuar |
| S-07 | Un solo usuario local en el MVP | Se difiere autenticación a V2 |

## 3. Decisiones abiertas

| ID | Decisión | Opciones | Plazo | Responsable |
| --- | --- | --- | --- | --- |
| D-01 | Framework HTTP del backend | Fastify vs. Express | Antes de T1B-06 | Rol B propone, Rol A aprueba |
| D-02 | Alias de imports (`@contracts`) | Sí vs. rutas relativas | Antes de T1A-06 | Rol B |
| D-03 | Estrategia de migraciones | SQL puro vs. herramienta | Antes de T1B-01 | Rol B |
| D-04 | Formato de `reportHash` | JSON canónico vs. hash por hallazgo | Antes de T1B-05 | Rol A |
| D-05 | Docker para PostgreSQL | Obligatorio vs. opcional | Antes de T1B-01 | Rol B |
| D-06 | Nivel de análisis del parser | Regex vs. AST ligero | Antes de T1B-02 | Rol B |
| D-07 | Fuente del radar en el MVP | `tech-radar.json` vs. tabla + exportación | Antes de T1B-12 | Rol A |
| D-08 | Automatización de ingesta de CVE | Manual vs. script programado | Después del MVP | Rol B |

Cada decisión se cierra con un ADR y se elimina de esta tabla.

## 4. Registro de decisiones cerradas

| ID | Decisión | ADR | Fecha |
| --- | --- | --- | --- |
| ADR-0001 | Contratos primero como fuente única | [ADR-0001](adr/ADR-0001-contratos-primero.md) | 2026-12-03 |
| ADR-0002 | TypeScript + Zod | [ADR-0002](adr/ADR-0002-typescript-zod.md) | 2026-12-03 |
| ADR-0003 | MCP stdio solo lectura | [ADR-0003](adr/ADR-0003-mcp-stdio-readonly.md) | 2026-12-03 |
| ADR-0004 | PostgreSQL MVP, PostGIS V2 | [ADR-0004](adr/ADR-0004-postgres-mvp-postgis-v2.md) | 2026-12-03 |
| ADR-0005 | Decimal exacto para dinero | [ADR-0005](adr/ADR-0005-decimal-exacto.md) | 2026-12-03 |
| ADR-0006 | Monorepo simple sin build orchestration | [ADR-0006](adr/ADR-0006-monorepo-simple.md) | 2026-12-03 |
| ADR-0007 | Retroalimentación por bucle controlado y radar versionado | [ADR-0007](adr/ADR-0007-retroalimentacion-radar.md) | 2026-12-03 |

## 5. Señales de alerta temprana

| Señal | Riesgo asociado | Acción |
| --- | --- | --- |
| Un PR supera 400 líneas | R-01 | Dividir |
| Aparece un `interface` en `src/` | R-03 | Detener y mover a `contracts/` |
| Un test se marca `.skip` | R-02 | Bloquear merge |
| Se propone "provisionalmente" V2 | R-15 | Registrar en Icebox |
| La auditoría tarda > 10 s | R-09 | Revisar límites y perfilado |
| Alguien lleva 30 min bloqueado | R-10 | Llamada de 10–15 min |
| El radar supera 31 días sin revisión | R-16 | Revisión extraordinaria en la mini-sync |
| Una señal lleva más de su SLA sin triaje | R-17 | Reasignar o descartar con motivo |

## 6. Revisión

Este documento se revisa:

- Al cierre de cada etapa.
- Cuando se materializa un riesgo.
- Cuando cambia un supuesto.
- Antes de aprobar cualquier elemento del Icebox.

## 7. Enlaces

- Proceso: [`02-gobernanza-proceso.md`](02-gobernanza-proceso.md)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Icebox: [`15-hoja-ruta-v2-icebox.md`](15-hoja-ruta-v2-icebox.md)
- ADRs: [`adr/README.md`](adr/README.md)
