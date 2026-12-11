# ADR-0002 — TypeScript + Zod para contratos

- **Estado:** Aceptado
- **Fecha:** 2026-12-03
- **Decisores:** Rol A, Rol B

## Contexto

TypeScript valida en compilación, pero desaparece en ejecución. Un JSON malformado que llega por HTTP o por
MCP no es detectado por el compilador. El MVP necesita una única definición que sirva como tipo estático y
como validador de runtime, sin mantener dos fuentes.

## Decisión

Cada contrato exporta un esquema Zod y deriva el tipo con `z.infer`. El consumidor valida en el borde con
`schema.parse` o `schema.safeParse`. El esquema es la definición; el tipo es una consecuencia.

```ts
export const ProyectoOrquestadorSchema = z.object({ /* ... */ });
export type ProyectoOrquestador = z.infer<typeof ProyectoOrquestadorSchema>;
```

## Alternativas consideradas

| Alternativa | Por qué se rechazó |
| --- | --- |
| Solo interfaces TypeScript | Sin validación en runtime |
| io-ts | API menos ergonómica, ecosistema menor |
| Yup | Tipado más débil para inferencia |
| JSON Schema + generador | Dos artefactos que sincronizar |
| class-validator | Requiere clases y decoradores; más ceremonia |
| Pydantic (Python) | El MVP es TypeScript; se reserva para V2 científica |

## Consecuencias

**Positivas**

- Una definición, dos garantías (compilación + runtime).
- Mensajes de error con `path` utilizable en la UI.
- Derivación a JSON Schema para documentación.

**Negativas**

- Dependencia de Zod en producción.
- Los esquemas pueden volverse verbosos.
- `z.infer` puede ocultar tipos complejos al leer el código.

**Mitigaciones**

- Esquemas pequeños y compuestos.
- Pruebas de válido/inválido por esquema.
- Regla `CT-01` que exige esquema junto al tipo.

## Cumplimiento

- `docs/06-contratos.md` §2.
- `tests/contracts/`.
- Regla `CT-01` y `CT-04`.
