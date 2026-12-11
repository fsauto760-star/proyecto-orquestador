# Ejemplo — `contracts/audit.contract.ts`

Contrato completo de auditoría. Se materializa en la Etapa 1A (T1A-04) y se prueba en T1A-05.

```ts
import { z } from 'zod';
import { CapaSchema } from './project.contract';

export const CONTRACT_VERSION = '1.0.0' as const;

/* ─────────────────────────────────────────────────────────────
 * Severidad y estado
 * ───────────────────────────────────────────────────────────── */

export const SeveridadSchema = z.enum(['BLOCKER', 'MAJOR', 'MINOR', 'INFO']);
export type Severidad = z.infer<typeof SeveridadSchema>;

export const EstadoAuditoriaSchema = z.enum([
  'PENDIENTE',
  'APROBADA',
  'RECHAZADA',
  'ERROR',
]);
export type EstadoAuditoria = z.infer<typeof EstadoAuditoriaSchema>;

/* ─────────────────────────────────────────────────────────────
 * Fuente del código auditado
 * ───────────────────────────────────────────────────────────── */

export const FuenteLocalSchema = z.object({
  tipo: z.literal('local'),
  rutaRaiz: z.string().min(1),
});

export const FuenteGitHubSchema = z.object({
  tipo: z.literal('github'),
  owner: z.string().min(1).max(100),
  repo: z.string().min(1).max(100),
  ref: z.string().min(1).max(255),
  shaEsperado: z.string().regex(/^[0-9a-f]{40}$/),
});

export const FuenteCodigoSchema = z.discriminatedUnion('tipo', [
  FuenteLocalSchema,
  FuenteGitHubSchema,
]);
export type FuenteCodigo = z.infer<typeof FuenteCodigoSchema>;

/* ─────────────────────────────────────────────────────────────
 * Hallazgo
 * ───────────────────────────────────────────────────────────── */

export const HallazgoSchema = z.object({
  id: z.string().min(1),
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

/* ─────────────────────────────────────────────────────────────
 * Entrada y reporte
 * ───────────────────────────────────────────────────────────── */

export const AuditInputSchema = z
  .object({
    proyectoId: z.string().uuid(),
    fuente: FuenteCodigoSchema,
    reglasActivas: z.array(z.string()).optional(),
    limiteArchivos: z.number().int().positive().max(10_000).default(5_000),
  })
  .strict();
export type AuditInput = z.infer<typeof AuditInputSchema>;

export const AuditResumenSchema = z.object({
  total: z.number().int().nonnegative(),
  blockers: z.number().int().nonnegative(),
  majors: z.number().int().nonnegative(),
  minors: z.number().int().nonnegative(),
  infos: z.number().int().nonnegative(),
});
export type AuditResumen = z.infer<typeof AuditResumenSchema>;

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

/* ─────────────────────────────────────────────────────────────
 * Interfaz interna de regla
 * ───────────────────────────────────────────────────────────── */

export interface AuditContext {
  raiz: string;
  archivos: Array<{ ruta: string; contenido: string }>;
  grafo: Map<string, string[]>;
  reglasFrontera: Array<{ id: string; capaOrigen: string; rutasProhibidas: string[] }>;
}

export interface AuditRule {
  id: string;
  descripcion: string;
  severidadPorDefecto: Severidad;
  aplicaA: Array<z.infer<typeof CapaSchema>>;
  evaluar(contexto: AuditContext): Hallazgo[];
}

/* ─────────────────────────────────────────────────────────────
 * Errores de API
 * ───────────────────────────────────────────────────────────── */

export const ErrorApiSchema = z.object({
  code: z.enum([
    'VALIDATION_ERROR',
    'NOT_FOUND',
    'CONFLICT',
    'SHA_MISMATCH',
    'CONTRACT_INVALID',
    'UPSTREAM_UNAVAILABLE',
    'LIMIT_EXCEEDED',
    'INTERNAL',
  ]),
  message: z.string(),
  details: z.record(z.unknown()).optional(),
});
export type ErrorApi = z.infer<typeof ErrorApiSchema>;

/* ─────────────────────────────────────────────────────────────
 * Invariantes (probadas en tests/contracts/audit.spec.ts)
 * ─────────────────────────────────────────────────────────────
 * 1. resumen.total === hallazgos.length
 * 2. resumen.total === blockers + majors + minors + infos
 * 3. estado === 'APROBADA' ⇔ blockers === 0 ∧ majors === 0
 * 4. reportHash === sha256(serialización canónica sin reportHash)
 * 5. fuente.tipo === 'github' ⇒ sha !== null
 */
```

## Notas de implementación

| Punto | Decisión |
| --- | --- |
| Unión discriminada | Permite `switch (fuente.tipo)` con exhaustividad |
| `linea`/`columna` null | Hallazgos de archivo completo |
| `AuditRule.evaluar` | Función pura, sin I/O |
| `reportHash` | SHA-256 de JSON con claves ordenadas |
| `z.record(z.unknown())` | `details` libre pero serializable |
