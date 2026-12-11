---
name: Bug de QA
about: Reporte de un fallo detectado en revisión, auditoría o uso
title: "fix: <síntoma> — <dónde>"
labels: ["bug", "qa"]
assignees: []
---

# Síntoma

<!-- Qué se observa. Sin interpretación todavía. -->

## Reproducción

1.
2.
3.

**Frecuencia:** <!-- siempre | intermitente (X de Y) | una vez -->

## Esperado vs. obtenido

| | Descripción |
| --- | --- |
| Esperado | |
| Obtenido | |

## Evidencia

```text
<error exacto, salida de consola, captura descrita>
```

## Entorno

| Dato | Valor |
| --- | --- |
| Rama / commit | |
| SO | |
| Node | |
| Navegador (si aplica) | |
| Base de datos | |

## Clasificación

- Severidad: <!-- BLOCKER | MAJOR | MINOR | INFO -->
- Regla violada (si aplica): <!-- FR-02, CT-02, ... -->
- ¿Bloquea release?: <!-- sí | no -->

## Hipótesis

<!-- Opcional. Qué se cree que lo causa y cómo verificarlo. -->

## Criterio de cierre

- [ ] El fallo ya no se reproduce con los pasos dados.
- [ ] Existe una prueba que lo cubre (regresión).
- [ ] La documentación afectada está actualizada.
