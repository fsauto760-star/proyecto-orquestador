# 06 — Especificación de Contratos

| Campo | Valor |
| --- | --- |
| Documento | `docs/06-contratos.md` |
| Deriva de | Blueprint §3, §6.1, §7 |
| Estado | Aprobado — base para Etapa 1A |
| Audiencia | Dupla, agentes de IA |

---

## 1. Principio

`contracts/` es la **única fuente de verdad** de las estructuras que cruzan una frontera. Un contrato no es
documentación: es código ejecutable que valida y un tipo que compila. Si el contrato y el código discrepan,
el código está mal.

```mermaid
flowchart LR
    CT["contracts/*.contract.ts"] -->|tipo| FE["frontend"]
    CT -->|tipo + Zod| BE["backend"]
    CT -->|tipo + Zod| MCP["mcp-bridges"]
    CT -->|JSON Schema| DOC["docs / OpenAPI"]
    CT -->|fixtures| TST["tests"]
```

## 2. Anatomía de un contrato

Todo contrato sigue esta forma:

```ts
import { z } from 'zod';

export const CONTRACT_VERSION = '1.0.0' as const;

export const EntidadSchema = z.object({
  id: z.string().uuid(),
  nombre: z.string().min(1).max(120),
});

export type Entidad = z.infer<typeof EntidadSchema>;
```

Reglas:

| Regla | Detalle |
| --- | --- |
| `CT-01` | Tipo y esquema en el mismo archivo, mismo nombre base |
| `CT-02` | El consumidor valida en el borde con el esquema |
| `CT-03` | El objeto recibido se trata como `Readonly` |
| `CT-04` | Sin `any`; uniones discriminadas para lo dinámico |
| `CT-05` | `contractVersion` semver por archivo |
| `CT-06` | `undefined` ≠ `null`, semántica declarada |
| `CT-07` | Nombres de campo estables; renombrar exige `major` |
| `CT-08` | Extensiones V2 declaradas, no implementadas |

## 3. `project.contract.ts`

### 3.1 Enumeraciones

```ts
export const EtapaProyectoSchema = z.enum([
  'ETAPA_1A',
  'ETAPA_1B',
  'MVP_CERRADO',
  'ICEBOX_V2',
]);
export type EtapaProyecto = z.infer<typeof EtapaProyectoSchema>;

export const CapaSchema = z.enum(['frontend', 'backend', 'mcp-bridges']);
export type Capa = z.infer<typeof CapaSchema>;
```

`ICEBOX_V2` es un estado terminal de clasificación: un proyecto puede marcarse como ideado para V2, pero no
se opera en el MVP.

### 3.2 Regla de frontera

```ts
export const ReglaFronteraSchema = z.object({
  id: z.string().regex(/^FR-\d{2}$/),
  capaOrigen: CapaSchema,
  rutasProhibidas: z.array(z.string().min(1)).min(1),
  descripcion: z.string().min(10).max(280),
  activa: z.boolean().default(true),
});
export type ReglaFrontera = z.infer<typeof ReglaFronteraSchema>;
```

### 3.3 Prompt Padre

```ts
export const CriterioAceptacionSchema = z.object({
  id: z.string().regex(/^CA-\d{2}$/),
  descripcion: z.string().min(10),
  verificable: z.boolean(),
  evidenciaEsperada: z.string().min(5),
});

export const PromptPadreSchema = z.object({
  version: z.number().int().positive(),
  contenido: z.string().min(50).max(50_000),
  criterios: z.array(CriterioAceptacionSchema).min(1),
  autor: z.string().min(2),
  creadoEn: z.string().datetime(),
});
export type PromptPadre = z.infer<typeof PromptPadreSchema>;
```

**Invariantes:**

- `version` es monótona creciente y no se reutiliza.
- `contenido` no puede estar vacío ni ser solo espacios (refinamiento `.trim().min(50)`).
- Todo criterio debe ser verificable; un criterio no verificable es un deseo, no un requisito.

### 3.4 Proyecto

```ts
export const ProyectoOrquestadorSchema = z.object({
  id: z.string().uuid(),
  nombre: z.string().min(3).max(120),
  repositorioUrl: z.string().url().startsWith('https://github.com/'),
  ramaActiva: z.string().min(1).default('develop'),
  ultimoShaValidado: z.string().regex(/^[0-9a-f]{40}$/).nullable(),
  promptPadre: PromptPadreSchema,
  etapaActual: EtapaProyectoSchema,
  reglasFrontera: z.array(ReglaFronteraSchema).min(1),
  creadoEn: z.string().datetime(),
  actualizadoEn: z.string().datetime(),
});
export type ProyectoOrquestador = z.infer<typeof ProyectoOrquestadorSchema>;
```

**Invariantes:**

- `ultimoShaValidado` es `null` hasta la primera auditoría aprobada.
- `ramaActiva` por defecto `develop`; `main` solo se usa para cierre de hito.
- Un proyecto en `ETAPA_1B` debe tener al menos una auditoría aprobada.

### 3.5 Entradas de API

```ts
export const CrearProyectoInputSchema = z.object({
  nombre: z.string().min(3).max(120),
  repositorioUrl: z.string().url(),
  promptPadreContenido: z.string().min(50),
  criterios: z.array(CriterioAceptacionSchema).min(1),
});

export const ActualizarPromptInputSchema = z.object({
  contenido: z.string().min(50),
  criterios: z.array(CriterioAceptacionSchema).min(1),
  expectedVersion: z.number().int().positive(),
});
```

`expectedVersion` implementa control de concurrencia optimista: si no coincide con la versión actual, la API
responde `409 CONFLICT`.

## 4. `audit.contract.ts`

### 4.1 Severidad y estados

```ts
export const SeveridadSchema = z.enum(['BLOCKER', 'MAJOR', 'MINOR', 'INFO']);
export type Severidad = z.infer<typeof SeveridadSchema>;

export const EstadoAuditoriaSchema = z.enum(['PENDIENTE', 'APROBADA', 'RECHAZADA', 'ERROR']);
export type EstadoAuditoria = z.infer<typeof EstadoAuditoriaSchema>;
```

### 4.2 Fuente auditada

```ts
export const FuenteLocalSchema = z.object({
  tipo: z.literal('local'),
  rutaRaiz: z.string().min(1),
});

export const FuenteGitHubSchema = z.object({
  tipo: z.literal('github'),
  owner: z.string().min(1),
  repo: z.string().min(1),
  ref: z.string().min(1),
  shaEsperado: z.string().regex(/^[0-9a-f]{40}$/),
});

export const FuenteCodigoSchema = z.discriminatedUnion('tipo', [
  FuenteLocalSchema,
  FuenteGitHubSchema,
]);
export type FuenteCodigo = z.infer<typeof FuenteCodigoSchema>;
```

### 4.3 Hallazgo

```ts
export const HallazgoSchema = z.object({
  id: z.string(),
  reglaId: z.string().regex(/^[A-Z]{2,4}-\d{2}$/),
  severidad: SeveridadSchema,
  archivo: z.string().min(1),
  linea: z.number().int().positive().nullable(),
  columna: z.number().int().positive().nullable(),
  mensaje: z.string().min(10).max(500),
  evidencia: z.string().max(2000).nullable(),
  sugerencia: z.string().max(500).nullable(),
});
export type Hallazgo = z.infer<typeof HallazgoSchema>;
```

`linea` y `columna` son `null` cuando el hallazgo es de archivo completo (por ejemplo, un contrato
faltante).

### 4.4 Entrada y reporte

```ts
export const AuditInputSchema = z.object({
  proyectoId: z.string().uuid(),
  fuente: FuenteCodigoSchema,
  reglasActivas: z.array(z.string()).optional(),
  limiteArchivos: z.number().int().positive().max(10_000).default(5_000),
});
export type AuditInput = z.infer<typeof AuditInputSchema>;

export const AuditResumenSchema = z.object({
  total: z.number().int().nonnegative(),
  blockers: z.number().int().nonnegative(),
  majors: z.number().int().nonnegative(),
  minors: z.number().int().nonnegative(),
  infos: z.number().int().nonnegative(),
});

export const AuditReportSchema = z.object({
  id: z.string().uuid(),
  proyectoId: z.string().uuid(),
  sha: z.string().regex(/^[0-9a-f]{40}$/).nullable(),
  estado: EstadoAuditoriaSchema,
  resumen: AuditResumenSchema,
  hallazgos: z.array(HallazgoSchema),
  reglasEvaluadas: z.array(z.string()),
  archivosAnalizados: z.number().int().nonnegative(),
  duracionMs: z.number().int().nonnegative(),
  reportHash: z.string().regex(/^[0-9a-f]{64}$/),
  generadoEn: z.string().datetime(),
});
export type AuditReport = z.infer<typeof AuditReportSchema>;
```

**Invariantes:**

- `resumen.total` = suma de severidades = `hallazgos.length`.
- `estado = APROBADA` ⇔ `blockers = 0 ∧ majors = 0`.
- `reportHash` es SHA-256 del reporte serializado de forma canónica (claves ordenadas, sin `reportHash`).
- `sha` es obligatorio si la fuente es `github`; `null` si es local.

### 4.5 Regla de auditoría (interfaz interna)

```ts
export interface AuditRule {
  id: string;
  descripcion: string;
  severidadPorDefecto: Severidad;
  aplicaA: Capa[];
  evaluar(contexto: AuditContext): Hallazgo[];
}
```

`AuditContext` contiene el árbol de archivos, el grafo de imports y las reglas de frontera del proyecto.
Ninguna regla hace I/O: recibe todo lo necesario ya cargado.

## 5. `extensions.contract.ts` (V2, solo tipos)

Estas interfaces se declaran y se prueban como tipos en el MVP. **No** se implementan.

### 5.1 Dinero exacto

```ts
export const MonedaSchema = z.enum(['COP', 'USD', 'EUR']);
export type Moneda = z.infer<typeof MonedaSchema>;

/** Importe en unidades mínimas (centavos). Nunca float. */
export const MoneySchema = z.object({
  centavos: z.bigint(),
  moneda: MonedaSchema,
});
export type Money = z.infer<typeof MoneySchema>;
```

Regla `NUM-01`: un campo monetario se nombra `*Centavos` o `*Decimal` y nunca es `number` flotante.

### 5.2 Referencia espacial

```ts
export const SpatialRefSchema = z.object({
  srid: z.number().int().positive(),
  epsg: z.string().regex(/^EPSG:\d{4,6}$/),
  tipo: z.enum(['geografico', 'proyectado']),
  unidad: z.enum(['grado', 'metro']),
});
export type SpatialRef = z.infer<typeof SpatialRefSchema>;
```

Invariante `GEO-01`: `srid` y `epsg` deben referirse al mismo sistema (validación cruzada en refinamiento).

### 5.3 Entidad geoespacial

```ts
export const EntidadGeoespacialSchema = z.object({
  id: z.string().uuid(),
  geometria: z.unknown(), // GeoJSON validado en V2 con esquema dedicado
  crs: SpatialRefSchema,
  validaTopologia: z.boolean().default(false),
});
```

### 5.4 Skill generada

```ts
export const SkillSpecSchema = z.object({
  nombre: z.string().regex(/^[a-z0-9-]+$/),
  descripcion: z.string().min(20).max(1024),
  objetivo: z.string().min(20),
  reglasObligatorias: z.array(z.string()).min(1),
  checklistEntrega: z.array(z.string()).min(1),
  perfil: z.enum(['matematica', 'fisica', 'geomatica', 'teorica', 'hardware', 'mcp']).optional(),
});
```

### 5.5 Asiento contable

```ts
export const AsientoContableSchema = z.object({
  id: z.string().uuid(),
  hitoId: z.string().uuid(),
  debeCentavos: z.bigint(),
  haberCentavos: z.bigint(),
  moneda: MonedaSchema,
  concepto: z.string().min(5),
  fecha: z.string().datetime(),
});
```

Invariante de doble partida: `debeCentavos === haberCentavos` (refinamiento).

### 5.6 Presupuesto de hardware

```ts
export const HardwareBudgetSchema = z.object({
  ramMaxMb: z.number().int().positive(),
  tiempoMaxMs: z.number().int().positive(),
  archivosMax: z.number().int().positive(),
});
```

## 6. `feedback.contract.ts`

Contrato del sistema de retroalimentación y adaptación tecnológica (`docs/20`). Es **MVP**: se implementa
junto con las tablas y la API, no se difiere a V2.

### 6.1 Señal

```ts
export const TipoSenalSchema = z.enum([
  'FALLO_AUDITORIA',
  'FRICCION_USUARIO',
  'OBSOLESCENCIA',
  'VULNERABILIDAD',
  'NUEVA_TECNOLOGIA',
  'CAMBIO_NORMATIVO',
  'CAMBIO_PROVEEDOR',
]);

export const AmbitoSchema = z.enum(['HERRAMIENTA', 'PROYECTO_AUDITADO']);

export const ImpactoSchema = z.enum([
  'CONTRATO', 'REGLA', 'STACK', 'DATOS', 'UI', 'PROCESO', 'SEGURIDAD',
]);

export const UrgenciaSchema = z.enum(['CRITICA', 'ALTA', 'NORMAL', 'BAJA']);

export const FeedbackSignalSchema = z.object({
  id: z.string().uuid(),
  tipo: TipoSenalSchema,
  ambito: AmbitoSchema,
  impacto: ImpactoSchema,
  urgencia: UrgenciaSchema,
  titulo: z.string().min(10).max(160),
  descripcion: z.string().min(20).max(4000),
  evidencia: z.string().min(5).max(2000),
  reglaId: z.string().regex(/^[A-Z]{2,4}-\d{2}$/).nullable(),
  estado: z.enum(['NUEVA', 'EN_TRIAJE', 'ACEPTADA', 'DUPLICADA', 'DESCARTADA', 'CERRADA']),
  creadoEn: z.string().datetime(),
});
export type FeedbackSignal = z.infer<typeof FeedbackSignalSchema>;
```

**Invariantes:** `reglaId` es obligatorio si `tipo = FALLO_AUDITORIA`; `evidencia` nunca es un enlace vacío;
una señal `DESCARTADA` exige motivo en `descripcion`.

### 6.2 Radar

```ts
export const RadarEstadoSchema = z.enum([
  'ADOPTAR', 'PROBAR', 'EVALUAR', 'MANTENER', 'RETIRAR',
]);

export const TechRadarEntrySchema = z.object({
  id: z.string().uuid(),
  nombre: z.string().min(1).max(120),
  versionObjetivo: z.string().min(1).max(40),
  estado: RadarEstadoSchema,
  ambito: AmbitoSchema,
  categoria: z.string().min(2).max(60),
  desde: z.string().date(),
  evidencia: z.string().min(5),
  scoreBp: z.number().int().min(0).max(10_000).nullable(),
});
export type TechRadarEntry = z.infer<typeof TechRadarEntrySchema>;

export const TechRadarSnapshotSchema = z.object({
  version: z.string().regex(/^\d{4}\.\d{2}$/),
  actualizadoEn: z.string().date(),
  entradas: z.array(TechRadarEntrySchema),
});
export type TechRadarSnapshot = z.infer<typeof TechRadarSnapshotSchema>;
```

**Invariantes:** `scoreBp` es entero en puntos base (0–10 000), nunca `float`; `version` tiene formato
`YYYY.MM`; no puede haber dos entradas con el mismo `(nombre, ambito)`.

### 6.3 Decisión de adaptación

```ts
export const AdaptationDecisionSchema = z.object({
  id: z.string().uuid(),
  signalIds: z.array(z.string().uuid()).min(1),
  radarEntryId: z.string().uuid(),
  estado: z.enum([
    'PROPUESTA', 'APROBADA', 'EN_CURSO', 'VERIFICADA', 'RECHAZADA', 'REVERTIDA',
  ]),
  alcance: ImpactoSchema,
  plan: z.string().min(20),
  rollback: z.string().min(20),
  ventanaObservacionDias: z.number().int().min(7).max(90),
  owner: z.string().min(2).max(120),
  evidencia: z.string().min(5),
  creadoEn: z.string().datetime(),
});
export type AdaptationDecision = z.infer<typeof AdaptationDecisionSchema>;
```

**Invariantes:** `plan` y `rollback` no pueden ser genéricos ("ver luego"); `ventanaObservacionDias ≥ 7`
siempre, `≥ 14` si el estado es `ADOPTAR`; una decisión `VERIFICADA` exige `evidencia` con enlace al reporte
de auditoría.

### 6.4 Entradas de API

```ts
export const CrearSenalInputSchema = FeedbackSignalSchema.omit({
  id: true,
  estado: true,
  creadoEn: true,
});

export const TriarSenalInputSchema = z.object({
  estado: z.enum(['ACEPTADA', 'DUPLICADA', 'DESCARTADA']),
  motivo: z.string().min(10).max(500),
  owner: z.string().min(2).max(120),
});

export const CrearDecisionInputSchema = AdaptationDecisionSchema.omit({
  id: true,
  creadoEn: true,
  estado: true,
});
```

## 7. Taxonomía de errores

| Código | HTTP | Causa | Recuperable |
| --- | --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Payload no cumple el esquema | Sí |
| `NOT_FOUND` | 404 | Proyecto/auditoría inexistente | No |
| `CONFLICT` | 409 | `expectedVersion` desactualizada | Sí |
| `SHA_MISMATCH` | 409 | SHA remoto ≠ esperado | Sí |
| `CONTRACT_INVALID` | 422 | Contrato semánticamente inválido | No |
| `UPSTREAM_UNAVAILABLE` | 502 | GitHub/BD no responde | Sí |
| `LIMIT_EXCEEDED` | 413 | Entrada supera límite | No |
| `INTERNAL` | 500 | Error no clasificado | No |

```ts
export const ErrorApiSchema = z.object({
  code: z.enum([
    'VALIDATION_ERROR', 'NOT_FOUND', 'CONFLICT', 'SHA_MISMATCH',
    'CONTRACT_INVALID', 'UPSTREAM_UNAVAILABLE', 'LIMIT_EXCEEDED', 'INTERNAL',
  ]),
  message: z.string(),
  details: z.record(z.unknown()).optional(),
});
```

## 8. Versionado y compatibilidad

| Cambio | Incremento | Ejemplo |
| --- | --- | --- |
| Campo nuevo obligatorio | `major` | `Proyecto.owner` requerido |
| Campo nuevo opcional | `minor` | `Proyecto.descripcion?` |
| Nuevo valor en enum | `minor` (consumidor tolerante) | `EtapaProyecto += 'PAUSADO'` |
| Renombrar campo | `major` | `nombre` → `titulo` |
| Quitar campo | `major` | — |
| Cambiar validación más estricta | `major` | `min(3)` → `min(5)` |
| Comentario o descripción | `patch` | — |

**Regla del consumidor:** el frontend declara `CONTRACT_VERSION` esperada; si el backend responde una
versión `major` distinta, la UI muestra un aviso de incompatibilidad en lugar de fallar silenciosamente.

## 9. Pruebas obligatorias por contrato

| Caso | Esperado |
| --- | --- |
| Objeto válido mínimo | `safeParse` exitoso |
| Campo obligatorio ausente | error con `path` correcto |
| Enum con valor inválido | error |
| String demasiado corto/largo | error |
| UUID malformado | error |
| SHA con longitud incorrecta | error |
| `expectedVersion` negativo | error |
| Unión discriminada con `tipo` desconocido | error |
| `Money` con `number` en vez de `bigint` | error |
| `SpatialRef` con `srid`/`epsg` incoherentes | error |
| `AsientoContable` descuadrado | error |
| Señal `FALLO_AUDITORIA` sin `reglaId` | error |
| Señal sin `evidencia` | error |
| Radar con `scoreBp` decimal | error |
| Radar con `(nombre, ambito)` duplicado | error |
| Decisión sin `rollback` | error |
| Decisión `ADOPTAR` con ventana < 14 días | error |

Cada caso vive en `tests/contracts/<dominio>.spec.ts`.

## 10. Puntos de extensión y su costo

| Extensión | Cambio en contrato | Cambio en núcleo |
| --- | --- | --- |
| Nueva regla de auditoría | Ninguno (solo `AuditRule`) | Registrar en `rules/index.ts` |
| Nueva fuente de código | Añadir variante a `FuenteCodigo` | Nueva implementación de `CodeSource` |
| Skills V2 | `SkillSpec` ya existe | Nuevo servicio aislado |
| Contabilidad V2 | `Money`, `AsientoContable` ya existen | Nuevo módulo aislado |
| Geometría V2 | `SpatialRef`, `EntidadGeoespacial` ya existen | Servicio Python/MCP |
| Nuevo *rule pack* | Ninguno (interfaz `AuditRule`) | Registrar pack por lenguaje |

Ninguna extensión obliga a reescribir `project.contract.ts` ni `audit.contract.ts` en su forma actual.

## 11. Enlaces

- Reglas de contrato: [`../agents.md`](../agents.md) §3
- Motor de auditoría: [`07-motor-auditoria.md`](07-motor-auditoria.md)
- API: [`10-api-rest.md`](10-api-rest.md)
- Retroalimentación: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Ejemplo de contrato: [`ejemplos/project.contract.example.md`](ejemplos/project.contract.example.md)
