# 18 — Manual Operativo

| Campo | Valor |
| --- | --- |
| Documento | `docs/18-manual-operativo.md` |
| Estado | Aprobado |
| Audiencia | Dupla (instalación, operación y soporte) |

---

## 1. Requisitos previos

| Herramienta | Versión | Verificación |
| --- | --- | --- |
| Node.js | 20 LTS | `node --version` |
| npm | 10+ | `npm --version` |
| Git | 2.40+ | `git --version` |
| PostgreSQL | 16 | `psql --version` |
| OpenCode CLI | última estable | `opencode --version` |
| Python (opcional, V2) | 3.11+ | `python --version` |

## 2. Instalación desde cero

### 2.1 Clonar y preparar

```bash
git clone https://github.com/<org>/proyecto-orquestador.git
cd proyecto-orquestador
git checkout develop
npm ci
```

### 2.2 Configurar variables de entorno

```bash
cp .env.example .env
```

Editar `.env` con valores reales. **Nunca** commitear este archivo.

| Variable | Obligatoria | Descripción |
| --- | --- | --- |
| `DATABASE_URL` | Sí | Cadena de conexión PostgreSQL |
| `GITHUB_TOKEN` | Sí (para auditoría remota) | Token de solo lectura |
| `GITHUB_API_BASE` | No | Default `https://api.github.com` |
| `ORQUESTADOR_READONLY` | Sí | Debe ser `1` |
| `ORQUESTADOR_TOOLSET` | Sí | `minimal` |
| `ORQUESTADOR_MAX_OUTPUT_BYTES` | No | Default `32768` |
| `PORT` | No | Default `3000` |

### 2.3 Preparar la base de datos

```bash
createdb orquestador
npm run db:migrate
npm run db:check
```

Si usas Docker:

```bash
docker run --name orquestador-pg \
  -e POSTGRES_USER=orquestador \
  -e POSTGRES_PASSWORD=orquestador \
  -e POSTGRES_DB=orquestador \
  -p 5432:5432 -d postgres:16
```

### 2.4 Compilar y arrancar

```bash
npm run build
npm run dev        # frontend + backend en desarrollo
```

- Consola: `http://localhost:5173`
- API: `http://127.0.0.1:3000/api`

### 2.5 Verificar

```bash
curl http://127.0.0.1:3000/api/health
npm run check
```

## 3. Comandos del proyecto

| Comando | Efecto |
| --- | --- |
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Compila backend y frontend |
| `npm run check` | Tipos + lint + tests |
| `npm test` | Tests en modo watch |
| `npm run db:migrate` | Aplica migraciones |
| `npm run db:rollback` | Revierte la última |
| `npm run db:seed` | Datos de ejemplo |
| `npm run db:check` | Verifica invariantes |
| `npm run audit:local` | Auditoría del propio repositorio |

## 4. Operación diaria

### 4.1 Antes de empezar

```bash
git checkout develop
git pull --ff-only
npm ci
npm run check
```

### 4.2 Durante el trabajo

```bash
git checkout -b feat/mi-modulo
# ... cambios ...
npm run check
git add -A
git commit -m "feat(modulo): descripción"
git push -u origin feat/mi-modulo
```

### 4.3 Antes del PR

- [ ] `npm run check` verde.
- [ ] Auditoría local sin `BLOCKER`.
- [ ] Documentación actualizada.
- [ ] `CHANGELOG.md` actualizado.

### 4.4 Cerrar una etapa

```bash
git checkout develop
git pull --ff-only
git checkout main
git merge --no-ff develop
git tag -a v0.2.0 -m "MVP cerrado"
git push origin main --tags
```

### 4.5 Revisión mensual del radar

Primer lunes hábil, 45 minutos (`docs/20` §12):

1. Abrir `/radar` y revisar `edadRadar`.
2. Triar las señales con SLA vencido.
3. Cerrar o actualizar decisiones en `EN_CURSO`.
4. Actualizar `tech-radar.json` por PR (nunca en caliente).
5. Registrar el acta con las decisiones del mes.

## 5. Uso de OpenCode

1. Abrir el proyecto en la raíz (donde está `opencode.json`).
2. Verificar que el servidor `orquestador-auditor` aparece habilitado.
3. Pedir `get_contracts` para confirmar que responde.
4. Trabajar con el prompt de arranque de `docs/00-master-blueprint.md` §9.
5. Al terminar, desconectar el servidor y validar con `npm run check`.

**Nunca** dar a OpenCode una tarea de V2 sin registrar antes la decisión.

## 6. Resolución de problemas

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| `ECONNREFUSED 5432` | PostgreSQL no corre | Iniciar servicio o contenedor |
| `password authentication failed` | `.env` incorrecto | Revisar `DATABASE_URL` |
| `401` en GitHub | Token inválido o expirado | Regenerar token read-only |
| `403` rate limit | Demasiadas consultas | Esperar o usar cache por SHA |
| MCP no aparece | `dist/` no compilado | `npm run build` |
| MCP arranca y muere | Ruta de `command` incorrecta | Verificar `./dist/mcp-bridges/audit-server.js` |
| `409 CONFLICT` al guardar prompt | Versión desactualizada | Recargar y reintentar |
| `409 SHA_MISMATCH` | El repo cambió | Re-verificar rama y SHA |
| Tests fallan solo en Windows | Rutas con `\` | Usar `path.posix` en comparaciones |
| `EACCES` al instalar | Permisos de npm | Evitar `sudo`; revisar prefijo |
| Puerto 3000 ocupado | Otro proceso | `PORT=3001 npm run dev` |
| Frontend no ve la API | Proxy mal configurado | Revisar `vite.config.ts` |
| `SYS-04` radar ausente | Falta `tech-radar.json` | Restaurar el snapshot versionado |
| Radar con más de 31 días | No se hizo la revisión mensual | Ejecutar §4.5 y actualizar el snapshot |
| Señal sin triaje | SLA vencido | Reasignar en `/senales` o descartar con motivo |

### 6.1 Diagnóstico rápido

```bash
node --version
npm --version
psql "$DATABASE_URL" -c "select 1"
curl -s http://127.0.0.1:3000/api/health
npm run check
```

Si el problema persiste **30 minutos**, aplicar la regla anti-bloqueo: detener, documentar y pedir llamada.

## 7. Seguridad operativa

- El token de GitHub debe tener **solo** permisos de lectura (`repo:read` o equivalente mínimo).
- Rotar el token cada 90 días o ante sospecha.
- No compartir `.env` por chat ni correo.
- Revisar `git log -p -- .env` para confirmar que nunca se versionó.
- Ejecutar `npm audit` antes de cada release.

## 8. Respaldos

| Qué | Cómo | Frecuencia |
| --- | --- | --- |
| Base de datos | `pg_dump orquestador > backup.sql` | Semanal |
| Configuración local | Copia segura de `.env` | Al cambiar |
| Repositorio | GitHub + remoto local | Continuo |

## 9. Actualización del proyecto

```bash
git checkout develop
git pull --ff-only
npm ci
npm run db:migrate
npm run check
```

Si una migración falla, **no** se edita a mano la base: se corrige la migración en una rama y se prueba
sobre una base limpia.

## 10. Contacto y escalamiento

| Situación | Acción |
| --- | --- |
| Duda de alcance | Rol A |
| Duda de infraestructura | Rol B |
| Bloqueo > 30 min | Llamada conjunta |
| Incidente de seguridad | Ambos, de inmediato |

## 11. Enlaces

- Gobernanza: [`02-gobernanza-proceso.md`](02-gobernanza-proceso.md)
- Etapas: [`12-etapa-1a-cimientos.md`](12-etapa-1a-cimientos.md) ·
  [`13-etapa-1b-nucleo.md`](13-etapa-1b-nucleo.md)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- MCP: [`08-mcp-interoperabilidad.md`](08-mcp-interoperabilidad.md)
