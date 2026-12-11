---
name: Señal tecnológica
about: Registro de una señal para el bucle de retroalimentación (obsolescencia, CVE, fricción, tecnología nueva)
title: "señal: <tipo> — <título corto>"
labels: ["tech-radar", "feedback"]
assignees: []
---

# Señal

| Campo | Valor |
| --- | --- |
| Tipo | <!-- FALLO_AUDITORIA | FRICCION_USUARIO | OBSOLESCENCIA | VULNERABILIDAD | NUEVA_TECNOLOGIA | CAMBIO_NORMATIVO | CAMBIO_PROVEEDOR --> |
| Ámbito | <!-- HERRAMIENTA | PROYECTO_AUDITADO --> |
| Impacto | <!-- CONTRATO | REGLA | STACK | DATOS | UI | PROCESO | SEGURIDAD --> |
| Urgencia | <!-- CRITICA | ALTA | NORMAL | BAJA --> |
| Regla afectada | <!-- FR-02, DEP-01, ... | n/a --> |
| Fecha de captura | |

## Descripción

<!-- Qué ocurre y por qué importa. 20–4000 caracteres. -->

## Evidencia

<!-- Enlace a release notes, CVE, reporte de auditoría, captura o benchmark. Obligatoria. -->

## Plazo de triaje

| Urgencia | Plazo |
| --- | --- |
| `CRITICA` | 72 horas |
| `ALTA` | 5 días hábiles |
| `NORMAL` | 10 días hábiles |
| `BAJA` | 30 días |

## Triaje (Rol A)

- [ ] `ACEPTADA` — pasa a evaluación con owner y fecha
- [ ] `DUPLICADA` — vinculada a #
- [ ] `DESCARTADA` — motivo:

## Evaluación

- [ ] Ficha tecnológica completada: [`docs/plantillas/ficha-tecnologia.md`](../../docs/plantillas/ficha-tecnologia.md)
- [ ] Score calculado en puntos base
- [ ] Alternativas documentadas, incluida "no cambiar"

## Decisión

- [ ] Registrada en `adaptation_decisions`
- [ ] Plan con al menos 3 pasos verificables
- [ ] Rollback definido
- [ ] Ventana de observación ≥ 7 días (`PROBAR`) o ≥ 14 (`ADOPTAR`)

---

**Regla:** sin evidencia no se triaja (`FB-01`). Sin plan y rollback no se aprueba (`FB-03`).
