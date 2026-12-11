# ADR-0007 — Retroalimentación por bucle controlado y radar versionado

- **Estado:** Aceptado
- **Fecha:** 2026-12-03
- **Decisores:** Rol A, Rol B

## Contexto

El stack cambia de forma continua: versiones mayores, fines de soporte, CVE, nuevas normas y frameworks que
aparecen en los proyectos auditados. Una herramienta de gobernanza que hardcodea su conocimiento tecnológico
se vuelve obsoleta y empieza a auditar con reglas equivocadas.

Las alternativas evidentes son dos extremos, ambos peligrosos:

1. **Actualización automática** (bots de dependencias, auto-merge): rompe la reproducibilidad, cambia el
   comportamiento del auditor sin revisión y puede introducir una regresión silenciosa.
2. **Congelar el stack**: garantiza estabilidad a corto plazo y obsolescencia a medio plazo.

El proyecto necesita un punto intermedio: adaptarse rápido, pero de forma trazable y reversible.

## Decisión

1. La retroalimentación es un **bucle de siete pasos**: señal → triaje → evaluación → decisión → propagación →
   verificación → cierre. Ningún paso se salta.
2. El conocimiento tecnológico vive en un **dato versionado** (`tech-radar.json`), no en el código del motor.
   El auditor lo lee sin red y de forma determinista.
3. El **score** de una tecnología se calcula con seis criterios ponderados en puntos base enteros. El score
   **propone**; la dupla decide.
4. Toda adaptación exige **plan**, **rollback** y **ventana de observación** antes de aprobarse.
5. La propagación se guía por una **matriz de impacto** (contrato, regla, stack, datos, UI, proceso, seguridad).
6. El MVP implementa el bucle de forma **manual**. La automatización (ingesta de CVE, PR generado, *rule packs*,
   regeneración de skills) queda en el Horizonte 2.

## Alternativas consideradas

| Alternativa | Por qué se rechazó |
| --- | --- |
| Dependabot / Renovate con auto-merge | Cambia el comportamiento sin revisión ni rollback; rompe `reportHash` histórico |
| Consultar APIs de CVE en cada auditoría | El motor deja de ser determinista y offline |
| Radar en base de datos consultado en vivo | El auditor depende de red y de estado mutable |
| Radar embebido en el código | Cada tecnología nueva exige recompilar y desplegar |
| Decisión por score automática | Un número no captura contexto ni costo operativo |
| No tener radar | Obsolescencia silenciosa y CVE sin detectar |

## Consecuencias

**Positivas**

- Adaptación rápida sin romper reproducibilidad.
- Toda decisión tiene evidencia, dueño y fecha.
- El auditor funciona offline y produce el mismo resultado con el mismo snapshot.
- Las reglas `DEP-01`/`DEP-02` convierten el radar en control ejecutable, no en documentación decorativa.

**Negativas**

- El bucle manual consume tiempo de la dupla (revisión mensual y triaje).
- El radar puede quedar desactualizado si no se respeta la cadencia.
- Un score mal calibrado puede sesgar la decisión.
- Añade cuatro tablas y tres endpoints al MVP.

**Mitigaciones**

- SLA por urgencia y aviso automático cuando `edadRadar > 31` días.
- Ficha tecnológica obligatoria con alternativas, incluida "no cambiar".
- Revisión mensual fija en calendario.
- El score es insumo, no veredicto.

## Cumplimiento

- Reglas `FB-01`–`FB-06` y `DEP-01`–`DEP-02` en `agents.md` §11.
- Reglas `DEP-01`, `DEP-02`, `SYS-04`, `SYS-05` en el motor (`docs/07` §6.8).
- Contrato `feedback.contract.ts` (`docs/06` §6).
- Tablas `feedback_signals`, `tech_radar_entries`, `adaptation_decisions` (`docs/09` §3.8–3.11).
- Endpoints `/feedback`, `/radar`, `/adaptations` (`docs/10` §3.11–3.13).
- Pantallas `/senales`, `/radar`, `/adaptaciones` (`docs/11` §4.8–4.10).
- Tarea T1B-12 del plan de la Etapa 1B.
