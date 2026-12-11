# Ejemplo — `contracts/project.contract.ts`

Contrato completo de proyecto. Se materializa en la Etapa 1A (tarea T1A-04) y se prueba en T1A-05.

```ts
import { z } from 'zod';

export const CONTRACT_VERSION = '1.0.0' as const;

/* ─────────────────────────────────────────────────────────────
 * Etapas y capas
 * ───────────────────────────────────────────────────────────── */

export const EtapaProyectoSchema = z.enum([
  'ETAPA_1A',
  'ETAPA_1B',
  'MVP_CERRADO',
  'ICEBOX_V2',
]);
export type EtapaProyecto = z.infer<typeof EtapaProyectoSchema>;

export const CapaSchema = z.enum(['frontend', 'backend', 'mcp-bridges']);
export type Capa = z.infer<typeof CapaSchema>;

/* ─────────────────────────────────────────────────────────────
 * Reglas de frontera
 * ───────────────────────────────────────────────────────────── */

export const ReglaFronteraSchema = z.object({
  id: z.string().regex(/^FR-\d{2}$/),
  capaOrigen: CapaSchema,
  rutasProhibidas: z.array(z.string().min(1)).min(1),
  descripcion: z.string().min(10).max(280),
  activa: z.boolean().default(true),
});
export type ReglaFrontera = z.infer<typeof ReglaFronteraSchema>;

/* ─────────────────────────────────────────────────────────────
 * Prompt Padre
 * ───────────────────────────────────────────────────────────── */

export const CriterioAceptacionSchema = z.object({
  id: z.string().regex(/^CA-\d{2}$/),
  descripcion: z.string().min(10).max(500),
  verificable: z.boolean(),
  evidenciaEsperada: z.string().min(5).max(300),
});
export type CriterioAceptacion = z.infer<typeof CriterioAceptacionSchema>;

export const PromptPadreSchema = z.object({
  version: z.number().int().positive(),
  contenido: z.string().trim().min(50).max(50_000),
  criterios: z.array(CriterioAceptacionSchema).min(1),
  autor: z.string().min(2).max(120),
  creadoEn: z.string().datetime(),
});
export type PromptPadre = z.infer<typeof PromptPadreSchema>;

/* ─────────────────────────────────────────────────────────────
 * Proyecto
 * ───────────────────────────────────────────────────────────── */

export const ProyectoOrquestadorSchema = z.object({
  id: z.string().uuid(),
  nombre: z.string().min(3).max(120),
  repositorioUrl: z.string().url().startsWith('https://github.com/'),
  ramaActiva: z.string().min(1).max(120).default('develop'),
  ultimoShaValidado: z
    .string()
    .regex(/^[0-9a-f]{40}$/)
    .nullable(),
  promptPadre: PromptPadreSchema,
  etapaActual: EtapaProyectoSchema,
  reglasFrontera: z.array(ReglaFronteraSchema).min(1),
  creadoEn: z.string().datetime(),
  actualizadoEn: z.string().datetime(),
});
export type ProyectoOrquestador = z.infer<typeof ProyectoOrquestadorSchema>;

/* ─────────────────────────────────────────────────────────────
 * Entradas de API
 * ───────────────────────────────────────────────────────────── */

export const CrearProyectoInputSchema = z
  .object({
    nombre: z.string().min(3).max(120),
    repositorioUrl: z.string().url().startsWith('https://github.com/'),
    promptPadreContenido: z.string().trim().min(50).max(50_000),
    criterios: z.array(CriterioAceptacionSchema).min(1),
  })
  .strict();
export type CrearProyectoInput = z.infer<typeof CrearProyectoInputSchema>;

export const ActualizarPromptInputSchema = z
  .object({
    contenido: z.string().trim().min(50).max(50_000),
    criterios: z.array(CriterioAceptacionSchema).min(1),
    expectedVersion: z.number().int().positive(),
  })
  .strict();
export type ActualizarPromptInput = z.infer<typeof ActualizarPromptInputSchema>;

/* ─────────────────────────────────────────────────────────────
 * Invariantes de negocio (documentadas, probadas en tests)
 * ─────────────────────────────────────────────────────────────
 * 1. `ultimoShaValidado` es null hasta la primera auditoría aprobada.
 * 2. Un proyecto en ETAPA_1B tiene al menos una auditoría aprobada.
 * 3. `promptPadre.version` es monótona creciente.
 * 4. `ramaActiva` por defecto es `develop`.
 * 5. Todo criterio debe ser verificable para considerarse completo.
 */
```

## Notas de implementación

| Punto | Decisión |
| --- | --- |
| `.strict()` en inputs | Rechaza campos extra y detecta clientes desalineados |
| `trim().min(50)` | Evita prompts de solo espacios |
| `startsWith('https://github.com/')` | Restringe el MVP a GitHub |
| `z.string().uuid()` | Zod 3.22+; no usar `z.string().uuid` con prefijo `z.uuid()` |
| `default('develop')` | Se aplica al parsear, no al tipar |
