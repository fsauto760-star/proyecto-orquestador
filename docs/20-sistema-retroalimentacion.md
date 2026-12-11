# 20 — Sistema de Retroalimentación y Adaptación Tecnológica

| Campo | Valor |
| --- | --- |
| Documento | `docs/20-sistema-retroalimentacion.md` |
| Deriva de | Blueprint §10 |
| Estado | Aprobado — módulo del MVP |
| Audiencia | Dupla, agentes de IA |

---

## 1. El problema que resuelve

El stack cambia: una librería publica una versión mayor, un runtime entra en fin de soporte, aparece una CVE,
un CRS se actualiza, un proyecto auditado usa un framework que el motor no conoce. Una herramienta de
gobernanza que **hardcodea** su conocimiento tecnológico se vuelve obsoleta y, peor, audita con reglas
equivocadas.

La respuesta no es "actualizar automáticamente" —eso rompe reproducibilidad y confianza— sino un **bucle
controlado**: detectar, evaluar, decidir, propagar, verificar y aprender.

## 2. Principio arquitectónico

> **El motor es estable; el conocimiento es dato versionado.**

| Elemento | Naturaleza | Cambia con |
| --- | --- | --- |
| Motor de auditoría | Código estable | Rara vez (nuevas capacidades de análisis) |
| Reglas | Código + catálogo | Adaptación aprobada |
| Radar tecnológico | **Dato versionado** (`tech-radar.json`) | PR revisado |
| Contratos | Código versionado | Semver |
| Stack | Documento + ADR | Decisión registrada |

Consecuencia: adoptar una tecnología nueva **no exige recompilar el motor**. Exige actualizar el radar, la
regla o el contrato, con revisión humana.

## 3. El bucle

```mermaid
flowchart LR
    S["1. Señal"] --> T["2. Triaje"]
    T --> E["3. Evaluación<br/>(ficha + score)"]
    E --> D["4. Decisión<br/>(estado del radar)"]
    D --> P["5. Propagación<br/>(contratos, reglas, stack, datos)"]
    P --> V["6. Verificación<br/>(auditoría + métricas)"]
    V --> C["7. Cierre<br/>(lección + radar)"]
    C -.->|nueva señal| S
```

Ningún paso se salta. Una tecnología no entra al proyecto por un commit directo: entra por una decisión
trazable.

## 4. Señales

### 4.1 Tipos

| Tipo | Origen | Ejemplo |
| --- | --- | --- |
| `FALLO_AUDITORIA` | Uso del producto | "La regla `FR-02` marcó un falso positivo" |
| `FRICCION_USUARIO` | Rol A / Rol B | "No puedo versionar el prompt sin perder criterios" |
| `OBSOLESCENCIA` | Release notes / calendario | "Node 20 entra en mantenimiento en 2026" |
| `VULNERABILIDAD` | CVE / aviso del proveedor | "CVE crítica en una dependencia" |
| `NUEVA_TECNOLOGIA` | Ecosistema | "El proyecto auditado migró a Vue 4" |
| `CAMBIO_NORMATIVO` | Regulador / estándar | "Nuevo código EPSG para la región" |
| `CAMBIO_PROVEEDOR` | GitHub, OpenCode, MCP | "La API cambió el formato del árbol" |

### 4.2 Ámbito

| Ámbito | Significado | Efecto |
| --- | --- | --- |
| `HERRAMIENTA` | Afecta al propio Orquestador | Puede cambiar stack, reglas o contratos |
| `PROYECTO_AUDITADO` | Afecta a lo que el motor analiza | Puede exigir un *rule pack* o un parser nuevo |

### 4.3 Canales de captura

| Canal | Uso | Requisito |
| --- | --- | --- |
| Consola web → **Nueva señal** | Vía principal | Formulario validado con `FeedbackSignalSchema` |
| Issue `tech-radar` | Señales que requieren discusión | Plantilla con evidencia |
| Revisión mensual del radar | Señales acumuladas | Acta con decisiones |
| Fallo de auditoría | Botón "esto es un falso positivo" | Crea señal con `reglaId` y evidencia |
| Release notes / CVE | Carga manual en MVP | Enlace y fecha en la señal |

**Regla `FB-01`:** toda señal declara tipo, ámbito, impacto, urgencia y evidencia. Sin evidencia no se
triaja.

## 5. Triaje

Plazo máximo desde la captura:

| Urgencia | Plazo de triaje | Ejemplo |
| --- | --- | --- |
| `CRITICA` | 72 horas | CVE crítica explotable, brecha de seguridad |
| `ALTA` | 5 días hábiles | Breaking change de runtime, norma que invalida datos |
| `NORMAL` | 10 días hábiles | Versión mayor de librería, nueva capacidad de OpenCode |
| `BAJA` | 30 días | Mejora de ergonomía, tecnología emergente |

Salidas del triaje:

1. **Duplicada** → se vincula a la señal existente y se cierra.
2. **Fuera de alcance** → se archiva con motivo; si es V2, va al Icebox.
3. **Aceptada** → pasa a evaluación con responsable y fecha.

## 6. Evaluación

### 6.1 Ficha tecnológica

Toda señal aceptada produce una ficha con:

| Campo | Contenido |
| --- | --- |
| Nombre y versión objetivo | `zod@4.0.0` |
| Problema que resuelve | Qué duele hoy |
| Alternativas | Al menos dos, incluida "no cambiar" |
| Compatibilidad | Con contratos, runtime y stack actual |
| Madurez | Adopción, releases, issues abiertos |
| Seguridad | CVE conocidas, mantenimiento activo |
| Licencia | Compatible con el proyecto |
| Costo operativo | RAM, build, curva de aprendizaje |
| Reversibilidad | ¿Se puede volver atrás en < 1 día? |
| Evidencia | Enlaces, benchmarks, pruebas de concepto |

### 6.2 Score determinista

Seis criterios, cada uno de `0` a `5`, con pesos enteros que suman 100:

| Criterio | Peso |
| --- | --- |
| Compatibilidad | 25 |
| Madurez | 20 |
| Seguridad | 20 |
| Costo operativo (5 = más barato) | 15 |
| Licencia | 10 |
| Reversibilidad | 10 |

$$
S_{bp} = 20 \cdot \sum_{i=1}^{6} c_i \cdot w_i
$$

$S_{bp}$ son **puntos base enteros** (0–10 000); el score porcentual es $S_{bp}/100$. Se calcula con
aritmética entera para no introducir error de punto flotante (`NUM-01`).

### 6.3 Umbrales

| Score | Estado propuesto |
| --- | --- |
| ≥ 80 | `ADOPTAR` |
| 60–79 | `PROBAR` |
| 40–59 | `EVALUAR` |
| < 40 | `MANTENER` (o `RETIRAR` si ya está en uso y existe reemplazo) |

El score **propone**; la decisión la toma la dupla. Un score alto no autoriza adopción automática.

## 7. Radar tecnológico

### 7.1 Estados

| Estado | Significado | Qué permite |
| --- | --- | --- |
| `ADOPTAR` | Usar por defecto en proyectos nuevos | Incluir en stack oficial |
| `PROBAR` | Piloto acotado, con rollback | Rama o módulo aislado |
| `EVALUAR` | Investigar sin compromiso | Spike, benchmark |
| `MANTENER` | No cambiar todavía | Uso actual permitido |
| `RETIRAR` | Migrar fuera | Prohibido en código nuevo |

### 7.2 Transiciones

```mermaid
stateDiagram-v2
    [*] --> EVALUAR
    EVALUAR --> PROBAR: score ≥ 60 + plan
    PROBAR --> ADOPTAR: verificación exitosa
    PROBAR --> MANTENER: piloto falla
    EVALUAR --> MANTENER: no conviene
    MANTENER --> RETIRAR: obsolescencia o reemplazo
    ADOPTAR --> RETIRAR: fin de vida
    RETIRAR --> [*]
```

Toda transición queda registrada en `adaptation_decisions` con actor, fecha y evidencia.

### 7.3 Snapshot versionado

El radar se materializa en `tech-radar.json` en la raíz del repositorio:

```json
{
  "version": "2026.12",
  "actualizadoEn": "2026-12-03",
  "entradas": [
    {
      "id": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
      "nombre": "zod",
      "versionObjetivo": "3.23.8",
      "estado": "ADOPTAR",
      "ambito": "HERRAMIENTA",
      "categoria": "contratos",
      "desde": "2026-12-03",
      "evidencia": "docs/adr/ADR-0002-typescript-zod.md",
      "scoreBp": 8500
    },
    {
      "id": "f2a3b4c5-d6e7-4f8a-9b0c-1d2e3f4a5b6c",
      "nombre": "express",
      "versionObjetivo": "4.x",
      "estado": "MANTENER",
      "ambito": "HERRAMIENTA",
      "categoria": "http",
      "desde": "2026-12-03",
      "evidencia": "docs/16-riesgos-decisiones.md#D-01",
      "scoreBp": null
    }
  ]
}
```

**Por qué un snapshot y no una consulta en vivo:** el auditor debe ser determinista y funcionar sin red. El
radar se actualiza por PR; la consulta a fuentes externas es un acto humano (o V2).

## 8. Decisión de adaptación

Forma definida en `feedback.contract.ts` (`docs/06` §6.3):

```ts
interface AdaptationDecision {
  id: string;
  signalIds: string[];
  radarEntryId: string;
  estado: 'PROPUESTA' | 'APROBADA' | 'EN_CURSO' | 'VERIFICADA' | 'RECHAZADA' | 'REVERTIDA';
  alcance: 'CONTRATO' | 'REGLA' | 'STACK' | 'DATOS' | 'UI' | 'PROCESO' | 'SEGURIDAD';
  plan: string;
  rollback: string;
  ventanaObservacionDias: number;
  owner: string;
  evidencia: string;
  creadoEn: string;
}
```

Campos obligatorios:

| Campo | Regla |
| --- | --- |
| `plan` | Al menos 3 pasos verificables |
| `rollback` | Cómo volver atrás y en cuánto tiempo |
| `ventanaObservacionDias` | Mínimo 7 para `PROBAR`, 14 para `ADOPTAR` |
| `owner` | Una persona, no "el equipo" |
| `evidencia` | Enlace a la ficha y a la prueba |

## 9. Propagación

Matriz de impacto: qué artefacto cambia según el alcance.

| Alcance | Artefactos | Responsable | Efecto de versión |
| --- | --- | --- | --- |
| `CONTRATO` | `contracts/*.ts`, `docs/06`, tests | Rol A | semver del contrato |
| `REGLA` | `agents.md`, `docs/07`, fixtures | Rol A | minor del documento |
| `STACK` | `docs/04`, `package.json`, ADR | Rol B | minor del proyecto |
| `DATOS` | `docs/09`, migración | Rol B | migración nueva |
| `UI` | `docs/11`, componentes | Rol B | minor |
| `PROCESO` | `docs/02`, `docs/14` | Rol A | patch |
| `SEGURIDAD` | `agents.md` §7, auditor | Ambos | minor |

**Regla `FB-04`:** ninguna adaptación se considera completa si no actualizó **todos** los artefactos de su
fila.

## 10. Verificación y cierre

| Paso | Evidencia |
| --- | --- |
| Auditoría del propio repo | 0 `BLOCKER` |
| Suite completa | Verde |
| Ventana de observación | Métricas antes/después |
| Revisión del par | PR aprobado |
| Cierre | Lección en el acta + radar actualizado |

Si la verificación falla: se ejecuta el `rollback` y la decisión pasa a `REVERTIDA`. Revertir no es fracaso;
es el sistema funcionando.

## 11. Métricas del sistema

| Métrica | Definición | Objetivo |
| --- | --- | --- |
| `TTT` | Señal → triaje | ≤ 5 días hábiles (normal) |
| `TTD` | Señal → decisión | ≤ 15 días hábiles |
| `TTV` | Decisión → verificación | ≤ 30 días |
| `deudaVersion` | Dependencias fuera de soporte / total | ≤ 10 % |
| `tasaReversion` | Adaptaciones revertidas / adaptaciones | ≤ 20 % |
| `edadRadar` | Días desde la última revisión | ≤ 31 |
| `duplicados` | Señales duplicadas / señales | ≤ 15 % |

`edadRadar > 31` genera una señal automática `OBSOLESCENCIA` de urgencia `BAJA`.

## 12. Gobernanza

| Decisión | Quién | Quórum |
| --- | --- | --- |
| Triaje | Rol A | 1 |
| Evaluación técnica | Rol B propone | 1 |
| `EVALUAR` / `MANTENER` | Rol A | 1 |
| `PROBAR` | Ambos | 2 |
| `ADOPTAR` / `RETIRAR` | Ambos | 2 |
| Rollback | Quien detecta | 1, con aviso inmediato |

Cadencia:

- **Revisión mensual** del radar (primer lunes hábil), 45 minutos.
- **Revisión extraordinaria** ante señal `CRITICA`.
- **Revisión de cierre de etapa** para consolidar deuda tecnológica.

## 13. Alcance MVP vs. V2

| Capacidad | MVP (Horizonte 1) | V2 (Icebox) |
| --- | --- | --- |
| Captura de señales | Formulario + Issue + botón de falso positivo | Ingesta automática de CVE y releases |
| Triaje | Manual con SLA | Priorización asistida |
| Evaluación | Ficha manual + score calculado | Borrador automático de ficha |
| Radar | `tech-radar.json` versionado | Sincronización con GitHub |
| Propagación | Manual guiada por matriz | Generación de PR de adaptación |
| Verificación | Auditoría + ventana de observación | Canary y rollback automático |
| Rule packs | Solo TypeScript/JavaScript | Packs por lenguaje/framework |
| Skills | Ninguna generación | Regeneración automática |

**Regla de alcance:** en el MVP el sistema es **manual y determinista**. Automatizar la decisión sin datos de
uso sería sobre-ingeniería.

## 14. Integración con el resto del sistema

```mermaid
flowchart TB
    SIG["feedback_signals"] --> DEC["adaptation_decisions"]
    DEC --> RAD["tech-radar.json"]
    RAD --> AUD["DEP-01 / DEP-02"]
    DEC --> CT["contracts/"]
    DEC --> AG["agents.md"]
    DEC --> ST["docs/04 + ADR"]
    AUD --> REP["AuditReport"]
    REP --> SIG
```

| Componente | Punto de contacto |
| --- | --- |
| Contratos | `feedback.contract.ts` |
| Auditor | Reglas `DEP-01`, `DEP-02`, `SYS-05` |
| API | `/feedback`, `/radar`, `/adaptations` |
| Consola | Bandeja de señales + tablero de radar |
| Datos | `feedback_signals`, `tech_radar_entries`, `adaptation_decisions` |
| Proceso | Revisión mensual + acta de cierre |

## 15. Anti-patrones

| Anti-patrón | Por qué es peligroso | Corrección |
| --- | --- | --- |
| Auto-actualizar dependencias | Rompe reproducibilidad y auditoría | Radar + decisión + PR |
| Adoptar por moda | Costo sin beneficio | Ficha con alternativas y score |
| Radar sin decisiones | Burocracia | Toda entrada tiene decisión y fecha |
| Fatiga de señales | Se ignoran las importantes | SLA por urgencia + deduplicación |
| Congelar el stack | Obsolescencia y CVE | Revisión mensual obligatoria |
| Actualizar sin rollback | Incidente sin salida | `rollback` obligatorio |
| Reglas hardcodeadas por versión | Motor frágil | Reglas + radar como datos |

## 16. Ejemplo end-to-end

**Señal:** `zod@4` publica una versión mayor con cambios incompatibles.

| Paso | Acción | Evidencia |
| --- | --- | --- |
| 1. Señal | `OBSOLESCENCIA`, ámbito `HERRAMIENTA`, impacto `CONTRATO`, urgencia `ALTA` | Release notes |
| 2. Triaje | Aceptada, owner Rol B | `feedback_signals` |
| 3. Evaluación | Ficha: compatibilidad 3, madurez 4, seguridad 5, costo 3, licencia 5, reversibilidad 4 → `S_bp = 20·(75+80+100+45+50+40) = 7 800` → 78 | Ficha |
| 4. Decisión | `PROBAR` en rama, 14 días de observación, rollback = fijar 3.x | `adaptation_decisions` |
| 5. Propagación | `contractVersion` major, tests, `docs/06`, `docs/04` | PR |
| 6. Verificación | Auditoría limpia, suite verde, sin regresiones | Reporte |
| 7. Cierre | Radar `ADOPTAR`, lección registrada | `tech-radar.json` |

**Contraejemplo:** el proyecto auditado usa un framework no soportado. No se improvisa un parser: el motor
emite `SYS-05` (`INFO`, "stack no soportado") y se abre una señal `NUEVA_TECNOLOGIA` con ámbito
`PROYECTO_AUDITADO` para planificar el *rule pack* en V2.

## 17. Enlaces

- Blueprint: [`00-master-blueprint.md`](00-master-blueprint.md) §10
- Contrato: [`06-contratos.md`](06-contratos.md) §6
- Reglas del auditor: [`07-motor-auditoria.md`](07-motor-auditoria.md) §6.8
- API: [`10-api-rest.md`](10-api-rest.md) §3.11–3.13
- Consola: [`11-consola-web.md`](11-consola-web.md) §4.8
- Datos: [`09-modelo-datos.md`](09-modelo-datos.md) §3.8–3.10
- Decisión: [`adr/ADR-0007-retroalimentacion-radar.md`](adr/ADR-0007-retroalimentacion-radar.md)
- Ficha: [`plantillas/ficha-tecnologia.md`](plantillas/ficha-tecnologia.md)
