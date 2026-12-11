# ADR-0003 — MCP local por stdio, solo lectura y toolset mínimo

- **Estado:** Aceptado
- **Fecha:** 2026-12-03
- **Decisores:** Rol A, Rol B

## Contexto

OpenCode necesita consultar contratos, reglas y ejecutar auditorías sin que el agente tenga acceso amplio al
sistema. Un servidor MCP con muchas herramientas o con escritura amplía la superficie de ataque y consume
contexto en cada turno. Además, un servidor local se ejecuta con los permisos del usuario.

## Decisión

1. El servidor `audit-server` se ejecuta por **stdio**, no por red.
2. Arranca con `ORQUESTADOR_READONLY=1`.
3. Expone **tres** herramientas en el toolset `minimal`: `get_contracts`, `run_audit`, `get_rules`.
4. Toda respuesta se limita a 32 KB.
5. El binario se ejecuta desde el propio repositorio (`./dist/mcp-bridges/audit-server.js`).
6. No existe herramienta de shell, escritura ni instalación.

## Alternativas consideradas

| Alternativa | Por qué se rechazó |
| --- | --- |
| Servidor HTTP/SSE local | Puerto abierto, más superficie, sin beneficio en local |
| MCP remoto alojado | Envía código y metadatos a terceros |
| Toolset amplio (10+ herramientas) | Satura contexto y aumenta riesgo |
| Permitir escritura con confirmación | Complejidad y riesgo en el MVP; se difiere |
| CLI en lugar de MCP | OpenCode ya integra MCP; el CLI queda como alternativa manual |

## Consecuencias

**Positivas**

- Superficie mínima y auditable.
- Bajo consumo de contexto.
- Sin puertos abiertos.
- Fácil de probar (entrada/salida JSON-RPC).

**Negativas**

- Menos comodidad para tareas exploratorias.
- El agente debe pedir páginas si el resultado es grande.
- Requiere compilar antes de usar.

**Mitigaciones**

- Paginación clara en `run_audit`.
- `get_contracts` devuelve resumen, no contenido completo.
- Documentación de errores.

## Cumplimiento

- Reglas `MCP-01` a `MCP-06` en `agents.md`.
- Reglas `MCP-*` en el motor.
- Checklist de `docs/08-mcp-interoperabilidad.md` §9.
