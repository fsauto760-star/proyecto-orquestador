# 02 — Gobernanza y Proceso Operativo

| Campo | Valor |
| --- | --- |
| Documento | `docs/02-gobernanza-proceso.md` |
| Deriva de | Blueprint §2, §8 |
| Estado | Aprobado |
| Audiencia | Dupla de ingeniería |

---

## 1. Principio de gobierno

La dupla no se reparte tareas por volumen, sino por **tipo de riesgo**. Rol A controla el riesgo de
alcance y de calidad; Rol B controla el riesgo de ejecución e infraestructura. Ninguno puede cerrar un
hito sin el otro.

```mermaid
flowchart LR
    A["Rol A<br/>Alcance · Contratos · QA"] -->|Issue + criterios| B["Rol B<br/>Implementación"]
    B -->|PR| A
    A -->|Hallazgos| B
    A -->|Aprobación| M["Merge a develop"]
    M --> H["Cierre de hito<br/>develop → main"]
```

## 2. Matriz RACI

`R` = responsable de hacer · `A` = aprueba · `C` = consultado · `I` = informado

| Actividad | Rol A (Felipe) | Rol B (Dev/Infra) |
| --- | --- | --- |
| Definir alcance de etapa | **A/R** | C |
| Redactar contrato en `contracts/` | **A/R** | C |
| Redactar `agents.md` | **A/R** | C |
| Configurar `opencode.json` y MCP | C | **A/R** |
| Gestionar `.env` y secretos locales | I | **A/R** |
| Implementar módulo en `src/` | C | **A/R** |
| Escribir pruebas unitarias | C | **A/R** |
| Ejecutar QA funcional y de contratos | **A/R** | I |
| Aprobar merge a `develop` | **A** | R (corrige) |
| Merge `develop` → `main` y tag | **A/R** | C |
| Actualizar `docs/` y `CHANGELOG.md` | **A/R** | C |
| Registrar ADR | **A/R** | C |

**Regla dura:** nadie puede ser `A` y `R` a la vez en la aprobación de su propio PR.

## 3. Flujo de ramas (Git Flow simplificado)

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "1A: contratos"
    branch feat-auditor
    commit id: "reglas FR"
    commit id: "tests"
    checkout develop
    merge feat-auditor tag: "PR #12"
    branch docs-adr
    commit id: "ADR-0002"
    checkout develop
    merge docs-adr
    checkout main
    merge develop tag: "v0.1.0-mvp"
```

| Rama | Nace de | Merge hacia | Protección |
| --- | --- | --- | --- |
| `main` | — | — | Sin push directo; solo PR desde `develop` |
| `develop` | `main` | `main` (cierre de hito) | Sin push directo; PR revisado |
| `feat/<modulo>` | `develop` | `develop` | PR + revisión del par |
| `fix/<error>` | `develop` | `develop` | PR + revisión del par |
| `docs/<seccion>` | `develop` | `develop` | PR; puede auto-aprobarse solo si no toca código |
| `refactor/<mejora>` | `develop` | `develop` | PR + pruebas verdes |
| `chore/<tarea>` | `develop` | `develop` | PR |

**Nomenclatura:** minúsculas, `kebab-case`, sin acentos ni espacios. Ejemplo: `feat/auditor-fronteras`.

## 4. Commits

Formato:

```
<tipo>(<alcance>): <descripción en imperativo, ≤ 72 caracteres>

[cuerpo opcional: qué y por qué, no cómo]

[footer: Closes #12 / BREAKING CHANGE: ...]
```

| Tipo | Uso |
| --- | --- |
| `feat` | Nueva capacidad del producto |
| `fix` | Corrección de defecto |
| `docs` | Solo documentación |
| `refactor` | Cambio interno sin cambio de comportamiento |
| `test` | Pruebas |
| `chore` | Configuración, dependencias, tooling |
| `perf` | Mejora de rendimiento medida |

Ejemplos válidos:

```
feat(auditor): detectar imports de frontend a backend
fix(github): rechazar sha distinto al registrado
docs(contratos): documentar extensiones V2
test(contracts): cubrir proyecto sin prompt padre
```

## 5. Ciclo de un Issue

### 5.1 Definition of Ready (DoR)

Un Issue no entra a desarrollo hasta cumplir:

- [ ] Tiene un objetivo en una frase.
- [ ] Tiene criterios de aceptación verificables (no "funciona bien").
- [ ] Identifica el contrato afectado y su versión.
- [ ] Indica la capa y las rutas que tocará.
- [ ] Declara explícitamente si algo es V2 (y entonces no se implementa).
- [ ] Tiene estimación gruesa (S/M/L) y responsable.

### 5.2 Flujo

1. Rol A crea el Issue con la plantilla `feature-contrato.md`.
2. Si hay duda técnica: mini-sync de 15 min. Si la duda es de alcance, el extra va al Icebox.
3. Rol B crea rama desde `develop`.
4. Rol B implementa y escribe pruebas.
5. Rol B abre PR con `Closes #ID` y checklist completo.
6. Rol A descarga la rama, ejecuta QA y auditoría.
7. Si hay hallazgos: comentarios puntuales en el PR; Rol B corrige en la misma rama.
8. Si aprueba: Rol A actualiza docs/CHANGELOG y hace merge (squash) a `develop`.

### 5.3 Regla anti-bloqueo (30 minutos)

Si alguien lleva **30 minutos** sin avanzar en un error de entorno, contrato o MCP:

1. Detiene la búsqueda individual.
2. Escribe en el canal: qué intentó, qué error exacto ve, qué hipótesis tiene.
3. Solicita llamada de 10–15 minutos.
4. La llamada termina con una acción concreta asignada y un plazo.

No se considera "trabajo" seguir probando solo después de ese umbral: se considera desperdicio.

## 6. Daily check-in asíncrono

Formato fijo, tres líneas, en el canal del equipo antes de empezar:

```text
Ayer:    cerré <artefacto> (#Issue)
Hoy:     trabajo <contrato/rama> (#Issue)
Bloqueo: <ninguno | descripción + qué necesito>
```

Sin narrativa. Si hay bloqueo, se etiqueta a la otra persona.

## 7. Protocolo de QA (Rol A)

### 7.1 Checklist de revisión

| # | Verificación | Evidencia exigida |
| --- | --- | --- |
| 1 | Fronteras de capa respetadas | Salida del auditor sin hallazgos `FR-*` |
| 2 | Contratos consumidos, no redefinidos | Búsqueda de `interface`/`type` en `src/` |
| 3 | Criterios de aceptación cumplidos | Uno por uno, marcados en el PR |
| 4 | Casos borde probados | Tests de nulo, error de red, permiso denegado |
| 5 | Sin credenciales ni artefactos | `git diff` + `.gitignore` |
| 6 | Documentación actualizada | Diff en `docs/` y `CHANGELOG.md` |
| 7 | Pruebas verdes | Salida de `npm test` adjunta |
| 8 | Sin `@ts-ignore`, `any`, `eslint-disable` injustificados | Búsqueda en el diff |

### 7.2 Severidad de hallazgos

| Severidad | Significado | Efecto |
| --- | --- | --- |
| `BLOCKER` | Viola una regla constitucional (`FR`, `SEC`) | Impide merge |
| `MAJOR` | Incumple criterio de aceptación o contrato | Impide merge |
| `MINOR` | Mejora necesaria pero no funcional | Merge condicionado a Issue de seguimiento |
| `INFO` | Observación | No bloquea |

### 7.3 Plantilla de comentario de QA

```text
[HALLAZGO][MAJOR][FR-02] src/frontend/services/project.ts:14
El cliente importa `src/backend/db`. Debe usar el endpoint `/api/projects`
definido en `contracts/project.contract.ts`.
Acción: eliminar el import y tipar la respuesta con `ProyectoOrquestador`.
```

## 8. Cierre de hito

Un hito se cierra cuando:

1. Todos los Issues del hito están en `Done` con DoD completo.
2. `develop` pasa la suite completa y el auditor sin `BLOCKER`.
3. `docs/` y `CHANGELOG.md` reflejan el estado real.
4. Se crea PR `develop` → `main`, revisado por ambos.
5. Se etiqueta `vX.Y.Z` y se publica la release con notas.
6. Se archiva el acta de cierre (`docs/plantillas/acta-cierre-hito.md`).

## 9. Cadencia de comunicación

| Evento | Frecuencia | Duración | Salida |
| --- | --- | --- | --- |
| Daily asíncrono | Diario | 2 min | Tres líneas en el canal |
| Mini-sync técnico | A demanda | 15 min | Decisión o acción asignada |
| Revisión de PR | Por PR | ≤ 24 h | Aprobación o hallazgos |
| Revisión del radar tecnológico | Mensual (primer lunes hábil) | 45 min | `tech-radar.json` + decisiones |
| Cierre de etapa | Por hito | 45 min | Acta + tag + release |

## 10. Escalamiento

| Situación | Quién decide | Plazo |
| --- | --- | --- |
| Duda de alcance | Rol A | Inmediato |
| Duda de viabilidad técnica | Rol B propone, Rol A aprueba | 24 h |
| Conflicto de contrato | Rol A (última palabra) | 24 h |
| Bloqueo > 30 min | Llamada conjunta | Inmediato |
| Riesgo que afecta el hito | Ambos | Se registra en `16-riesgos-decisiones.md` |
| Tecnología nueva, CVE u obsolescencia | Rol A (triaje), ambos (adopción/retiro) | Según SLA de `20-sistema-retroalimentacion.md` |

## 11. Enlaces

- DoD y matriz de pruebas: [`14-dod-qa.md`](14-dod-qa.md)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Plantillas: [`plantillas/`](plantillas/)
- Constitución técnica: [`../agents.md`](../agents.md)
