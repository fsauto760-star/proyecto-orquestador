# Ejemplo — `opencode.json`

Configuración mínima y válida según el esquema de OpenCode. En la Etapa 1A se copia a la raíz como
`opencode.json`, ajustando solo la ruta si cambia el output del build.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "orquestador-auditor": {
      "type": "local",
      "command": ["node", "./dist/mcp-bridges/audit-server.js"],
      "environment": {
        "ORQUESTADOR_READONLY": "1",
        "ORQUESTADOR_TOOLSET": "minimal",
        "ORQUESTADOR_MAX_OUTPUT_BYTES": "32768",
        "ORQUESTADOR_LOG_LEVEL": "warn"
      },
      "enabled": true
    }
  }
}
```

## Por qué cada campo

| Campo | Valor | Razón |
| --- | --- | --- |
| `$schema` | URL oficial | Validación en el editor |
| `type` | `"local"` | Proceso hijo por stdio, sin red |
| `command` | array | Evita interpretación de shell y argumentos ambiguos |
| `command[0]` | `node` | Runtime conocido y versionado |
| `command[1]` | `./dist/...` | Artefacto del propio repositorio |
| `ORQUESTADOR_READONLY` | `"1"` | Bloquea escritura (`MCP-01`) |
| `ORQUESTADOR_TOOLSET` | `"minimal"` | 3 herramientas, bajo consumo de contexto (`MCP-02`) |
| `ORQUESTADOR_MAX_OUTPUT_BYTES` | `"32768"` | Límite de salida (`MCP-03`) |
| `enabled` | `true` | Solo cuando `dist/` existe |

## Errores frecuentes

| Error | Consecuencia |
| --- | --- |
| `command` como string | OpenCode no lo interpreta igual; usar array |
| Ruta absoluta personal | Rompe en otra máquina y filtra información |
| `npx` o `uvx` en `command` | Descarga en tiempo de ejecución; prohibido (`MCP-05`) |
| Token en `environment` | Secreto versionado (`MCP-04`) |
| `READONLY=0` sin justificación | Superficie de escritura innecesaria |

## Verificación

```bash
npm run build
node ./dist/mcp-bridges/audit-server.js --self-check
```

Debe imprimir las tres herramientas disponibles y salir con código 0.
