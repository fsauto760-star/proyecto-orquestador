# 07 — Motor de Auditoría

| Campo | Valor |
| --- | --- |
| Documento | `docs/07-motor-auditoria.md` |
| Deriva de | Blueprint §3, §6.2 |
| Estado | Aprobado — base para Etapa 1B |
| Audiencia | Rol B (implementación), Rol A (QA) |

---

## 1. Propósito

El motor recibe un proyecto y una fuente de código, y devuelve un **reporte determinista** de violaciones a
`agents.md`. No corrige, no ejecuta y no escribe: solo observa y clasifica.

```ts
auditProject(input: AuditInput): AuditReport
```

## 2. No-objetivos

- No es un linter de estilo (formato, comillas, longitud de línea).
- No ejecuta el código auditado ni resuelve dependencias externas.
- No hace type-checking completo del proyecto auditado.
- No analiza binarios ni minificados.
- No modifica archivos.

## 3. Pipeline

```mermaid
flowchart LR
    A["1. Resolver fuente"] --> B["2. Escanear archivos"]
    B --> C["3. Extraer imports"]
    C --> D["4. Construir grafo"]
    D --> E["5. Aplicar reglas"]
    E --> F["6. Normalizar hallazgos"]
    F --> G["7. Calcular reportHash"]
    G --> H["AuditReport"]
```

| Etapa | Entrada | Salida | Falla si |
| --- | --- | --- | --- |
| 1. Resolver fuente | `FuenteCodigo` | raíz local o árbol remoto + SHA | ruta fuera del confinamiento, SHA inválido |
| 2. Escanear | raíz | lista de `ArchivoAnalizable` | límite de archivos excedido |
| 3. Extraer imports | archivo | `ImportRef[]` | archivo ilegible (se omite con `INFO`) |
| 4. Construir grafo | imports | grafo de módulos y capas | — |
| 5. Aplicar reglas | contexto | `Hallazgo[]` | regla lanza excepción (se aísla y se reporta `INTERNAL`) |
| 6. Normalizar | hallazgos | hallazgos ordenados y deduplicados | — |
| 7. Firmar | reporte | `reportHash` | — |

## 4. Determinismo

El reporte debe ser idéntico byte a byte para la misma entrada. Para lograrlo:

| Riesgo | Mitigación |
| --- | --- |
| Orden de archivos variable | Orden lexicográfico por ruta relativa POSIX (`/`) |
| Rutas absolutas | Se guardan relativas a la raíz, con `/` |
| Timestamps | `generadoEn` se excluye del hash |
| Locale | Comparaciones con `localeCompare('en')` o comparación de bytes |
| Aleatoriedad | Prohibido `Math.random`, `crypto.randomUUID` en el motor |
| Concurrencia | Reglas puras; si se paraleliza, se ordena al final |
| Duplicados | Deduplicación por `(reglaId, archivo, linea, columna, mensaje)` |

**Prueba de determinismo:** ejecutar dos veces la misma auditoría y comparar `reportHash`. Debe coincidir.

## 5. Escaneo de archivos

| Parámetro | Valor por defecto | Configurable |
| --- | --- | --- |
| Extensiones analizadas | `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs` | Sí |
| Tamaño máximo por archivo | 512 KB | Sí |
| Archivos máximos | 5 000 | Sí (`limiteArchivos`) |
| Directorios excluidos | `node_modules`, `dist`, `build`, `coverage`, `.git`, `.venv`, `vendor` | Sí |
| Archivos excluidos | `*.min.js`, `*.map`, `*.lock`, `package-lock.json` | Sí |
| Detección de binario | byte NUL en los primeros 8 KB | — |

Un archivo omitido por tamaño o binario genera un hallazgo `INFO` con regla `SYS-01`, para que el usuario
sepa que el reporte no cubrió todo.

## 6. Catálogo de reglas

### 6.1 Fronteras (`FR`)

| ID | Severidad | Detecta | Mensaje |
| --- | --- | --- | --- |
| `FR-01` | `BLOCKER` | `interface`/`type`/`z.object` con nombre de DTO (`*DTO`, `*Payload`, `*Request`, `*Response`, `*Input`, `*Output`, `*Schema`) declarado en `src/**` fuera de `contracts/` | "Estructura de intercambio definida fuera de contracts" |
| `FR-02` | `BLOCKER` | Import resuelto desde `src/frontend/**` hacia `src/backend/**` o `src/mcp-bridges/**` | "Frontend importa backend" |
| `FR-03` | `BLOCKER` | Import resuelto desde `src/backend/**` hacia `src/frontend/**` | "Backend importa frontend" |
| `FR-04` | `BLOCKER` | Import de driver de BD (`pg`, `postgres`, `prisma`, `drizzle-orm`, `knex`, `typeorm`, `sequelize`, `mongoose`, `ioredis`) en `src/frontend/**` o `src/mcp-bridges/**` | "Acceso a datos fuera del backend" |
| `FR-05` | `BLOCKER` | Arista de dependencia fuera del grafo permitido | "Dependencia entre capas no permitida" |
| `FR-06` | `MAJOR` | Import con `../` que resuelve fuera de la capa de origen | "Import escapa de la capa" |
| `FR-07` | `MAJOR` | `index.ts` de una capa reexporta símbolos de otra capa | "Barrel reexporta capa ajena" |
| `FR-08` | `MINOR` | Import relativo profundo (`../../..`) que debería usar el alias de contracts | "Import frágil, usar alias" |

### 6.2 Contratos (`CT`)

| ID | Severidad | Detecta | Mensaje |
| --- | --- | --- | --- |
| `CT-01` | `MAJOR` | `interface`/`type` exportado en `contracts/` sin `*Schema` asociado | "Contrato sin esquema Zod" |
| `CT-02` | `MAJOR` | Handler HTTP usa `req.body`/`request.body` sin `Schema.parse`/`safeParse` en el mismo archivo | "Entrada no validada en el borde" |
| `CT-03` | `MINOR` | Mutación de un parámetro tipado `Readonly` (asignación a propiedad) | "Mutación de contrato inmutable" |
| `CT-04` | `BLOCKER` | `any`, `@ts-ignore`, `@ts-expect-error` en `contracts/**` | "Contrato debilitado" |
| `CT-05` | `MINOR` | Contrato sin `CONTRACT_VERSION` | "Contrato sin versión" |
| `CT-06` | `INFO` | Campo opcional sin comentario de semántica `undefined`/`null` | "Opcionalidad ambigua" |

### 6.3 Numérico (`NUM`)

| ID | Severidad | Detecta | Mensaje |
| --- | --- | --- | --- |
| `NUM-01` | `BLOCKER` | Campo cuyo nombre coincide con `/precio\|monto\|importe\|costo\|saldo\|total\|subtotal\|iva\|descuento\|tarifa/i` y tipo `number`/`float`/`double` | "Dinero en punto flotante" |
| `NUM-02` | `MAJOR` | `Math.round`/`toFixed`/`parseFloat` aplicado a un campo monetario | "Redondeo disperso" |
| `NUM-03` | `MINOR` | Comparación `===` entre dos expresiones de tipo flotante | "Comparación exacta de flotantes" |
| `NUM-04` | `INFO` | Campo numérico sin unidad en el nombre (`valor`, `cantidad`, `magnitud`) | "Magnitud sin unidad" |
| `NUM-05` | `MINOR` | Uso de `number` para un identificador de 64 bits | "Entero potencialmente inseguro" |

### 6.4 Espacial (`GEO`)

| ID | Severidad | Detecta | Mensaje |
| --- | --- | --- | --- |
| `GEO-01` | `BLOCKER` | Objeto con `lat`/`lng`/`latitud`/`longitud`/`geometry`/`geometria` y sin `srid`/`epsg`/`crs` | "Entidad territorial sin CRS" |
| `GEO-02` | `MAJOR` | CRS distinto de `EPSG:4326`/`EPSG:9377` sin ADR que lo justifique | "CRS no autorizado" |
| `GEO-03` | `MINOR` | Mezcla de funciones planares y geodésicas en el mismo módulo | "Mezcla planar/geodésico" |
| `GEO-04` | `MINOR` | Geometría persistida sin validación de topología previa | "Topología no validada" |

### 6.5 Seguridad (`SEC`)

| ID | Severidad | Detecta | Mensaje |
| --- | --- | --- | --- |
| `SEC-01` | `BLOCKER` | Patrón de token/clave (`ghp_`, `sk-`, `AKIA`, `-----BEGIN PRIVATE KEY-----`) en archivo versionado | "Credencial en el repositorio" |
| `SEC-02` | `BLOCKER` | `.env` versionado | "Archivo de entorno versionado" |
| `SEC-03` | `BLOCKER` | `eval`, `new Function`, `vm.runInNewContext` sobre datos | "Ejecución dinámica" |
| `SEC-04` | `MAJOR` | Concatenación de rutas con entrada externa sin `path.resolve` + verificación de prefijo | "Posible path traversal" |
| `SEC-05` | `MINOR` | Log de objeto completo que puede contener token | "Log potencialmente sensible" |

### 6.6 MCP (`MCP`)

| ID | Severidad | Detecta | Mensaje |
| --- | --- | --- | --- |
| `MCP-01` | `BLOCKER` | `opencode.json` con servidor local sin `ORQUESTADOR_READONLY=1` | "MCP sin modo solo lectura" |
| `MCP-02` | `MAJOR` | Servidor con más de 5 herramientas en toolset por defecto | "Toolset no minimal" |
| `MCP-03` | `MINOR` | Herramienta MCP sin límite de tamaño declarado | "Salida MCP sin límite" |
| `MCP-04` | `MAJOR` | Token en `command` o `environment` visible en el JSON versionado | "Secreto en configuración MCP" |

### 6.7 Sistema (`SYS`)

| ID | Severidad | Detecta |
| --- | --- | --- |
| `SYS-01` | `INFO` | Archivo omitido por tamaño, binario o exclusión |
| `SYS-02` | `INFO` | Regla deshabilitada por configuración |
| `SYS-03` | `MAJOR` | Supresión (`orquestador-ignore`) sin justificación |
| `SYS-04` | `MAJOR` | `tech-radar.json` ausente o inválido con reglas `DEP` activas |
| `SYS-05` | `INFO` | Stack o lenguaje no soportado por el *rule pack* activo |

### 6.8 Adaptación tecnológica (`DEP`)

Estas reglas conectan el motor con el radar versionado (`docs/20`). No hacen red: leen `tech-radar.json`
desde la raíz del proyecto auditado o desde el snapshot del propio Orquestador.

| ID | Severidad | Detecta | Mensaje |
| --- | --- | --- | --- |
| `DEP-01` | `BLOCKER` | Dependencia declarada en `package.json` marcada `RETIRAR` en el radar | "Dependencia en retirada" |
| `DEP-02` | `MINOR` | Dependencia nueva ausente del radar | "Dependencia no registrada en el radar" |

**Algoritmo `DEP-01`:**

```text
1. Leer tech-radar.json → entradas con estado RETIRAR
2. Leer package.json → dependencies + devDependencies
3. Para cada dependencia con estado RETIRAR:
     → Hallazgo BLOCKER con sugerencia = reemplazo indicado en la entrada
```

**Algoritmo `DEP-02`:**

```text
1. Leer tech-radar.json → conjunto de nombres conocidos
2. Leer package.json
3. Para cada dependencia no presente en el radar:
     → Hallazgo MINOR (solo si el archivo fue modificado en el rango auditado)
```

`DEP-02` es `MINOR` y no bloquea: obliga a registrar la decisión, no a prohibir la dependencia.

## 7. Algoritmos de detección

### 7.1 Resolución de imports

```text
1. Extraer especificador: from '...' | import('...') | require('...')
2. Si es bare specifier (no empieza por . o /):
     → clasificar como dependencia externa; aplicar FR-04 si corresponde
3. Si es relativo:
     → resolver contra el directorio del archivo
     → normalizar a ruta POSIX relativa a la raíz
     → si contiene '..' que sale de src/ → FR-06
4. Determinar capa destino por prefijo:
     src/frontend → frontend | src/backend → backend | src/mcp-bridges → mcp | contracts → contracts
5. Verificar arista en el grafo permitido → FR-05
6. Verificar reglas específicas de dirección → FR-02/03
```

**No** se resuelven `node_modules` ni alias de TypeScript en el MVP: los alias se documentan y se validan
como texto (`@contracts/...` → `contracts/...`).

### 7.2 Detección de dinero flotante (`NUM-01`)

```text
Para cada declaración de propiedad o parámetro:
  nombre = identificador
  si /(precio|monto|importe|costo|saldo|total|subtotal|iva|descuento|tarifa)/i.test(nombre)
     y tipo ∈ {number, float, double, Number}
     y no termina en 'Centavos' ni en 'Decimal'
  → Hallazgo BLOCKER
```

Se excluyen: `precioIndice` (índice, no dinero), `totalElementos` (conteo), y cualquier nombre que termine
en `Count`, `Indice`, `Porcentaje` (con excepción documentada).

### 7.3 Detección de CRS (`GEO-01`)

```text
Para cada objeto literal o interfaz:
  si tiene (lat|lng|latitud|longitud|geometry|geometria|coordenadas)
     y NO tiene (srid|epsg|crs)
  → Hallazgo BLOCKER
```

### 7.4 Validación en el borde (`CT-02`)

```text
Para cada archivo en src/backend/api/:
  si referencia req.body | request.body | req.query | req.params
     y no contiene <Schema>.parse( | <Schema>.safeParse(
  → Hallazgo MAJOR
```

## 8. Supresiones controladas

Un hallazgo puede suprimirse solo con un comentario en la línea anterior o en la misma línea:

```ts
// orquestador-ignore FR-08: import profundo requerido por el bundler, ver ADR-0006
import { x } from '../../../contracts/project.contract';
```

Reglas de la supresión:

- Debe indicar el `reglaId` exacto y una razón de al menos 15 caracteres.
- Sin razón válida ⇒ `SYS-03` (`MAJOR`).
- Una supresión no puede aplicarse a `SEC-01`, `SEC-02`, `SEC-03` ni `CT-04` (no suprimibles).
- El reporte incluye las supresiones aplicadas en `reglasEvaluadas`/metadatos.

## 9. Clasificación del resultado

```text
si blockers > 0            → RECHAZADA
si no, si majors > 0       → RECHAZADA
si no, si minors > 0       → APROBADA (con observaciones)
si no                      → APROBADA
si el motor falla          → ERROR
```

La transición de etapa exige `APROBADA` y `sha` verificado.

## 10. Ejemplo de reporte

```json
{
  "id": "3f1c2a9e-7b4d-4a51-9c0e-2d6f8b1a4c77",
  "proyectoId": "0a9b8c7d-6e5f-4a3b-8c2d-1e0f9a8b7c6d",
  "sha": "9c1f0a2b3d4e5f60718293a4b5c6d7e8f9012345",
  "estado": "RECHAZADA",
  "resumen": { "total": 2, "blockers": 1, "majors": 1, "minors": 0, "infos": 0 },
  "hallazgos": [
    {
      "id": "h-001",
      "reglaId": "FR-02",
      "severidad": "BLOCKER",
      "archivo": "src/frontend/services/project.service.ts",
      "linea": 14,
      "columna": 1,
      "mensaje": "Frontend importa backend: src/backend/db/client",
      "evidencia": "import { db } from '../../backend/db/client';",
      "sugerencia": "Usar el endpoint /api/projects tipado con ProyectoOrquestador"
    },
    {
      "id": "h-002",
      "reglaId": "CT-02",
      "severidad": "MAJOR",
      "archivo": "src/backend/api/projects.routes.ts",
      "linea": 22,
      "columna": 3,
      "mensaje": "Entrada no validada en el borde: req.body sin schema.parse",
      "evidencia": "const data = req.body;",
      "sugerencia": "CrearProyectoInputSchema.parse(req.body)"
    }
  ],
  "reglasEvaluadas": ["FR-01", "FR-02", "CT-02", "NUM-01", "GEO-01"],
  "archivosAnalizados": 128,
  "duracionMs": 342,
  "reportHash": "b1946ac92492d2347c6235b4d2611184a1c0e2f5d3b6a7c8e9f0123456789abc",
  "generadoEn": "2026-12-03T10:15:00.000Z"
}
```

## 11. Matriz de pruebas del motor

| Caso | Fixture | Resultado esperado |
| --- | --- | --- |
| Proyecto limpio | `fixtures/clean-project` | `APROBADA`, 0 hallazgos |
| Frontend importa backend | `fixtures/fr02-violation` | 1 `FR-02` BLOCKER |
| DTO inline en frontend | `fixtures/fr01-violation` | 1 `FR-01` BLOCKER |
| Precio como `number` | `fixtures/num01-violation` | 1 `NUM-01` BLOCKER |
| Entidad sin CRS | `fixtures/geo01-violation` | 1 `GEO-01` BLOCKER |
| Body sin validar | `fixtures/ct02-violation` | 1 `CT-02` MAJOR |
| Token commiteado | `fixtures/sec01-violation` | 1 `SEC-01` BLOCKER |
| Supresión válida | `fixtures/suppression-ok` | 0 hallazgos, supresión registrada |
| Supresión sin razón | `fixtures/suppression-bad` | 1 `SYS-03` MAJOR |
| Archivo > 512 KB | `fixtures/large-file` | 1 `SYS-01` INFO |
| Doble ejecución | cualquiera | `reportHash` idéntico |
| Ruta con `..` | `fixtures/traversal` | error de confinamiento |
| Dependencia en `RETIRAR` | `fixtures/dep01-violation` | 1 `DEP-01` BLOCKER |
| Dependencia fuera del radar | `fixtures/dep02-violation` | 1 `DEP-02` MINOR |
| Radar ausente con `DEP` activas | `fixtures/no-radar` | 1 `SYS-04` MAJOR |
| Stack no soportado | `fixtures/unsupported-stack` | 1 `SYS-05` INFO |

## 12. Presupuesto de recursos

| Métrica | Límite | Acción al exceder |
| --- | --- | --- |
| Tiempo total | 5 s / 1 000 archivos | Reportar `duracionMs` y advertir |
| Memoria | 256 MB | Escaneo en streaming, sin AST completo |
| Tamaño de reporte | 1 MB | Truncar `evidencia` y paginar |
| Hallazgos por regla | 500 | Agrupar el resto como `INFO` agregado |

## 13. Enlaces

- Contratos: [`06-contratos.md`](06-contratos.md)
- Reglas constitucionales: [`../agents.md`](../agents.md)
- API: [`10-api-rest.md`](10-api-rest.md)
- MCP: [`08-mcp-interoperabilidad.md`](08-mcp-interoperabilidad.md)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
