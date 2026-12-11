# Ejemplo — `.env.example`

Plantilla versionada. Los valores son ficticios. El archivo real `.env` **nunca** se versiona.

```bash
# ── Base de datos ─────────────────────────────────────────────
DATABASE_URL=postgresql://orquestador:orquestador@127.0.0.1:5432/orquestador

# ── GitHub (solo lectura) ─────────────────────────────────────
# Crear un token fine-grained con permiso de lectura de repositorio.
GITHUB_TOKEN=ghp_valor_ficticio_solo_lectura
GITHUB_API_BASE=https://api.github.com

# ── Servidor MCP ──────────────────────────────────────────────
ORQUESTADOR_READONLY=1
ORQUESTADOR_TOOLSET=minimal
ORQUESTADOR_MAX_OUTPUT_BYTES=32768
ORQUESTADOR_LOG_LEVEL=warn
ORQUESTADOR_PROJECT_ROOT=.

# ── API ───────────────────────────────────────────────────────
PORT=3000
NODE_ENV=development
```

## Reglas

| Regla | Detalle |
| --- | --- |
| `SEC-01` | Ningún valor real en este archivo |
| `MCP-01` | `ORQUESTADOR_READONLY` debe ser `1` |
| `MCP-02` | `ORQUESTADOR_TOOLSET` debe ser `minimal` |
| — | `GITHUB_TOKEN` nunca llega al navegador |
| — | `.env` está en `.gitignore` |

## Verificación

```bash
git check-ignore -v .env        # debe imprimir la regla de .gitignore
grep -r "ghp_" --exclude-dir=node_modules .   # no debe encontrar nada real
```
