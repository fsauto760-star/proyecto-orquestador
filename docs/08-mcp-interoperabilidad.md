# 08 — Interoperabilidad MCP

| Campo | Valor |
| --- | --- |
| Documento | `docs/08-mcp-interoperabilidad.md` |
| Deriva de | Blueprint §3, §4, §7.3 |
| Estado | Aprobado |
| Audiencia | Rol B (implementación), Rol A (auditoría de seguridad) |

---

## 1. Rol de MCP en el sistema

MCP es el **único canal** por el que OpenCode consulta el estado del proyecto y ejecuta auditorías. No es un
canal de escritura ni un atajo para saltarse contratos.

```mermaid
flowchart LR
    OC["OpenCode CLI"] -->|stdio JSON-RPC| MCP["audit-server"]
    MCP -->|API pública| AUD["auditor"]
    AUD -->|AuditReport| MCP
    MCP -->|respuesta ≤ 32 KB| OC
```

## 2. Configuración (`opencode.json`)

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
        "ORQUESTADOR_MAX_OUTPUT_BYTES": "32768"
      },
      "enabled": true
    }
  }
}
```

### 2.1 Reglas del bloque `mcp`

| Regla | Detalle |
| --- | --- |
| `MCP-05` | `command` es un array; el primer elemento es un ejecutable conocido (`node`) |
| `MCP-05` | La ruta apunta a un artefacto del propio repositorio (`./dist/...`), nunca a una ruta absoluta |
| `MCP-01` | `ORQUESTADOR_READONLY` debe ser `"1"` |
| `MCP-02` | `ORQUESTADOR_TOOLSET` debe ser `"minimal"` |
| `MCP-04` | Ningún token, clave ni ruta personal en `command` o `environment` |
| — | `enabled: true` solo cuando el artefacto existe; si no, el servidor no arranca y OpenCode lo reporta |

### 2.2 Variables de entorno del servidor

| Variable | Valores | Default | Efecto |
| --- | --- | --- | --- |
| `ORQUESTADOR_READONLY` | `0` \| `1` | `1` | `1` bloquea toda herramienta de escritura |
| `ORQUESTADOR_TOOLSET` | `minimal` \| `full` | `minimal` | `minimal` expone 3 herramientas; `full` solo en desarrollo |
| `ORQUESTADOR_MAX_OUTPUT_BYTES` | entero | `32768` | Trunca respuestas |
| `ORQUESTADOR_PROJECT_ROOT` | ruta | `process.cwd()` | Raíz confinada para auditorías locales |
| `ORQUESTADOR_LOG_LEVEL` | `error` \| `warn` \| `info` | `warn` | Verbosidad; nunca registra secretos |

## 3. Herramientas expuestas (toolset `minimal`)

### 3.1 `get_contracts`

| Campo | Valor |
| --- | --- |
| Descripción | Lista los contratos activos y su versión, sin contenido completo |
| Entrada | `{}` |
| Salida | `{ contratos: [{ archivo, version, exportaciones: string[] }] }` |
| Límite | 8 KB |
| Efecto lateral | Ninguno (lectura) |

### 3.2 `run_audit`

| Campo | Valor |
| --- | --- |
| Descripción | Ejecuta una auditoría sobre una ruta local confinada o un repo GitHub read-only |
| Entrada | `{ fuente: 'local' \| 'github', ruta?, owner?, repo?, ref?, shaEsperado? }` |
| Salida | `{ auditId, estado, resumen, hallazgos: HallazgoResumen[] }` |
| Límite | 32 KB; los hallazgos se paginan de 50 en 50 |
| Efecto lateral | Persiste la auditoría (a través de la API), no modifica el código |

### 3.3 `get_rules`

| Campo | Valor |
| --- | --- |
| Descripción | Devuelve el catálogo de reglas activas con severidad por defecto |
| Entrada | `{}` |
| Salida | `{ reglas: [{ id, descripcion, severidad }] }` |
| Límite | 8 KB |
| Efecto lateral | Ninguno |

### 3.4 Herramientas deliberadamente ausentes

- `write_file`, `apply_patch`, `commit`, `push`: la escritura la hace OpenCode con sus propias herramientas,
  no el servidor MCP.
- `run_shell`: prohibido por superficie de ataque.
- `dump_repo`: satura el contexto y no aporta al ciclo de auditoría.
- `install_package`: fuera de alcance del MVP.

## 4. Contrato de transporte

- Transporte: **stdio**, un proceso por sesión de OpenCode.
- Protocolo: JSON-RPC 2.0 según la especificación MCP.
- `stdout` se reserva para mensajes del protocolo; los logs van a `stderr`.
- Un mensaje malformado devuelve error JSON-RPC `-32600` sin cerrar el proceso.
- El servidor no abre puertos de red.

```mermaid
sequenceDiagram
    participant OC as OpenCode
    participant S as audit-server
    participant A as auditor

    OC->>S: initialize
    S-->>OC: capabilities { tools: {} }
    OC->>S: tools/list
    S-->>OC: [get_contracts, run_audit, get_rules]
    OC->>S: tools/call run_audit { fuente: "local", ruta: "." }
    S->>S: validar ruta confinada
    S->>A: auditProject(input)
    A-->>S: AuditReport
    S-->>OC: resultado truncado a 32 KB
```

## 5. Presupuesto de contexto

El mayor riesgo de un MCP es inundar la ventana del modelo. Medidas:

| Medida | Implementación |
| --- | --- |
| Toolset mínimo | 3 herramientas, descripciones ≤ 200 caracteres |
| Salida acotada | `ORQUESTADOR_MAX_OUTPUT_BYTES`, truncado con marca `…[truncado]` |
| Paginación | `run_audit` devuelve resumen + primera página; el resto por `auditId` |
| Sin volcados | Nunca se devuelve el contenido completo de un archivo |
| Sin ecos | El servidor no repite la entrada en la respuesta |
| Errores cortos | Código + mensaje ≤ 200 caracteres, sin stack trace |

**Presupuesto objetivo:** una llamada típica consume < 4 000 tokens; el ciclo completo de auditoría
(asistente + 3 llamadas) < 12 000 tokens.

## 6. Seguridad

### 6.1 Superficie de ataque de `type: "local"`

Un servidor MCP local se ejecuta con los permisos del usuario. Por tanto:

1. Solo se declaran servidores cuyo código está en este repositorio.
2. Se revisa el diff de `src/mcp-bridges/` con el mismo rigor que el backend.
3. Prohibido `npx`, `pnpm dlx`, `uvx` o descargas en tiempo de ejecución dentro de `command`.
4. Prohibido `shell: true` al lanzar procesos hijos.

### 6.2 Confinamiento de rutas

```ts
function resolverRutaSegura(entrada: string, raiz: string): string {
  const absoluta = path.resolve(raiz, entrada);
  const relativa = path.relative(raiz, absoluta);
  if (relativa.startsWith('..') || path.isAbsolute(relativa)) {
    throw new Error('RUTA_FUERA_DE_RAIZ');
  }
  return absoluta;
}
```

### 6.3 Redacción de secretos

Todo mensaje de error pasa por un filtro que reemplaza:

- `ghp_*`, `github_pat_*`, `sk-*`, `AKIA*`
- cabeceras `Authorization`
- cadenas de conexión con usuario:contraseña

### 6.4 Secuencia operativa obligatoria (4 pasos)

```mermaid
flowchart LR
    A["1. Auditoría pasiva<br/>solo lectura"] --> B["2. Generación asistida<br/>de artefactos"]
    B --> C["3. Edición supervisada<br/>paso a paso"]
    C --> D["4. Desconexión MCP<br/>+ validación nativa"]
```

En el MVP solo se usa el paso 1 de forma intensiva. Los pasos 2–4 se documentan porque el diseño debe
soportarlos sin cambios.

## 7. Manejo de errores

| Situación | Respuesta MCP | Efecto |
| --- | --- | --- |
| Ruta fuera de la raíz | `isError: true`, "RUTA_FUERA_DE_RAIZ" | No ejecuta auditoría |
| SHA distinto | `isError: true`, "SHA_MISMATCH" | No persiste |
| Repo inaccesible | `isError: true`, "UPSTREAM_UNAVAILABLE" | Reintento manual |
| Salida > límite | Resultado truncado + flag | El agente pide página siguiente |
| Herramienta desconocida | JSON-RPC `-32601` | — |
| Modo readonly y herramienta de escritura | `isError: true`, "READONLY" | — |

## 8. Pruebas del servidor MCP

| Caso | Entrada | Esperado |
| --- | --- | --- |
| Listar herramientas | `tools/list` | Exactamente 3 en `minimal` |
| Auditoría limpia | `run_audit` fixture limpio | `estado: APROBADA` |
| Auditoría con violación | fixture `fr02` | `estado: RECHAZADA`, 1 blocker |
| Ruta `../../etc` | `run_audit` | error de confinamiento |
| Salida gigante | fixture con 1 000 hallazgos | respuesta ≤ 32 KB |
| Token en entorno | inspección de logs | token redactado |
| Escritura en readonly | herramienta de escritura (si existiera) | rechazo |

## 9. Checklist de revisión de un servidor MCP

- [ ] `type: "local"` apunta a un artefacto del repo.
- [ ] `ORQUESTADOR_READONLY=1`.
- [ ] Toolset `minimal` y ≤ 5 herramientas.
- [ ] Toda herramienta declara límite de salida.
- [ ] Sin `run_shell`, `eval` ni descargas.
- [ ] Rutas confinadas con verificación de prefijo.
- [ ] Secretos redactados en errores y logs.
- [ ] Pruebas de confinamiento y truncado incluidas.

## 10. Enlaces

- Motor de auditoría: [`07-motor-auditoria.md`](07-motor-auditoria.md)
- Contratos: [`06-contratos.md`](06-contratos.md)
- Ejemplo de configuración: [`ejemplos/opencode.example.md`](ejemplos/opencode.example.md)
- Seguridad general: [`../agents.md`](../agents.md) §6–§7
