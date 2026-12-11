# Proyecto Orquestador 

**Plataforma de gobernanza arquitectónica para desarrollo de software asistido por IA.**

Este repositorio contiene, en su fase actual, **exclusivamente documentación**: el blueprint maestro, la
especificación de arquitectura, los contratos, las reglas de gobernanza, el plan de ejecución por etapas y
las plantillas de trabajo de la dupla. No hay código productivo todavía; la implementación arranca en la
Etapa 1A una vez aprobado este paquete documental.

| Campo | Valor |
| --- | --- |
| Identificador | `DOC-ARCH-ORQUESTADOR-V1` |
| Versión documental | `0.2.0` |
| Estado | Documento maestro aprobado / listo para Etapa 1A |
| Alcance activo | Horizonte 1 — MVP (Etapas 1A y 1B) |
| Fuera de alcance | Horizonte 2 — Versión 2 (Icebox), solo diseño de extensión |
| Idioma | Español (identificadores de código en inglés) |

---

## 1. Qué es este proyecto

Un ciclo determinista de gobernanza que impide que los agentes de IA inventen arquitectura. Se apoya en
cinco mecanismos:

1. **Prompt Padre versionado** — especificación central del proyecto antes de generar código.
2. **Contratos tipados (`/contracts`)** — única fuente de verdad para todo intercambio de datos.
3. **Constitución de agentes (`agents.md`)** — fronteras de carpetas, permisos y estándares técnicos.
4. **Interoperabilidad MCP controlada** — conexión estandarizada, solo lectura por defecto y aprobación
   humana antes de cualquier escritura.
5. **Retroalimentación y radar tecnológico** — la herramienta se adapta a versiones, CVE y tecnologías
   nuevas mediante un bucle trazable, sin auto-actualización.

## 2. Estado del proyecto

```
FASE ACTUAL        Documentación (este repositorio)
SIGUIENTE HITO     Etapa 1A — Cimientos, contratos y configuración base
HITO POSTERIOR     Etapa 1B — Motor de auditoría, GitHub read-only y consola web
BACKLOG            Horizonte 2 — Icebox / Versión 2
```

## 3. Mapa de documentación

### Núcleo

| Documento | Contenido |
| --- | --- |
| [`docs/00-master-blueprint.md`](docs/00-master-blueprint.md) | Blueprint maestro íntegro. Fuente de verdad del proyecto. |
| [`MASTER-BLUEPRINT-ORQUESTADOR.md`](MASTER-BLUEPRINT-ORQUESTADOR.md) | Alias raíz del blueprint (apunta al anterior, sin duplicar contenido). |
| [`agents.md`](agents.md) | Constitución del repositorio: fronteras, permisos y estándares. |
| [`docs/01-vision-alcance.md`](docs/01-vision-alcance.md) | Problema, propuesta de valor, alcance MVP vs V2, no-objetivos. |
| [`docs/02-gobernanza-proceso.md`](docs/02-gobernanza-proceso.md) | Roles, Git Flow, commits, anti-bloqueo, daily, QA cruzada. |
| [`docs/03-arquitectura.md`](docs/03-arquitectura.md) | Capas, fronteras, diagramas, flujos y puntos de extensión. |
| [`docs/04-stack-tecnologico.md`](docs/04-stack-tecnologico.md) | Stack MVP y stack reservado V2, con justificación. |
| [`docs/05-estructura-monorepo.md`](docs/05-estructura-monorepo.md) | Árbol oficial del monorepo y reglas de propiedad por carpeta. |

### Especificación técnica

| Documento | Contenido |
| --- | --- |
| [`docs/06-contratos.md`](docs/06-contratos.md) | Modelo formal de contratos, invariantes, versionado y extensiones V2. |
| [`docs/07-motor-auditoria.md`](docs/07-motor-auditoria.md) | Catálogo de reglas estáticas, severidades, algoritmo y determinismo. |
| [`docs/08-mcp-interoperabilidad.md`](docs/08-mcp-interoperabilidad.md) | `opencode.json`, `audit-server`, toolset mínimo y seguridad MCP. |
| [`docs/09-modelo-datos.md`](docs/09-modelo-datos.md) | Esquema PostgreSQL MVP y reservas PostGIS / contables V2. |
| [`docs/10-api-rest.md`](docs/10-api-rest.md) | Endpoints, códigos de estado, errores y paginación. |
| [`docs/11-consola-web.md`](docs/11-consola-web.md) | Pantallas, estados, flujos y criterios de UX de la consola. |

### Ejecución y control

| Documento | Contenido |
| --- | --- |
| [`docs/12-etapa-1a-cimientos.md`](docs/12-etapa-1a-cimientos.md) | Plan de ejecución detallado de la Etapa 1A. |
| [`docs/13-etapa-1b-nucleo.md`](docs/13-etapa-1b-nucleo.md) | Plan de ejecución detallado de la Etapa 1B. |
| [`docs/14-dod-qa.md`](docs/14-dod-qa.md) | Definition of Done, matriz de pruebas y checklist de QA. |
| [`docs/15-hoja-ruta-v2-icebox.md`](docs/15-hoja-ruta-v2-icebox.md) | Horizonte 2 completo, criterios de promoción desde el Icebox. |
| [`docs/16-riesgos-decisiones.md`](docs/16-riesgos-decisiones.md) | Registro de riesgos, supuestos y decisiones pendientes. |
| [`docs/17-glosario.md`](docs/17-glosario.md) | Vocabulario común del dominio y de la arquitectura. |
| [`docs/18-manual-operativo.md`](docs/18-manual-operativo.md) | Instalación, entorno, operación diaria y resolución de problemas. |
| [`docs/19-gobernanza-documental.md`](docs/19-gobernanza-documental.md) | Ciclo de vida de estos documentos, propiedad y revisión. |
| [`docs/20-sistema-retroalimentacion.md`](docs/20-sistema-retroalimentacion.md) | Bucle de señales, radar tecnológico, decisiones de adaptación y métricas. |

### Anexos

| Documento | Contenido |
| --- | --- |
| [`docs/adr/README.md`](docs/adr/README.md) | Índice de Architecture Decision Records. |
| [`docs/plantillas/`](docs/plantillas/) | Plantillas de Issue, Pull Request, daily, acta de cierre y ficha tecnológica. |
| [`docs/ejemplos/`](docs/ejemplos/) | Ejemplos no ejecutables de configuración y contratos. |
| [`CHANGELOG.md`](CHANGELOG.md) | Historial de hitos y versiones. |

## 4. Cómo leer este paquete

- **Si vas a implementar:** `agents.md` → `docs/06-contratos.md` → `docs/07-motor-auditoria.md` →
  `docs/12-etapa-1a-cimientos.md`.
- **Si vas a revisar calidad:** `docs/14-dod-qa.md` → `docs/02-gobernanza-proceso.md`.
- **Si vas a planificar negocio o alcance:** `docs/01-vision-alcance.md` →
  `docs/15-hoja-ruta-v2-icebox.md` → `docs/16-riesgos-decisiones.md`.
- **Si aparece una tecnología nueva o una CVE:** `docs/20-sistema-retroalimentacion.md`.
- **Si eres un agente de IA:** `docs/00-master-blueprint.md` (secciones 0 y 3) + `agents.md`.

## 5. Reglas de oro (resumen ejecutable)

1. Ningún módulo define sus propias interfaces de intercambio: se importan de `/contracts`.
2. `frontend` no importa código interno de `backend` ni accede a la base de datos.
3. Todo conector externo arranca en **solo lectura**; escribir exige aprobación humana explícita.
4. Dinero y contabilidad: prohibido `float`; se usa decimal exacto o enteros en centavos.
5. Toda entidad territorial declara `srid`/`epsg` desde el primer día.
6. Nadie hace merge de su propio Pull Request.
7. Si alguien lleva **30 minutos** bloqueado, se pide una llamada de 10–15 minutos.
8. Ninguna tecnología entra por un commit directo: entra por el bucle señal → decisión → radar (`docs/20`).

## 6. Convenciones

- Documentos en Markdown, un tema por archivo, enlazados desde este índice.
- Encabezados en español; nombres de archivo en `kebab-case`.
- Diagramas en Mermaid embebidos, sin dependencias externas.
- Toda decisión relevante se registra como ADR en `docs/adr/`.
- Toda afirmación de alcance debe poder rastrearse hasta `docs/00-master-blueprint.md`.

---

**Mantenido por:** Rol A (Felipe) — Arquitectura, Documentación, QA y Negocio.
**Revisado por:** Rol B — Ejecución Técnica e Infraestructura.
