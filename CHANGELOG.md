# Changelog

Todos los cambios relevantes de este proyecto se documentan aquí.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el versionado se adhiere a
[Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

### Añadido

- Nada todavía. La implementación arranca en la Etapa 1A.

## [0.2.0] — 2026-12-03

### Añadido

- **Sistema de retroalimentación y adaptación tecnológica** (`docs/20-sistema-retroalimentacion.md`):
  bucle de siete pasos, señales con SLA, ficha tecnológica, score en puntos base, radar versionado,
  decisiones con plan y rollback, matriz de propagación y métricas.
- **Reglas nuevas** en `agents.md` v1.1.0: `FB-01`–`FB-06` y `DEP-01`–`DEP-02`.
- **Contrato** `feedback.contract.ts` documentado en `docs/06-contratos.md` §6.
- **Reglas de auditoría** `DEP-01`, `DEP-02`, `SYS-04`, `SYS-05` en `docs/07-motor-auditoria.md` §6.8.
- **Datos**: `feedback_signals`, `tech_radar_entries`, `adaptation_decisions`,
  `adaptation_decision_signals` (`docs/09` §3.8–3.11), con migraciones `0008`–`0011`.
- **API**: `/feedback`, `/radar`, `/adaptations` (`docs/10` §3.11–3.13).
- **Consola**: bandeja de señales, radar y decisiones (`docs/11` §4.8–4.10).
- **Etapa 1B**: tarea T1B-12 y reenumeración de QA a T1B-13.
- **ADR-0007** y plantilla `ficha-tecnologia.md`.
- **Plantilla de Issue** `senal-tecnologica.md`.

### Cambiado

- `docs/00-master-blueprint.md` incorpora §10 y el registro de cambios pasa a §11.
- `docs/15-hoja-ruta-v2-icebox.md` separa explícitamente el MVP del bucle frente a su automatización V2.
- `docs/14-dod-qa.md` amplía la matriz de QA y los criterios de rechazo automático.

## [0.1.0] — 2026-12-03

### Añadido

- **Paquete documental completo** (`DOC-ARCH-ORQUESTADOR-V1`):
  - `docs/00-master-blueprint.md` — blueprint maestro normalizado con diagramas Mermaid.
  - `docs/01-vision-alcance.md` — problema, propuesta, alcance MVP vs. V2, métricas.
  - `docs/02-gobernanza-proceso.md` — roles, RACI, Git Flow, commits, anti-bloqueo, QA.
  - `docs/03-arquitectura.md` — capas, grafo de dependencias, flujos, puntos de extensión.
  - `docs/04-stack-tecnologico.md` — stack MVP, stack reservado V2, alternativas descartadas.
  - `docs/05-estructura-monorepo.md` — árbol oficial, propiedad y convenciones de nombres.
  - `docs/06-contratos.md` — especificación formal de contratos, invariantes y versionado.
  - `docs/07-motor-auditoria.md` — catálogo de reglas, algoritmos y determinismo.
  - `docs/08-mcp-interoperabilidad.md` — `opencode.json`, `audit-server`, seguridad MCP.
  - `docs/09-modelo-datos.md` — esquema PostgreSQL, invariantes y reservas V2.
  - `docs/10-api-rest.md` — endpoints, estados, errores y paginación.
  - `docs/11-consola-web.md` — pantallas, estados y criterios de aceptación de UI.
  - `docs/12-etapa-1a-cimientos.md` — plan de ejecución de la Etapa 1A.
  - `docs/13-etapa-1b-nucleo.md` — plan de ejecución de la Etapa 1B.
  - `docs/14-dod-qa.md` — Definition of Done y matriz de QA.
  - `docs/15-hoja-ruta-v2-icebox.md` — Horizonte 2 priorizado.
  - `docs/16-riesgos-decisiones.md` — registro de riesgos y decisiones abiertas.
  - `docs/17-glosario.md` — vocabulario común.
  - `docs/18-manual-operativo.md` — instalación, operación y resolución de problemas.
  - `docs/19-gobernanza-documental.md` — ciclo de vida de la documentación.
- **Constitución del repositorio** `agents.md` v1.0.0 con reglas identificadas (`FR`, `CT`, `NUM`, `GEO`,
  `MCP`, `SEC`, `GIT`, `DOC`).
- **Seis ADR**: contratos primero, TypeScript + Zod, MCP stdio read-only, PostgreSQL/PostGIS, decimal
  exacto y monorepo simple.
- **Plantillas**: Issue de feature con contrato, Issue de bug de QA, Pull Request, daily check-in y acta de
  cierre de hito.
- **Ejemplos no ejecutables**: `opencode.json`, `.env.example`, `project.contract.ts`,
  `audit.contract.ts`.
- `README.md` con índice navegable y reglas de oro.

### Notas

- No se incluye código productivo: esta versión es exclusivamente documental.
- La Etapa 1A comienza tras la aprobación de este paquete por ambos roles.
