# 01 — Visión, Problema y Alcance

| Campo | Valor |
| --- | --- |
| Documento | `docs/01-vision-alcance.md` |
| Deriva de | Blueprint §1, §6, §7 |
| Estado | Aprobado |
| Audiencia | Dupla, stakeholders, agentes de IA |

---

## 1. El problema

Los equipos que construyen software con agentes de IA enfrentan un patrón de fallo predecible:

| Síntoma | Causa raíz | Consecuencia |
| --- | --- | --- |
| El frontend "sabe" cómo está hecha la base de datos | No hay frontera de capas verificable | Acoplamiento y refactors destructivos |
| Dos módulos usan formas distintas del mismo dato | No hay fuente única de verdad | Bugs de integración silenciosos |
| El agente "mejora" el diseño sin pedirlo | Prompt sin restricciones ni alcance | Deuda técnica y sobre-ingeniería |
| Los costos de tokens y horas se descubren al final | No hay medición por hito | Decisiones a ciegas |
| Nadie sabe qué versión del código se validó | Sin control de SHA | Auditorías irreproducibles |

El problema central no es "escribir código más rápido". Es **gobernar** el código que un agente produce
para que siga siendo auditable, modular y barato de mantener.

## 2. La propuesta

Un ciclo determinista con cuatro artefactos de control:

```mermaid
flowchart LR
    A["Prompt Padre<br/>(qué y por qué)"] --> B["Contratos<br/>(qué forma tiene)"]
    B --> C["agents.md<br/>(quién puede tocar qué)"]
    C --> D["Auditoría<br/>(¿se cumplió?)"]
    D -->|hallazgos| A
    D -->|aprobado| E["Merge + SHA validado"]
```

La diferencia con un flujo "prompt → código" es que aquí **el agente no decide la arquitectura**: la
recibe como restricción verificable y la auditoría demuestra si la respetó.

## 3. Usuarios y roles

| Usuario | Necesidad | Cómo lo resuelve el sistema |
| --- | --- | --- |
| **Rol A — Arquitecto / QA / Negocio** | Definir alcance, escribir contratos, aprobar calidad | Consola web para Prompt Padre, contratos y reportes de auditoría |
| **Rol B — Desarrollador / Infra** | Implementar sin ambigüedad y sin retrabajo | `agents.md` + contratos + auditor local en OpenCode |
| **Agente de IA (OpenCode)** | Saber exactamente qué puede hacer y con qué tipos | Contexto acotado: contratos, reglas y toolset MCP mínimo |
| **Stakeholder / docente / cliente** | Ver progreso y costo | Reporte de etapa, CHANGELOG y (V2) balance por hito |

## 4. Alcance — Horizonte 1 (MVP)

### 4.1 Etapa 1A — Cimientos

| Incluye | No incluye |
| --- | --- |
| Repositorio con `main` y `develop` protegidas | CI/CD completo en la nube |
| Plantillas de Issue y PR | GitHub Projects automatizado |
| `agents.md` v1.0 con reglas identificadas | Validador de `agents.md` en producción |
| `contracts/` con `project`, `audit`, `extensions`, `feedback` | Contratos de dominio científico o contable funcionales |
| `opencode.json` con MCP local | MCP remotos o especializados |
| `.env.example` documentado | Gestión de secretos en vault |

### 4.2 Etapa 1B — Núcleo funcional

| Incluye | No incluye |
| --- | --- |
| Motor de auditoría de fronteras (estático) | Análisis semántico profundo o type-checking completo |
| Catálogo de reglas `FR`, `CT`, `NUM`, `GEO` | Reglas de física o geomática avanzada |
| Servicio GitHub **solo lectura** con verificación de SHA | Escritura, PRs automáticos, merges |
| Servidor MCP local `audit-server` (stdio) | Servidores MCP de CAD/EDA/geometría |
| Consola web: Prompt Padre, contratos, auditorías, etapas | Multiusuario, SSO, roles granulares |
| Señales, radar tecnológico y decisiones de adaptación (bucle manual) | Ingesta automática de CVE y PR de adaptación |
| PostgreSQL 16 con proyectos, contratos, auditorías y SHAs | PostGIS, libro contable, analítica |

### 4.3 Criterio de "MVP terminado"

El MVP se considera cerrado cuando un usuario puede, en una máquina local:

1. Registrar un proyecto y versionar su Prompt Padre.
2. Ver los contratos activos y su versión.
3. Ejecutar una auditoría sobre un repositorio local o remoto (lectura) y obtener hallazgos con regla,
   archivo, línea y severidad.
4. Verificar que el SHA auditado coincide con el SHA registrado.
5. Avanzar el proyecto de `ETAPA_1A` a `ETAPA_1B` solo si no hay hallazgos bloqueantes.
6. Repetir el ciclo de forma determinista (misma entrada ⇒ mismo reporte).
7. Registrar una señal tecnológica, triarla y convertirla en una decisión con plan y rollback.

## 5. Fuera de alcance — Horizonte 2 (Icebox)

Se documenta para preservar la visión, **no se implementa**:

- Rastreador de soluciones en GitHub y generador automático de `SKILL.md`.
- Skills científicas activas (matemática, física, geomática, teórica, hardware).
- Motor espacial (PostGIS, PyProj, Shapely, PDAL, Open3D).
- Módulo contable/logístico con doble partida y `NUMERIC(18,4)`.
- Visores 3D y mapas (Three.js, MapLibre).
- Servidores MCP especializados y puentes CAD/EDA.

**Regla de higiene:** toda idea nueva que no esté en el MVP se escribe en
`docs/15-hoja-ruta-v2-icebox.md` con una etiqueta de prioridad. No se codea "un poquito" en el MVP.

## 6. Métricas de éxito

| Métrica | Objetivo MVP | Cómo se mide |
| --- | --- | --- |
| Violaciones de frontera detectadas antes del merge | ≥ 95 % de las introducidas en pruebas | Suite de casos del auditor |
| Determinismo del reporte | 100 % (mismo input ⇒ mismo hash de salida) | Test de idempotencia |
| Tiempo de auditoría | < 5 s para 1 000 archivos | Benchmark local |
| Cobertura de contratos | 100 % de esquemas con test de válido/inválido | `tests/contracts/` |
| PRs mergeados sin revisión del par | 0 | Historial de GitHub |
| Retrabajo por contrato mal definido | ≤ 1 ciclo por módulo | Conteo de observaciones de QA |
| Señales triadas dentro del SLA | ≥ 90 % | `feedback_signals` vs. urgencia |
| Edad del radar tecnológico | ≤ 31 días | `tech-radar.json` |
| Adaptaciones revertidas | ≤ 20 % | `adaptation_decisions` |

## 7. Supuestos

1. La dupla trabaja en local (Windows/macOS/Linux) con Node.js 20+ y Python 3.11+.
2. Existe acceso a la API de GitHub con un token **de solo lectura**.
3. PostgreSQL 16 corre localmente o en un contenedor.
4. El repositorio auditado es accesible en disco o vía API de GitHub.
5. No hay requisitos regulatorios en el MVP que exijan auditoría externa.

Si un supuesto deja de cumplirse, se registra en `docs/16-riesgos-decisiones.md` y se evalúa su impacto en
el alcance antes de continuar.

## 8. No-objetivos explícitos

- No es un IDE ni un reemplazo de OpenCode.
- No es un linter genérico de estilo.
- No es una plataforma de despliegue.
- No es un sistema de gestión de proyectos (no compite con Jira/Linear).
- No ejecuta el código que audita.

## 9. Enlaces

- Reglas de ejecución: [`agents.md`](../agents.md)
- Contratos: [`06-contratos.md`](06-contratos.md)
- Retroalimentación: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Plan de etapas: [`12-etapa-1a-cimientos.md`](12-etapa-1a-cimientos.md) ·
  [`13-etapa-1b-nucleo.md`](13-etapa-1b-nucleo.md)
- Icebox: [`15-hoja-ruta-v2-icebox.md`](15-hoja-ruta-v2-icebox.md)
