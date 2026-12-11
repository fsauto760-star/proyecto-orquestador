# 19 — Gobernanza Documental

| Campo | Valor |
| --- | --- |
| Documento | `docs/19-gobernanza-documental.md` |
| Estado | Aprobado |
| Audiencia | Dupla, agentes de IA |

---

## 1. Por qué existe este documento

En un proyecto donde un agente de IA escribe código, la documentación **es** la interfaz de control. Si la
documentación se desactualiza, el agente inventa. Por eso los documentos tienen dueño, versión, criterio de
calidad y ciclo de revisión.

## 2. Jerarquía documental

```mermaid
flowchart TB
    BP["00 — Blueprint maestro<br/>(autoridad de alcance)"] --> AG["agents.md<br/>(autoridad de ejecución)"]
    AG --> ESP["01–11<br/>(especificación)"]
    ESP --> PLAN["12–13<br/>(planes de etapa)"]
    PLAN --> CTRL["14–16<br/>(control y riesgo)"]
    CTRL --> AUX["17–20 + adr + plantillas<br/>(soporte)"]
```

Regla de conflicto:

1. Gana el blueprint en **alcance**.
2. Gana `agents.md` en **reglas de ejecución**.
3. Gana el documento específico en **detalle técnico**.
4. Si el conflicto es real, se corrige el documento subordinado y se registra la causa.

## 3. Propiedad

| Documento | Dueño | Revisor |
| --- | --- | --- |
| `README.md` | Rol A | Rol B |
| `docs/00` | Rol A | Rol B |
| `agents.md` | Rol A | Rol B |
| `docs/01–06`, `09–11`, `14–17`, `19` | Rol A | Rol B |
| `docs/07`, `08` | Rol B (técnico) | Rol A |
| `docs/20` | Rol A (proceso) + Rol B (radar técnico) | El otro rol |
| `docs/12`, `13` | Ambos | Ambos |
| `docs/adr/*` | Autor de la decisión | El otro rol |
| `CHANGELOG.md` | Rol A | Rol B |

## 4. Ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> Borrador
    Borrador --> Revision: autor termina
    Revision --> Aprobado: revisor acepta
    Revision --> Borrador: cambios pedidos
    Aprobado --> Vigente: se usa en una etapa
    Vigente --> Obsoleto: la etapa cierra o cambia el alcance
    Obsoleto --> Archivado: se conserva con nota
```

| Estado | Significado | Acción permitida |
| --- | --- | --- |
| Borrador | En construcción | Edición libre |
| Revisión | Esperando al par | Solo correcciones |
| Aprobado | Listo para usar | Cambios por PR |
| Vigente | En uso activo | Cambios por PR + aviso |
| Obsoleto | Reemplazado | Solo lectura + enlace al nuevo |
| Archivado | Histórico | No se edita |

## 5. Versionado

- Cada documento declara `Versión` en su cabecera.
- `major`: cambia el alcance o una regla normativa.
- `minor`: añade secciones o detalle sin cambiar reglas.
- `patch`: correcciones de redacción o enlaces.

El `CHANGELOG.md` registra los cambios de alcance y de contrato, no cada corrección tipográfica.

## 6. Criterios de calidad

Un documento se considera apto si:

- [ ] Tiene propósito explícito en la primera sección.
- [ ] Declara su audiencia.
- [ ] Declara de qué documento deriva.
- [ ] Usa términos del glosario de forma consistente.
- [ ] Todo enlace interno apunta a un archivo existente.
- [ ] Los diagramas Mermaid renderizan.
- [ ] No duplica contenido de otro documento: lo enlaza.
- [ ] Distingue claramente MVP de V2.
- [ ] Tiene sección de enlaces al final.

## 7. Revisión

| Momento | Qué se revisa |
| --- | --- |
| Al crear un documento | Forma y coherencia con el blueprint |
| Al cerrar cada etapa | Vigencia de `01–13` |
| Al cambiar un contrato | `06`, `09`, `10` y ADR |
| Al materializar un riesgo | `16` |
| Al adoptar o retirar una tecnología | `20`, `04`, `06`/`07` según alcance y ADR |
| Mensualmente | Enlaces rotos y documentos obsoletos |

## 8. Cómo agregar un documento

1. Verificar que no exista uno que cubra el tema (regla `DOC-03`).
2. Elegir el número siguiente en `docs/`.
3. Usar la cabecera estándar (campo, valor).
4. Enlazarlo desde `README.md` y desde el documento padre.
5. Registrarlo en la tabla de §3.
6. Abrir PR con prefijo `docs:`.

## 9. Cómo modificar una regla

1. Abrir Issue con la regla afectada y la justificación.
2. Actualizar `agents.md` y, si aplica, el motor de auditoría (`docs/07`).
3. Actualizar las pruebas de la regla.
4. Registrar ADR si la regla es estructural.
5. Anunciar en el daily.

**Prohibido:** cambiar una regla en el código sin actualizar `agents.md`.

## 10. Documentos que no deben existir

- Un `TODO.md` global: los pendientes viven en Issues.
- Un `notas.txt`: si importa, va a un documento con dueño.
- Duplicados de `agents.md` en otras carpetas.
- Documentos sin fecha ni versión.
- Guías que contradicen el blueprint.

## 11. Señales de documentación enferma

| Señal | Diagnóstico | Remedio |
| --- | --- | --- |
| El mismo dato en 3 documentos | Duplicación | Elegir dueño y enlazar |
| Enlaces rotos | Deriva | Revisión mensual |
| "Esto se implementará pronto" sin Issue | Deseo | Mover a Icebox |
| Reglas sin ID | No auditables | Numerar |
| Documento sin audiencia | Ruido | Fusionar o eliminar |
| Diagramas desactualizados | Deriva | Actualizar en el PR que cambia el flujo |

## 12. Enlaces

- Índice general: [`../README.md`](../README.md)
- Proceso: [`02-gobernanza-proceso.md`](02-gobernanza-proceso.md)
- Retroalimentación: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Glosario: [`17-glosario.md`](17-glosario.md)
