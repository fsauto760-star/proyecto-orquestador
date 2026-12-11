# 04 — Stack Tecnológico

| Campo | Valor |
| --- | --- |
| Documento | `docs/04-stack-tecnologico.md` |
| Deriva de | Blueprint §4 |
| Estado | Aprobado |
| Audiencia | Dupla, agentes de IA |

---

## 1. Regla de selección

Una tecnología entra al MVP solo si cumple las cuatro condiciones:

1. Resuelve una necesidad **del Horizonte 1**.
2. Tiene soporte activo y licencia compatible.
3. No exige infraestructura que la dupla no pueda operar en local.
4. Se puede retirar sin reescribir el núcleo (bajo acoplamiento).

Todo lo demás es stack reservado y vive en el Icebox.

## 2. Stack activo — Horizonte 1

| Capa | Tecnología | Versión mínima | Uso concreto | Justificación |
| --- | --- | --- | --- | --- |
| Runtime | Node.js | 20 LTS | Backend, MCP, tooling | Ecosistema único con el frontend, `fetch` nativo |
| Lenguaje | TypeScript | 5.4 | Todo el código | Tipado estructural, contratos verificables |
| Contratos | Zod | 3.x | Validación en runtime | Un solo esquema produce tipo + validador |
| Frontend | React | 18 | Consola web | Componentización, ecosistema maduro |
| Bundler | Vite | 5 | Dev server y build | Arranque rápido, configuración mínima |
| Estilos | Tailwind CSS | 3.4 | UI | Utilidades sin CSS huérfano |
| Backend HTTP | Fastify o Express | 4.x | API REST | Madurez; decisión final en 1B (ver ADR pendiente) |
| Base de datos | PostgreSQL | 16 | Persistencia | ACID, JSONB, ruta natural a PostGIS |
| Cliente DB | `pg` | 8.x | Consultas parametrizadas | Sin ORM en MVP: SQL explícito y auditable |
| Pruebas | Vitest | 1.x | Unitarias e integración | Velocidad, compatible con Vite |
| MCP | `@modelcontextprotocol/sdk` | última estable | Servidor stdio | Implementación de referencia |
| GitHub | REST API v3 (`fetch`) | — | Lectura de árboles/SHAs | Sin SDK pesado |
| Python | Python | 3.11+ | Solo scripts auxiliares | Reservado para V2 científica |
| Control de versiones | Git + GitHub | — | Flujo de trabajo | Ya definido en gobernanza |

### 2.1 Por qué no ORM en el MVP

El MVP tiene 6–8 tablas y consultas simples. Un ORM añade una capa que oculta el SQL y complica la auditoría
de consultas. Se usa `pg` con consultas parametrizadas y migraciones SQL versionadas. Si el modelo crece en
V2, se evalúa un query builder (Kysely) antes que un ORM completo.

### 2.2 Por qué Zod y no solo TypeScript

TypeScript desaparece en runtime. Un contrato que solo existe en tipos no protege contra un JSON malformado
que llega por HTTP o por MCP. Zod da la misma definición en compilación y en ejecución, y permite derivar
JSON Schema para documentación.

## 3. Stack reservado — Horizonte 2

| Capa | Tecnología | Se activa cuando |
| --- | --- | --- |
| Contratos científicos | Pydantic v2 | Existan contratos con unidades SI o CRS |
| Backend científico | FastAPI | Se requiera cálculo numérico o espacial |
| Cálculo numérico | NumPy, SciPy | Haya álgebra, optimización o simulación |
| Aritmética exacta | `decimal` (Python) / `NUMERIC(18,4)` | Se active el módulo contable |
| Geomática | PyProj, Shapely | Se manipulen geometrías o reproyecciones |
| Nubes de puntos | PDAL, Laspy | Se procesen LAS/LAZ |
| 3D | Open3D | Se requiera malla, registro o reconstrucción |
| Espacial en BD | PostGIS + índices GiST | Se persistan geometrías |
| Visores | Three.js, MapLibre GL | Se necesite visualización técnica |
| Parsers de alto rendimiento | Rust (binarios stdio) | El parsing en Node exceda el presupuesto de tiempo/RAM |
| Skills automáticas | Generador `SKILL.md` | Exista el módulo de descubrimiento |

**Regla de activación:** ninguna tecnología reservada se instala "para tenerla". Se activa con un ADR que
justifique el costo operativo.

## 4. Alternativas evaluadas y descartadas

| Alternativa | Por qué se descartó en el MVP |
| --- | --- |
| NestJS | Estructura impuesta y más pesada de lo necesario para 5–8 endpoints |
| Prisma / Drizzle | Ocultan SQL; el MVP prioriza consultas auditables |
| GraphQL | Sobrecarga de esquema y tooling para un cliente único |
| Next.js | SSR innecesario; la consola es una SPA local |
| MongoDB | El dominio es relacional y se proyecta espacial/contable |
| Python en el backend MVP | Duplicaría runtime; se reserva para V2 científica |
| Rust en el MVP | Costo de compilación y toolchain no justificado aún |
| Docker obligatorio | Añade fricción en Windows; opcional para PostgreSQL |
| Monorepo con Turborepo/Nx | Complejidad de build para dos paquetes |

## 5. Requisitos del entorno

| Requisito | Mínimo | Recomendado |
| --- | --- | --- |
| SO | Windows 10, macOS 12, Ubuntu 22.04 | Windows 11 / macOS 14 |
| CPU | 2 núcleos | 4 núcleos |
| RAM | 8 GB | 16 GB |
| Disco | 5 GB libres | 20 GB libres |
| Node.js | 20 LTS | 20 LTS |
| PostgreSQL | 16 | 16 |
| Git | 2.40 | Última estable |
| OpenCode CLI | Última estable | Última estable |

## 6. Convenciones de dependencias

- Versiones fijadas en `package-lock.json`; nada de rangos abiertos en producción.
- Una dependencia nueva requiere: justificación en el PR, licencia verificada, ausencia de CVE crítica.
- Toda dependencia nueva se registra en `tech-radar.json` en el mismo PR (`DEP-02`).
- Ninguna dependencia se actualiza automáticamente: el cambio pasa por el bucle de `docs/20`.
- Dependencias de desarrollo separadas de producción (`devDependencies`).
- Prohibido instalar paquetes globales como requisito del proyecto; todo va en `package.json`.

## 7. Presupuesto de recursos (objetivo MVP)

| Recurso | Presupuesto | Verificación |
| --- | --- | --- |
| RAM del backend en reposo | < 150 MB | Medición con `process.memoryUsage()` |
| RAM durante auditoría de 1 000 archivos | < 256 MB | Benchmark en `tests/auditor/` |
| Tiempo de auditoría de 1 000 archivos | < 5 s | Benchmark |
| Tamaño del bundle frontend | < 500 KB gzip | `vite build --report` |
| Respuesta MCP | < 32 KB | Test de truncado |
| Consultas DB | < 50 ms p95 | Log de consultas lentas |

## 8. Enlaces

- Estructura de carpetas: [`05-estructura-monorepo.md`](05-estructura-monorepo.md)
- Decisiones: [`adr/`](adr/)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Rendimiento y hardware: [`15-hoja-ruta-v2-icebox.md`](15-hoja-ruta-v2-icebox.md)
