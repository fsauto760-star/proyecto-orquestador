# agents.md — Constitución del Repositorio

> **Naturaleza del documento:** normativo. No es una guía ni una sugerencia. Todo agente de IA
> (OpenCode y cualquier otro) y toda persona que escriba código en este repositorio está subordinada a
> estas reglas. Cada regla tiene un identificador estable (`FR-*`, `CT-*`, `NUM-*`, `GEO-*`, `MCP-*`,
> `SEC-*`, `GIT-*`, `DOC-*`, `FB-*`, `DEP-*`) que el motor de auditoría usa como referencia de hallazgo.
>
> **Autoridad:** `docs/00-master-blueprint.md` define el alcance; este documento define la ejecución. Si
> una regla de este archivo contradice el blueprint, prevalece el blueprint y este archivo se corrige.

> [!IMPORTANT]
> **Quick Start para Agentes (Ramp-Up Exprés):**
> - **Estado actual:** Fase documental (Pre-Etapa 1A). **No hay código productivo en `src/` todavía.**
> - **Contratos primero (`FR-01`):** Nunca declares tipos de datos intercambiados en `src/frontend` o `src/backend`. Importa siempre desde `contracts/`.
> - **Fronteras estrictas (`FR-02`):** `src/frontend` tiene prohibido importar código de `src/backend` o dependencias de BD (`pg`, etc.).
> - **Dinero y magnitudes (`NUM-01` / `NUM-04`):** Prohibido `float` para dinero (usar `Centavos` o `DecimalString`). Toda magnitud física declara unidad.
> - **Espacial (`GEO-01`):** Toda entidad territorial exige CRS (`srid`/`EPSG`).

| Campo | Valor |
| --- | --- |
| Versión | `1.1.0` |
| Aplica a | Todo el monorepo `proyecto-orquestador` |
| Vigencia | Desde Etapa 1A |
| Revisión | Rol A (Felipe); aprobación de cambios por PR revisado por el par |

---

## 0. Principios rectores

1. **Contratos primero.** El contrato existe antes que el código que lo consume.
2. **Fronteras explícitas.** Cada carpeta tiene un dueño, un propósito y una lista de prohibiciones.
3. **Solo lectura por defecto.** Toda integración externa nace sin permisos de escritura.
4. **Exactitud antes que comodidad.** Dinero decimal, coordenadas con CRS, unidades declaradas.
5. **Determinismo.** Misma entrada, misma salida. Sin aleatoriedad, sin relojes ocultos, sin red en el
   núcleo de auditoría.
6. **Alcance cerrado.** Lo que no está en el Horizonte 1 no se implementa: se documenta y se envía al
   Icebox V2.
7. **Trazabilidad.** Cada cambio se puede rastrear a un Issue, un contrato y una entrada de CHANGELOG.

---

## 1. Mapa de capas y propiedad

```mermaid
flowchart LR
    subgraph GOB["Gobernanza (solo lectura para agentes)"]
        AG[agents.md]
        CT[contracts/]
        DOC[docs/]
    end

    subgraph EJEC["Ejecución"]
        FE[src/frontend]
        BE[src/backend]
        MCP[src/mcp-bridges]
        TST[tests/]
    end

    CT --> FE
    CT --> BE
    CT --> MCP
    CT --> TST
    AG -.-> FE
    AG -.-> BE
    AG -.-> MCP
    FE -->|HTTP tipado| BE
    BE -->|stdio| MCP
    BE --> DB[(PostgreSQL)]
```

| Capa | Ruta | Propietario | Puede leer | Puede escribir |
| --- | --- | --- | --- | --- |
| Gobernanza | `contracts/`, `agents.md`, `docs/` | Rol A | Todo | Solo Rol A vía PR `docs/` |
| Frontend | `src/frontend/` | Rol B | `contracts/`, su propia carpeta | Su propia carpeta |
| Backend | `src/backend/` | Rol B | `contracts/`, `src/backend/` | Su propia carpeta |
| Puentes MCP | `src/mcp-bridges/` | Rol B | `contracts/`, `src/backend/auditor/` (API pública) | Su propia carpeta |
| Pruebas | `tests/` | Ambos | Todo lo anterior | `tests/` |
| Configuración | `opencode.json`, `.env.example` | Rol B | — | Raíz, con revisión del par |

---

## 2. Reglas de frontera (`FR`)

### FR-01 — Contratos como única fuente de verdad

Ningún módulo de `src/frontend/`, `src/backend/` o `src/mcp-bridges/` puede declarar interfaces, tipos o
esquemas que describan datos intercambiados entre capas. Todo tipo de entrada/salida se **importa** desde
`contracts/`.

**Prohibido:**

```ts
// src/frontend/services/project.service.ts
interface ProyectoDTO { id: string; nombre: string } // ❌ FR-01
```

**Correcto:**

```ts
// src/frontend/services/project.service.ts
import type { ProyectoOrquestador } from '../../../contracts/project.contract';
```

**Excepción:** tipos puramente locales de UI (por ejemplo, el estado de un modal) que nunca cruzan una
frontera de capa ni se serializan. Deben nombrarse con sufijo `UI` y vivir en el mismo archivo del
componente.

### FR-02 — Frontend no importa backend

`src/frontend/**` tiene prohibido importar cualquier archivo bajo `src/backend/**`, `src/mcp-bridges/**` o
dependencias de acceso a datos (`pg`, `postgres`, `prisma`, `drizzle`, `knex`, `typeorm`, `sequelize`,
`mongoose`, `ioredis`). La comunicación ocurre exclusivamente por HTTP contra los endpoints definidos en
`contracts/`.

### FR-03 — Backend no importa frontend

`src/backend/**` tiene prohibido importar `src/frontend/**`. Si necesita una estructura compartida, va a
`contracts/`.

### FR-04 — MCP no accede a la base de datos

`src/mcp-bridges/**` no importa drivers de base de datos ni abre conexiones propias. Consume el motor de
auditoría a través de su API pública (`src/backend/auditor/index.ts`) o de la API HTTP interna.

### FR-05 — Dirección única de dependencias

El grafo de dependencias permitido es:

```text
contracts  →  (nada)
frontend   →  contracts
backend    →  contracts
mcp-bridges→  contracts, backend/auditor (API pública)
tests      →  contracts, frontend, backend, mcp-bridges
```

Cualquier arista fuera de esta lista es una violación de frontera.

### FR-06 — Sin rutas relativas que escapen de la capa

Un import dentro de `src/frontend/` no puede usar `../backend/...` ni `../../backend/...`. El auditor
resuelve la ruta y verifica la capa destino, no la forma textual del import.

### FR-07 — Sin barrels que reexporten capas ajenas

Un `index.ts` de `src/frontend/` no puede reexportar símbolos de `src/backend/`. Los barrels solo agrupan
su propia capa.

### FR-08 — Imports profundos hacia contratos

Un import relativo con tres o más niveles (`../../../contracts/...`) se considera frágil: debe usar el alias
del proyecto (`@contracts/...`). Es una regla `MINOR` de mantenibilidad, no de corrección.

---

## 3. Reglas de contrato (`CT`)

### CT-01 — Esquema y tipo juntos

Todo contrato exporta, para cada estructura, el tipo TypeScript **y** su esquema Zod, con el sufijo
`Schema`. Ambos deben vivir en el mismo archivo y describir exactamente la misma forma.

```ts
export const ProyectoOrquestadorSchema = z.object({ /* ... */ });
export type ProyectoOrquestador = z.infer<typeof ProyectoOrquestadorSchema>;
```

### CT-02 — Validación en el borde

Todo dato que entra al backend (body, query, params, respuesta de GitHub) se valida con el esquema Zod del
contrato **antes** de usarse. No se valida "en el medio" del caso de uso.

### CT-03 — Contratos inmutables en tiempo de ejecución

Los objetos que cruzan una frontera se tratan como de solo lectura (`Readonly<T>`, `as const`, congelado en
desarrollo). Un módulo no muta el objeto que recibió: devuelve una copia.

### CT-04 — Sin `any` en contratos

Prohibido `any`, `unknown` sin estrechamiento inmediato y `@ts-ignore` en `contracts/`. Si el dato es
dinámico, se modela como unión discriminada explícita.

### CT-05 — Versionado semántico del contrato

Cada contrato declara `contractVersion` (semver). Cambio incompatible ⇒ `major`; campo nuevo opcional ⇒
`minor`; documentación o corrección sin cambio de forma ⇒ `patch`. El consumidor declara la versión que
espera.

### CT-06 — Sin campos opcionales ambiguos

Un campo opcional debe tener semántica definida: `undefined` = no provisto; `null` = provisto y vacío. No
se usan ambos para el mismo significado.

### CT-07 — Nombres estables

Los nombres de campo viajan en JSON y son parte del contrato. Se escriben en `camelCase` y no se renombran
sin cambio de versión `major`.

### CT-08 — Extensiones reservadas, no implementadas

`contracts/extensions.contract.ts` contiene las interfaces de V2 (`Money`, `SpatialRef`, `SkillSpec`,
`AccountingEntry`, `HardwareBudget`). En el MVP se declaran y se prueban como tipos; **no** se implementa su
lógica.

---

## 4. Reglas numéricas (`NUM`)

### NUM-01 — Prohibido `float` para dinero

Ningún campo monetario, contable, fiscal o de inventario puede tiparse como `number`/`float`/`double`. Se
usa:

- `Centavos` (entero, `bigint` o `number` seguro) para el MVP, o
- `DecimalString` (cadena decimal normalizada) cuando se requiera precisión arbitraria.

El nombre del campo debe terminar en `Centavos` o `Decimal` para que el auditor lo reconozca.

### NUM-02 — Redondeo explícito y único

Toda operación que requiera redondeo declara su política (`HALF_UP`, `HALF_EVEN`, etc.) y la aplica en un
único módulo utilitario. Prohibido redondear "al vuelo" en varios lugares.

### NUM-03 — Comparaciones con tolerancia declarada

Las comparaciones de magnitudes físicas usan una tolerancia explícita (`epsilon`) acorde a la unidad y a la
precisión del instrumento. Prohibida la comparación exacta de flotantes.

### NUM-04 — Unidades en el nombre o en el tipo

Toda magnitud física declara unidad SI en el nombre del campo (`longitudM`, `masaKg`, `tiempoS`,
`energiaJ`) o usa un tipo con unidad (`Quantity<Unidad>`). Prohibido `valor: number` sin unidad.

### NUM-05 — Enteros seguros

Los identificadores y contadores usan `string` (UUID) o enteros dentro del rango seguro de JavaScript. No
se usan enteros de 64 bits como `number` sin `bigint`.

---

## 5. Reglas espaciales (`GEO`)

### GEO-01 — CRS obligatorio

Toda entidad con componente territorial declara `srid` (entero EPSG) o `epsg` (código con prefijo, p. ej.
`EPSG:4326`). Sin CRS, la entidad no se persiste ni se serializa.

### GEO-02 — SRID por defecto del proyecto

El CRS de almacenamiento es `EPSG:4326` (WGS 84) salvo decisión contraria registrada en ADR. El CRS de
cálculo planar para Colombia es `EPSG:9377` (MAGNA-SIRGAS / Origen-Nacional). La conversión es explícita y
nunca implícita.

### GEO-03 — Planar vs. geodésico

Los cálculos de distancia, área y orientación declaran si son planares (proyección) o geodésicos
(elipsoide). Prohibido mezclar ambos en una misma operación sin conversión documentada.

### GEO-04 — Topología antes de persistir

Antes de guardar geometrías se valida topología OGC (validez, cierre de anillos, auto-intersecciones). Una
geometría inválida se rechaza con error tipado, no se "corrige" silenciosamente.

### GEO-05 — Coordenadas ordenadas

El orden es siempre `(x, y)` = `(longitud, latitud)` para geográficas y `(este, norte)` para proyectadas.
Se documenta en el contrato y se prueba con un punto conocido.

---

## 6. Reglas MCP (`MCP`)

### MCP-01 — Solo lectura por defecto

Todo servidor MCP arranca con `ORQUESTADOR_READONLY=1`. Cualquier operación de escritura exige una variable
explícita adicional y confirmación humana registrada.

### MCP-02 — Toolset mínimo

Cada servidor expone el menor número de herramientas posible (`ORQUESTADOR_TOOLSET=minimal`). Herramientas
de diagnóstico, volcado masivo o escritura no se exponen en el toolset por defecto.

### MCP-03 — Salidas acotadas

Toda respuesta de herramienta MCP tiene un límite duro de tamaño (por defecto 32 KB) y devuelve resúmenes
paginados, no volcados completos. Se declara el límite en la descripción de la herramienta.

### MCP-04 — Sin secretos en argumentos ni en logs

Los servidores MCP no reciben tokens por argumento de línea de comandos ni los escriben en logs. Se leen de
entorno y se redactan en cualquier mensaje de error.

### MCP-05 — Procesos locales auditados

Todo bloque `type: "local"` de `opencode.json` debe apuntar a un binario del propio repositorio, con ruta
relativa, y estar justificado en `docs/08-mcp-interoperabilidad.md`. Prohibido ejecutar binarios descargados
sin verificación de hash.

### MCP-06 — Desconexión al terminar

Tras una sesión de edición asistida, el servidor MCP se desconecta y la validación final se ejecuta con las
herramientas nativas del proyecto.

---

## 7. Reglas de seguridad (`SEC`)

### SEC-01 — Sin credenciales en el repositorio

Prohibido commitear `.env`, tokens, claves, certificados o cadenas de conexión. Solo se versiona
`.env.example` con valores ficticios y comentarios.

### SEC-02 — Validación de entrada en todos los bordes

Toda entrada externa (HTTP, MCP, archivo, GitHub) se valida con el esquema del contrato antes de procesarse.

### SEC-03 — Sin ejecución dinámica de código

Prohibido `eval`, `new Function`, `vm.runInNewContext` sobre contenido de usuario o de repositorios
auditados. El auditor analiza texto/AST, nunca ejecuta el código auditado.

### SEC-04 — Rutas confinadas

Toda ruta de archivo derivada de entrada externa se normaliza y se verifica contra un directorio raíz
permitido (prevención de *path traversal*).

### SEC-05 — Registro sin datos sensibles

Los logs no incluyen tokens, cuerpos completos de prompts privados ni rutas absolutas del usuario. Se
registran identificadores y hashes.

### SEC-06 — Dependencias con licencia y CVE verificados

Toda dependencia nueva se justifica en el PR con licencia compatible y sin CVE crítica conocida.

### SEC-07 — Supresiones auditables

Un hallazgo solo puede suprimirse con un comentario `// orquestador-ignore <REGLA>: <razón>` de al menos 15
caracteres. La supresión no aplica a `SEC-01`, `SEC-02`, `SEC-03` ni `CT-04`. Una supresión sin razón válida
genera un hallazgo `SYS-03`.

---

## 8. Reglas de Git y proceso (`GIT`)

### GIT-01 — Ramas

`main` protegida; `develop` integración; trabajo en `feat/`, `fix/`, `docs/`, `refactor/`, `chore/`, `test/`
desde `develop`.

### GIT-02 — Commits semánticos

Formato `tipo(alcance): descripción en imperativo`. Ejemplo: `feat(auditor): detectar imports cruzados`.

### GIT-03 — Nadie mergea su propio PR

Todo PR requiere revisión del par y cumple el checklist de `docs/14-dod-qa.md`.

### GIT-04 — PR pequeño

Un PR resuelve un Issue y no supera ~400 líneas netas de código productivo (excluyendo tests y lockfiles).
Si lo supera, se divide.

### GIT-05 — Sin artefactos

No se commitean `node_modules/`, `dist/`, `.venv/`, `coverage/`, `.env`, archivos temporales ni logs.

---

## 9. Reglas de documentación (`DOC`)

### DOC-01 — Todo cambio actualiza su documento

Un cambio de contrato actualiza `docs/06-contratos.md`; un cambio de regla actualiza este archivo; un hito
cerrado actualiza `CHANGELOG.md`.

### DOC-02 — ADR para decisiones irreversibles

Toda decisión que cueste más de un día revertir se registra como ADR en `docs/adr/` antes de implementarse.

### DOC-03 — Documento único por tema

No se duplica contenido entre documentos: se enlaza. Si dos documentos dicen lo mismo, uno está de más.

### DOC-04 — Enlaces verificables

Todo enlace interno apunta a un archivo existente. Los enlaces rotos son un defecto de QA.

---

## 10. Protocolo de actuación para agentes de IA

Cuando un agente reciba una tarea en este repositorio:

1. **Leer** `docs/00-master-blueprint.md` (secciones 0, 3 y 6) y este archivo.
2. **Verificar alcance.** Si la tarea pertenece al Horizonte 2, detenerse y responder: "fuera de alcance
   MVP; se documenta en el Icebox".
3. **Localizar el contrato.** Si no existe el contrato necesario, proponerlo a Rol A; no inventarlo en
   `src/`.
4. **Proponer en 3 líneas** el enfoque antes de escribir código en módulos complejos.
5. **Implementar** respetando la capa asignada y sin tocar carpetas de otra capa.
6. **Probar** con casos borde y ejecutar el auditor local.
7. **Reportar** qué reglas (`FR-*`, `CT-*`, …) cumple y cuáles quedan pendientes.

**Prohibiciones absolutas para agentes:**

- Crear carpetas nuevas en `src/` sin actualizar `docs/05-estructura-monorepo.md`.
- Añadir dependencias sin justificación en el PR.
- Modificar `contracts/` para "hacer que compile" el código de una capa.
- Silenciar errores con `try/catch` vacío, `@ts-ignore` o `eslint-disable` sin comentario justificativo.
- Generar código de V2 "por si acaso".

---

## 11. Reglas de retroalimentación y adaptación (`FB`, `DEP`)

### FB-01 — Señal completa

Toda señal de retroalimentación declara `tipo`, `ambito`, `impacto`, `urgencia` y `evidencia`. Una señal sin
evidencia no se triaja: se devuelve al emisor.

### FB-02 — Prohibida la actualización automática

Ninguna dependencia, runtime o servicio se actualiza de forma automática. Toda actualización pasa por el
bucle: señal → evaluación → decisión → propagación → verificación.

### FB-03 — Decisión con plan, rollback y observación

Una adaptación no se aprueba sin: plan de al menos 3 pasos verificables, procedimiento de rollback y ventana
de observación (≥ 7 días para `PROBAR`, ≥ 14 para `ADOPTAR`).

### FB-04 — Propagación completa

Una adaptación solo se cierra si actualizó todos los artefactos de su fila en la matriz de impacto
(`docs/20-sistema-retroalimentacion.md` §9). Actualizar el código sin actualizar la regla o el contrato deja
la adaptación a medias.

### FB-05 — Radar como dato versionado

El conocimiento tecnológico vive en `tech-radar.json` y se actualiza por PR. El auditor lo lee sin red y de
forma determinista. Prohibido consultar APIs externas desde el motor de auditoría.

### FB-06 — Stack no soportado, explícito

Si el motor encuentra un lenguaje o framework que no soporta, emite `SYS-05` (`INFO`, "stack no soportado") y
abre una señal `NUEVA_TECNOLOGIA`. Prohibido ignorarlo en silencio o inventar un parser improvisado.

### DEP-01 — Dependencia en estado `RETIRAR`

Una dependencia marcada `RETIRAR` en el radar no puede introducirse en código nuevo. Es un hallazgo
`BLOCKER`.

### DEP-02 — Dependencia fuera del radar

Una dependencia nueva que no figura en `tech-radar.json` genera un hallazgo `MINOR` y exige registrarla en el
mismo PR que la introduce.

---

## 12. Registro de cambios

| Versión | Fecha | Cambio |
| --- | --- | --- |
| 1.0.0 | 2026-12-03 | Emisión inicial: fronteras, contratos, numérico, espacial, MCP, seguridad, Git y documentación. |
| 1.1.0 | 2026-12-03 | Añadidas reglas `FB-01`–`FB-06` y `DEP-01`–`DEP-02` para el sistema de retroalimentación y adaptación tecnológica. |
