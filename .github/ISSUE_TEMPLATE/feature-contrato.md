---
name: Feature con contrato
about: Requerimiento de una capacidad nueva del MVP, con contrato y criterios de aceptación
title: "feat: <módulo> — <objetivo en una frase>"
labels: ["feature", "mvp"]
assignees: []
---

# Objetivo

<!-- Una frase. Qué capacidad se añade y para quién. -->

## Alcance

- Horizonte: <!-- MVP (1A / 1B) | V2 (Icebox) -->
- Capa: <!-- frontend | backend | mcp-bridges | contracts | docs -->
- Rutas afectadas: <!-- src/... -->

> Si el alcance es V2, **detente**: este Issue no se implementa. Regístralo en
> `docs/15-hoja-ruta-v2-icebox.md` y cierra el Issue.

## Contrato afectado

| Contrato | Versión actual | Cambio propuesto | Tipo de cambio |
| --- | --- | --- | --- |
| `contracts/___.contract.ts` | `1.0.0` | <!-- ... --> | patch / minor / major |

## Criterios de aceptación

<!-- Verificables. Un criterio no verificable es un deseo, no un requisito. -->

- [ ] CA-01:
- [ ] CA-02:
- [ ] CA-03:

## Casos borde previstos

- [ ] Entrada nula o vacía
- [ ] Error de red / dependencia caída
- [ ] Permiso denegado
- [ ] Límite excedido

## Reglas de `agents.md` aplicables

<!-- Marcar las que aplican; el PR debe demostrar cumplimiento. -->

- [ ] `FR-01` contratos como fuente única
- [ ] `FR-02`/`FR-03` fronteras frontend/backend
- [ ] `CT-01` tipo + esquema
- [ ] `NUM-01` sin float para dinero
- [ ] `GEO-01` CRS obligatorio
- [ ] `MCP-01` solo lectura
- [ ] `SEC-01` sin credenciales
- [ ] `DEP-02` dependencia nueva registrada en el radar

## Definition of Ready

- [ ] Objetivo en una frase
- [ ] Criterios verificables
- [ ] Contrato identificado
- [ ] Capa y rutas declaradas
- [ ] Alcance MVP/V2 explícito
- [ ] Estimación (S/M/L) y responsable

## Notas técnicas

<!-- Propuesta de 3 líneas de Rol B antes de codificar módulos complejos. -->
