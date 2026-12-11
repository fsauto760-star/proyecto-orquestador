# 10 — API REST

| Campo | Valor |
| --- | --- |
| Documento | `docs/10-api-rest.md` |
| Deriva de | Blueprint §6.2 |
| Estado | Aprobado — contrato HTTP del MVP |
| Audiencia | Rol B (implementación), Rol A (QA) |

---

## 1. Convenciones

| Aspecto | Regla |
| --- | --- |
| Base URL | `http://127.0.0.1:3000/api` (solo loopback en el MVP) |
| Formato | JSON UTF-8 |
| Nombres | `camelCase` en JSON; `snake_case` en la base de datos |
| Fechas | ISO 8601 UTC (`2026-12-03T10:15:00.000Z`) |
| IDs | UUID v4 en string |
| Moneda | Centavos enteros (V2); nunca decimal flotante |
| Versión | Prefijo `/api`; cambios incompatibles ⇒ `/api/v2` |
| Errores | `{ code, message, details? }` según `ErrorApiSchema` |
| Paginación | Cursor opaco `?cursor=&limit=` (default 20, max 100) |
| Idempotencia | `Idempotency-Key` en POST de auditoría |

### 1.1 Autenticación

El MVP corre en loopback y no expone autenticación. Aun así:

- El servidor escucha solo en `127.0.0.1`.
- Se rechaza cualquier `Origin` que no sea `http://localhost:5173` o `http://127.0.0.1:5173`.
- El token de GitHub vive en el backend; nunca llega al navegador.

> Cuando el sistema deje de ser local (V2), esta sección se reemplaza por autenticación real y se registra
> en un ADR.

## 2. Resumen de endpoints

| Método | Ruta | Propósito | Códigos |
| --- | --- | --- | --- |
| `GET` | `/health` | Estado del servicio y BD | 200, 503 |
| `GET` | `/projects` | Listar proyectos | 200 |
| `POST` | `/projects` | Crear proyecto | 201, 400, 409 |
| `GET` | `/projects/:id` | Detalle de proyecto | 200, 404 |
| `PATCH` | `/projects/:id` | Actualizar metadatos | 200, 400, 404, 409 |
| `GET` | `/projects/:id/prompt` | Prompt Padre vigente | 200, 404 |
| `PUT` | `/projects/:id/prompt` | Nueva versión del Prompt Padre | 200, 400, 409 |
| `GET` | `/projects/:id/contracts` | Contratos activos y versiones | 200, 404 |
| `POST` | `/projects/:id/audits` | Ejecutar auditoría | 201, 400, 409, 413, 502 |
| `GET` | `/projects/:id/audits` | Historial de auditorías | 200 |
| `GET` | `/audits/:auditId` | Reporte completo | 200, 404 |
| `POST` | `/projects/:id/transitions` | Avanzar de etapa | 200, 409, 422 |
| `GET` | `/projects/:id/snapshots` | SHAs de GitHub registrados | 200 |
| `POST` | `/projects/:id/github/verify` | Verificar SHA remoto | 200, 409, 502 |
| `GET` | `/feedback` | Bandeja de señales | 200 |
| `POST` | `/feedback` | Registrar señal | 201, 400 |
| `GET` | `/feedback/:id` | Detalle de señal | 200, 404 |
| `POST` | `/feedback/:id/triage` | Triar señal | 200, 400, 404, 409 |
| `GET` | `/radar` | Snapshot vigente del radar | 200 |
| `POST` | `/radar/entries` | Registrar entrada tecnológica | 201, 400, 409 |
| `PATCH` | `/radar/entries/:id` | Transicionar estado del radar | 200, 400, 404, 409 |
| `GET` | `/adaptations` | Listar decisiones de adaptación | 200 |
| `POST` | `/adaptations` | Crear decisión | 201, 400, 409 |
| `PATCH` | `/adaptations/:id` | Cambiar estado de la decisión | 200, 400, 404, 409 |

## 3. Detalle

### 3.1 `GET /health`

```json
{ "status": "ok", "db": "up", "version": "0.1.0", "uptimeS": 42 }
```

`503` si la BD no responde.

### 3.2 `POST /projects`

**Request**

```json
{
  "nombre": "Gestor de Inventario",
  "repositorioUrl": "https://github.com/org/inventario",
  "promptPadreContenido": "Sistema de inventario multi-bodega con trazabilidad por lote...",
  "criterios": [
    {
      "id": "CA-01",
      "descripcion": "El sistema permite registrar entradas por lote",
      "verificable": true,
      "evidenciaEsperada": "Test de integración POST /api/entries"
    }
  ]
}
```

**Response `201`**

```json
{
  "id": "0a9b8c7d-6e5f-4a3b-8c2d-1e0f9a8b7c6d",
  "nombre": "Gestor de Inventario",
  "repositorioUrl": "https://github.com/org/inventario",
  "ramaActiva": "develop",
  "ultimoShaValidado": null,
  "etapaActual": "ETAPA_1A",
  "promptVersion": 1,
  "creadoEn": "2026-12-03T10:00:00.000Z"
}
```

**Errores:** `400 VALIDATION_ERROR` (URL no GitHub, criterios vacíos), `409 CONFLICT` (repositorio ya
registrado).

### 3.3 `GET /projects/:id`

Devuelve `ProyectoOrquestador` sin el contenido completo del prompt (solo `promptVersion` y metadatos).

### 3.4 `PATCH /projects/:id`

Campos permitidos: `nombre`, `ramaActiva`. Cambiar `repositorioUrl` exige crear un proyecto nuevo (evita
mezclar auditorías de repos distintos).

```json
{ "ramaActiva": "main" }
```

### 3.5 `PUT /projects/:id/prompt`

**Request**

```json
{
  "contenido": "Sistema de inventario multi-bodega... (≥ 50 caracteres)",
  "criterios": [
    {
      "id": "CA-01",
      "descripcion": "El sistema permite registrar entradas por lote",
      "verificable": true,
      "evidenciaEsperada": "Test de integración POST /api/entries"
    }
  ],
  "expectedVersion": 1
}
```

**Response `200`**

```json
{ "version": 2, "creadoEn": "2026-12-03T10:20:00.000Z" }
```

**`409 CONFLICT`** si `expectedVersion` no es la vigente. El cliente debe recargar y reintentar.

### 3.6 `GET /projects/:id/contracts`

```json
{
  "contractVersion": "1.0.0",
  "contratos": [
    { "archivo": "project.contract.ts", "version": "1.0.0", "exportaciones": ["ProyectoOrquestador", "PromptPadre"] },
    { "archivo": "audit.contract.ts", "version": "1.0.0", "exportaciones": ["AuditReport", "Hallazgo"] },
    { "archivo": "extensions.contract.ts", "version": "0.1.0", "exportaciones": ["Money", "SpatialRef"] }
  ]
}
```

### 3.7 `POST /projects/:id/audits`

**Request (local)**

```json
{ "fuente": { "tipo": "local", "rutaRaiz": "." }, "limiteArchivos": 5000 }
```

**Request (GitHub)**

```json
{
  "fuente": {
    "tipo": "github",
    "owner": "org",
    "repo": "inventario",
    "ref": "develop",
    "shaEsperado": "9c1f0a2b3d4e5f60718293a4b5c6d7e8f9012345"
  }
}
```

**Response `201`**

```json
{
  "auditId": "3f1c2a9e-7b4d-4a51-9c0e-2d6f8b1a4c77",
  "estado": "RECHAZADA",
  "resumen": { "total": 2, "blockers": 1, "majors": 1, "minors": 0, "infos": 0 },
  "sha": "9c1f0a2b3d4e5f60718293a4b5c6d7e8f9012345",
  "reportHash": "b1946ac92492d2347c6235b4d2611184a1c0e2f5d3b6a7c8e9f0123456789abc"
}
```

**Errores:** `409 SHA_MISMATCH`, `413 LIMIT_EXCEEDED`, `502 UPSTREAM_UNAVAILABLE`,
`422 CONTRACT_INVALID`.

### 3.8 `GET /audits/:auditId`

Devuelve `AuditReport` completo. Si supera 1 MB, `hallazgos` se pagina con `?cursor=`.

### 3.9 `POST /projects/:id/transitions`

**Request**

```json
{ "etapaDestino": "ETAPA_1B", "actor": "felipe", "auditId": "3f1c2a9e-..." }
```

**Response `200`**

```json
{ "etapaActual": "ETAPA_1B", "transicionId": "b7e6d5c4-...", "creadoEn": "2026-12-03T11:00:00.000Z" }
```

**`422 CONTRACT_INVALID`** si:

- hay auditorías `BLOCKER`/`MAJOR` abiertas para el SHA vigente,
- el SHA auditado no coincide con `ultimoShaValidado`,
- la transición no es adyacente (`ETAPA_1A → MVP_CERRADO` es inválida).

### 3.10 `POST /projects/:id/github/verify`

```json
{ "ref": "develop", "shaEsperado": "9c1f0a2b3d4e5f60718293a4b5c6d7e8f9012345" }
```

`200` con `{ "coincide": true, "shaRemoto": "..." }` o `409 SHA_MISMATCH`.

### 3.11 `/feedback`

**`POST /feedback`**

```json
{
  "tipo": "OBSOLESCENCIA",
  "ambito": "HERRAMIENTA",
  "impacto": "CONTRATO",
  "urgencia": "ALTA",
  "titulo": "zod 4 publica versión mayor incompatible",
  "descripcion": "La versión 4 elimina APIs usadas por los contratos actuales.",
  "evidencia": "https://github.com/colinhacks/zod/releases/tag/v4.0.0",
  "reglaId": null
}
```

**Response `201`**

```json
{
  "id": "c4d5e6f7-a8b9-4c0d-8e1f-2a3b4c5d6e7f",
  "estado": "NUEVA",
  "urgencia": "ALTA",
  "creadoEn": "2026-12-03T12:00:00.000Z"
}
```

**Errores:** `400 VALIDATION_ERROR` si falta evidencia, si `tipo = FALLO_AUDITORIA` sin `reglaId` o si el
título/descripción no cumplen longitud.

**`GET /feedback?estado=&urgencia=&ambito=`** devuelve lista paginada ordenada por `urgencia` y `creadoEn`.

**`POST /feedback/:id/triage`**

```json
{ "estado": "ACEPTADA", "motivo": "Breaking change confirmado en release notes", "owner": "felipe" }
```

`409 CONFLICT` si la señal ya fue triada. Estados permitidos: `ACEPTADA`, `DUPLICADA`, `DESCARTADA`.

### 3.12 `/radar`

**`GET /radar`** devuelve el snapshot vigente, idéntico en forma a `tech-radar.json`:

```json
{
  "version": "2026.12",
  "actualizadoEn": "2026-12-03",
  "entradas": [
    {
      "id": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
      "nombre": "zod",
      "versionObjetivo": "3.23.8",
      "estado": "ADOPTAR",
      "ambito": "HERRAMIENTA",
      "categoria": "contratos",
      "desde": "2026-12-03",
      "evidencia": "docs/adr/ADR-0002-typescript-zod.md",
      "scoreBp": 8500
    }
  ]
}
```

**`PATCH /radar/entries/:id`**

```json
{ "estado": "PROBAR", "scoreBp": 7800, "evidencia": "docs/decisiones/zod4.md" }
```

Solo se permiten transiciones del diagrama de estados (`docs/20` §7.2). Un salto inválido devuelve
`409 CONFLICT`; una entrada `RETIRAR` sin reemplazo devuelve `422 CONTRACT_INVALID`.

### 3.13 `/adaptations`

**`POST /adaptations`**

```json
{
  "signalIds": ["c4d5e6f7-a8b9-4c0d-8e1f-2a3b4c5d6e7f"],
  "radarEntryId": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
  "alcance": "CONTRATO",
  "plan": "1. Rama de prueba. 2. Actualizar contratos y tests. 3. Auditar. 4. Publicar versión major.",
  "rollback": "Fijar zod 3.23.8 y revertir el commit de contratos; < 1 hora.",
  "ventanaObservacionDias": 14,
  "owner": "felipe",
  "evidencia": "docs/20-sistema-retroalimentacion.md#16"
}
```

**Response `201`** con `estado: "PROPUESTA"`.

**`PATCH /adaptations/:id`**

```json
{ "estado": "VERIFICADA", "evidencia": "/audits/3f1c2a9e-..." }
```

Transiciones válidas: `PROPUESTA → APROBADA → EN_CURSO → VERIFICADA`, y desde cualquier estado no terminal a
`RECHAZADA` o `REVERTIDA`. `VERIFICADA` exige evidencia de auditoría; en caso contrario `422 CONTRACT_INVALID`.

## 4. Máquina de estados de etapa

```mermaid
stateDiagram-v2
    [*] --> ETAPA_1A
    ETAPA_1A --> ETAPA_1B
    ETAPA_1B --> MVP_CERRADO
    MVP_CERRADO --> ICEBOX_V2
```

Transiciones válidas únicamente entre estados adyacentes. Cualquier otra ⇒ `422`.

## 5. Paginación

```json
{
  "items": [ /* ... */ ],
  "nextCursor": "eyJpZCI6IjNmMWMyYTllIn0",
  "total": 42
}
```

- `cursor` es base64 de `{ id, creadoEn }`.
- `limit` default 20, máximo 100.
- Sin `nextCursor` cuando no hay más.

## 6. Códigos de estado

| Código | Uso |
| --- | --- |
| `200` | Lectura o actualización exitosa |
| `201` | Recurso creado (proyecto, auditoría) |
| `204` | Sin contenido (no usado en MVP) |
| `400` | Payload inválido |
| `404` | Recurso inexistente |
| `409` | Conflicto de versión o SHA |
| `413` | Límite excedido |
| `422` | Regla de negocio incumplida |
| `500` | Error interno |
| `502` | Dependencia externa caída |
| `503` | Servicio no disponible |

## 7. Ejemplo de error

```json
{
  "code": "SHA_MISMATCH",
  "message": "El SHA remoto no coincide con el esperado",
  "details": {
    "esperado": "9c1f0a2b3d4e5f60718293a4b5c6d7e8f9012345",
    "remoto": "1a2b3c4d5e6f708192a3b4c5d6e7f80912345678"
  }
}
```

## 8. OpenAPI

En Etapa 1B se genera `docs/openapi.yaml` a partir de los esquemas Zod (`zod-to-json-schema`). El archivo
generado es un artefacto de documentación, no la fuente de verdad: la fuente sigue siendo
`contracts/*.contract.ts`.

## 9. Pruebas de contrato HTTP

| Caso | Esperado |
| --- | --- |
| POST proyecto válido | 201 + body conforme a esquema |
| POST sin criterios | 400 `VALIDATION_ERROR` |
| PUT prompt con versión vieja | 409 `CONFLICT` |
| POST auditoría con SHA distinto | 409 `SHA_MISMATCH` |
| GET auditoría inexistente | 404 `NOT_FOUND` |
| Transición no adyacente | 422 `CONTRACT_INVALID` |
| Payload con campo extra | 400 (esquema `.strict()`) |
| Origen no permitido | 403 |
| Señal sin evidencia | 400 `VALIDATION_ERROR` |
| Señal `FALLO_AUDITORIA` sin `reglaId` | 400 |
| Triar dos veces la misma señal | 409 `CONFLICT` |
| Radar con `scoreBp` decimal | 400 |
| Transición de radar no permitida | 409 `CONFLICT` |
| Decisión sin `rollback` | 400 |
| Decisión `VERIFICADA` sin auditoría | 422 `CONTRACT_INVALID` |

## 10. Enlaces

- Contratos: [`06-contratos.md`](06-contratos.md)
- Modelo de datos: [`09-modelo-datos.md`](09-modelo-datos.md)
- Consola: [`11-consola-web.md`](11-consola-web.md)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
