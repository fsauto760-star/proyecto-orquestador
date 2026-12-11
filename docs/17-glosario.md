# 17 — Glosario

| Campo | Valor |
| --- | --- |
| Documento | `docs/17-glosario.md` |
| Estado | Vivo |
| Audiencia | Dupla, agentes de IA, nuevos integrantes |

---

## A

**ADR (Architecture Decision Record).** Documento corto que registra una decisión arquitectónica, sus
alternativas y consecuencias. Vive en `docs/adr/`.

**Adaptación.** Cambio planificado en contrato, regla, stack, datos, UI, proceso o seguridad, motivado por
una o más señales y registrado en `adaptation_decisions`.

**Agente.** Programa de IA que ejecuta tareas con herramientas. En este proyecto, OpenCode con sus skills.

**`agents.md`.** Constitución del repositorio: fronteras, permisos y estándares. Normativo, no informativo.

**Auditoría.** Ejecución del motor estático sobre un proyecto para producir un `AuditReport`.

**`audit-server`.** Servidor MCP local que expone contratos, reglas y ejecución de auditorías a OpenCode.

## B

**Bloqueante (`BLOCKER`).** Severidad máxima de un hallazgo. Impide el merge y la transición de etapa.

**Blueprint.** Documento maestro (`docs/00-master-blueprint.md`) que define visión, alcance y arquitectura.

## C

**Capa.** Nivel arquitectónico con responsabilidad y permisos propios: gobernanza, frontend, backend,
mcp-bridges, tests.

**Contrato.** Definición tipada y validable de una estructura que cruza una frontera. Fuente única de verdad.

**CRS (Coordinate Reference System).** Sistema de referencia de coordenadas. Se identifica con EPSG.

**`contracts/`.** Carpeta que contiene todos los contratos del proyecto.

## D

**Decimal exacto.** Representación numérica sin error binario, usada para dinero. En el MVP: enteros en
centavos; en V2: `Decimal` / `NUMERIC(18,4)`.

**Determinismo.** Propiedad por la cual la misma entrada produce exactamente la misma salida.

**DoD (Definition of Done).** Lista de verificación obligatoria antes de cerrar una tarea.

**DoR (Definition of Ready).** Condiciones que un Issue debe cumplir antes de entrar a desarrollo.

## E

**EPSG.** Código numérico que identifica un CRS. Ejemplos: `4326` (WGS 84), `9377` (MAGNA-SIRGAS /
Origen-Nacional).

**Etapa.** Estado del proyecto: `ETAPA_1A`, `ETAPA_1B`, `MVP_CERRADO`, `ICEBOX_V2`.

## F

**Frontera.** Límite entre capas que define qué puede importar o invocar cada una.

**Fixture.** Repositorio o conjunto de archivos mínimo usado en pruebas del auditor.

**Ficha tecnológica.** Documento que evalúa una tecnología candidata: problema, alternativas, compatibilidad,
madurez, seguridad, licencia, costo y reversibilidad.

## H

**Hallazgo.** Resultado individual de una auditoría: regla, severidad, archivo, línea, mensaje, evidencia.

**Hardware budget.** Límites de RAM, tiempo y archivos que un componente debe respetar.

## I

**Icebox.** Backlog de ideas fuera del alcance del MVP, documentado y priorizado pero no implementado.

**Inmutabilidad.** Propiedad de un objeto o registro que no puede modificarse; una corrección crea una
versión nueva.

## M

**MCP (Model Context Protocol).** Protocolo estándar para que un agente consulte herramientas y datos.

**Mini-sync.** Reunión breve (15 min) para destrabar una duda técnica o de alcance.

## P

**Prompt Padre.** Especificación central versionada del proyecto: propósito, reglas y criterios.

**PostGIS.** Extensión espacial de PostgreSQL. Reservada para V2.

**Puntos base (`bp`).** Unidad entera de 0 a 10 000 usada para el score tecnológico; evita aritmética de punto
flotante. `8 500 bp` equivale a 85 %.

## R

**`reportHash`.** SHA-256 del reporte de auditoría serializado de forma canónica. Prueba de determinismo.

**Radar tecnológico.** Snapshot versionado (`tech-radar.json`) con el estado de cada tecnología:
`ADOPTAR`, `PROBAR`, `EVALUAR`, `MANTENER` o `RETIRAR`.

**Read-only.** Modo de operación que permite leer pero no escribir. Por defecto en todo conector externo.

**Rollback.** Procedimiento documentado para volver al estado anterior de una adaptación. Es obligatorio antes
de aprobarla.

## S

**Severidad.** Clasificación de un hallazgo: `BLOCKER`, `MAJOR`, `MINOR`, `INFO`.

**Señal.** Registro de una fricción, obsolescencia, vulnerabilidad, tecnología nueva o cambio normativo. Es la
entrada del bucle de retroalimentación.

**SLA de triaje.** Plazo máximo para clasificar una señal según su urgencia: 72 h (`CRITICA`), 5 días (`ALTA`),
10 días (`NORMAL`), 30 días (`BAJA`).

**SHA.** Hash de commit de Git. Se usa para verificar que se auditó exactamente el código registrado.

**SI (Sistema Internacional).** Sistema de unidades usado en magnitudes físicas: metro, kilogramo, segundo,
julio.

**Skill (`SKILL.md`).** Documento que instruye a un agente sobre cómo ejecutar una tarea especializada.

**SRID.** Identificador numérico de un sistema de referencia espacial dentro de una base de datos.

**stdio.** Transporte de entrada/salida estándar usado por servidores MCP locales.

## T

**Toolset.** Conjunto de herramientas que un servidor MCP expone. `minimal` reduce el consumo de contexto.

**Transición.** Cambio de etapa de un proyecto, registrado con auditoría y actor.

## V

**V2 / Horizonte 2.** Versión posterior al MVP: descubrimiento, skills, contabilidad, geomática, visores.

**Vectorización.** Ejecución de operaciones sobre arreglos completos en lugar de bucles por elemento.

**Ventana de observación.** Periodo mínimo tras aplicar una adaptación antes de declararla verificada: 7 días
para `PROBAR`, 14 para `ADOPTAR`.

## W

**WGS 84.** Sistema geodésico global, `EPSG:4326`. CRS por defecto del proyecto.

---

## Siglas

| Sigla | Significado |
| --- | --- |
| ACID | Atomicity, Consistency, Isolation, Durability |
| ADR | Architecture Decision Record |
| API | Application Programming Interface |
| CRS | Coordinate Reference System |
| CVE | Common Vulnerabilities and Exposures |
| DoD | Definition of Done |
| DoR | Definition of Ready |
| EPSG | European Petroleum Survey Group (códigos de CRS) |
| MCP | Model Context Protocol |
| MVP | Minimum Viable Product |
| PR | Pull Request |
| SHA | Secure Hash Algorithm |
| SI | Système International d'Unités |
| SLA | Service Level Agreement |
| SRID | Spatial Reference Identifier |
| SSOT | Single Source of Truth |
| UI | User Interface |
| UUID | Universally Unique Identifier |
