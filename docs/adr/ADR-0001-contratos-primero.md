# ADR-0001 — Contratos primero como fuente única de verdad

- **Estado:** Aceptado
- **Fecha:** 2026-12-03
- **Decisores:** Rol A, Rol B

## Contexto

Los agentes de IA tienden a inventar estructuras de datos cuando no tienen una definición explícita. En
pruebas de flujos "prompt → código", dos módulos terminan con formas incompatibles del mismo concepto
(por ejemplo, `precio: number` en el frontend y `precio: string` en el backend). El costo de reconciliarlas
aparece tarde, en integración.

## Decisión

Toda estructura que cruce una frontera de capa se define **primero** en `contracts/` y se consume desde
allí. Ningún módulo de `src/` declara interfaces de intercambio propias. El contrato se escribe antes que
el código que lo usa.

## Alternativas consideradas

| Alternativa | Por qué se rechazó |
| --- | --- |
| Definir tipos en cada módulo y sincronizar a mano | Deriva garantizada; sin verificación |
| Generar tipos desde la base de datos | Acopla el contrato al esquema físico |
| Documentar en Markdown y confiar en el agente | No es verificable ni ejecutable |
| OpenAPI como única fuente | No cubre MCP ni tipos internos; se puede derivar después |

## Consecuencias

**Positivas**

- Una sola definición por concepto.
- El auditor puede verificar el cumplimiento (`FR-01`, `CT-01`).
- Cambios de forma son visibles y versionables.

**Negativas**

- Escribir el contrato antes cuesta tiempo inicial.
- Cambiar un contrato exige tocar consumidores y versión.
- Requiere disciplina de revisión.

**Mitigaciones**

- Contratos pequeños y estables.
- Versionado semver y `expectedVersion`.
- Extensión declarada para V2 sin implementar.

## Cumplimiento

- Regla `FR-01` en `agents.md`.
- Regla `CT-01` en el motor de auditoría.
- Revisión de PR: buscar `interface`/`type` en `src/`.
