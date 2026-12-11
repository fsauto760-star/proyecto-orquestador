# Ficha Tecnológica

Plantilla obligatoria para toda señal aceptada que proponga adoptar, probar o retirar una tecnología
(`docs/20-sistema-retroalimentacion.md` §6). Sin ficha no hay decisión.

## 1. Identificación

| Campo | Valor |
| --- | --- |
| Nombre | <!-- ej. zod --> |
| Versión objetivo | <!-- ej. 4.0.0 --> |
| Ámbito | `HERRAMIENTA` / `PROYECTO_AUDITADO` |
| Categoría | <!-- contratos, http, testing, geo, ... --> |
| Señal(es) de origen | <!-- IDs de feedback_signals --> |
| Autor de la ficha | |
| Fecha | |

## 2. Problema que resuelve

<!-- Qué duele hoy. Sin problema concreto, no hay adopción. -->

## 3. Alternativas

| Alternativa | Ventaja | Desventaja | ¿Viable? |
| --- | --- | --- | --- |
| No cambiar | | | |
| Alternativa B | | | |
| Alternativa C | | | |

La opción **no cambiar** es obligatoria y se evalúa con el mismo rigor.

## 4. Evaluación

| Criterio | Puntaje (0–5) | Evidencia |
| --- | --- | --- |
| Compatibilidad (peso 25) | | |
| Madurez (peso 20) | | |
| Seguridad (peso 20) | | |
| Costo operativo (peso 15, 5 = más barato) | | |
| Licencia (peso 10) | | |
| Reversibilidad (peso 10) | | |

**Cálculo:**

```text
S_bp = 20 · Σ (c_i · w_i)
Score % = S_bp / 100
```

| Resultado | Valor |
| --- | --- |
| Puntos base | |
| Score % | |
| Estado propuesto | `ADOPTAR` / `PROBAR` / `EVALUAR` / `MANTENER` / `RETIRAR` |

## 5. Datos de soporte

| Dato | Valor |
| --- | --- |
| Licencia | |
| Última release | |
| Actividad (90 días) | |
| Issues abiertos | |
| CVE conocidas | |
| Tamaño / impacto en build | |
| Requiere runtime nuevo | sí / no |

## 6. Prueba de concepto

| Aspecto | Detalle |
| --- | --- |
| Alcance de la prueba | |
| Rama o entorno | |
| Métrica antes | |
| Métrica después | |
| Resultado | favorable / desfavorable / inconcluso |

## 7. Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
| --- | --- | --- | --- |
| | | | |

## 8. Recomendación

<!-- Una frase. Qué se recomienda y por qué. -->

## 9. Decisión de la dupla

| Campo | Valor |
| --- | --- |
| Estado decidido | |
| Decisión (ADR o `adaptation_decisions`) | |
| Ventana de observación | |
| Rollback | |
| Fecha | |

---

**Regla:** si la ficha no declara rollback y ventana de observación, la decisión no puede aprobarse (`FB-03`).
