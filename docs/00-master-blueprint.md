# MASTER BLUEPRINT — Proyecto Orquestador

## Arquitectura, Gobernanza y Hoja de Ruta Integral

| Campo | Valor |
| --- | --- |
| Identificador | `DOC-ARCH-ORQUESTADOR-V1` |
| Estado | Documento Maestro de Contexto e Ingesta Técnica |
| Destinatarios | OpenCode CLI (Motor de Orquestación + Skills Activas) y Dupla de Ingeniería |
| Roles | Rol A: Felipe — Arquitectura, Documentación, QA y Negocio · Rol B: Ejecución Técnica y Desarrollo |
| Control de alcance | Separación estricta entre Horizonte 1 (MVP — Etapas 1A y 1B) y Horizonte 2 (Backlog Icebox / Versión 2 — Post-MVP) |
| Autoridad | Este documento prevalece sobre cualquier otro documento del repositorio en caso de conflicto |

> **Nota de uso:** este archivo es la fuente de verdad. Los documentos `01` a `20` de `docs/` lo
> descomponen y detallan; si una discrepancia aparece, se corrige el documento derivado, nunca el
> blueprint, salvo decisión explícita registrada como ADR.

---

## 0. Directivas de Ingesta para OpenCode

Instrucciones para el agente. Si estás leyendo este documento dentro de una sesión de OpenCode con
múltiples perfiles `SKILL.md` cargados (Matemática, Física, Geomática, Teórica, Optimización de Hardware,
Integración MCP), aplica las siguientes directivas de procesamiento **antes** de proponer código o
arquitectura:

1. **Respeto a la Frontera de Alcance (MVP vs. V2).** Toda implementación inmediata debe limitarse al
   Horizonte 1 (MVP: Etapas 1A y 1B). No generes código productivo correspondiente al Horizonte 2 salvo
   que se solicite explícitamente; en su lugar, diseña interfaces, contratos vacíos y puntos de extensión
   limpios en el MVP para que la evolución futura encaje sin refactorizaciones destructivas.
2. **Activación Cruzada de Skills.** Utiliza las skills activas para auditar y enriquecer el diseño:
   - *Lógica Matemática y Teórica*: modelos formales de validación de contratos, grafos de dependencias
     entre capas y aritmética exacta sin errores de redondeo.
   - *Ingeniería Geomática y Física*: metadatos espaciales (CRS/EPSG), unidades del Sistema Internacional
     (SI) y estructuras de datos preparadas para la Versión 2.
   - *Optimización con base al Hardware*: servidores MCP locales (stdio), parsers y consultas con bajo
     consumo de RAM y mínima saturación de la ventana de contexto.
3. **Subordinación a Contratos y Fronteras.** Toda propuesta técnica debe respetar la regla de
   **Contratos Primero** (`/contracts`) y la separación estricta entre capas definida en `agents.md`.
4. **Prohibición de sobre-ingeniería.** Si una capacidad no está en el Horizonte 1, no se implementa: se
   documenta como punto de extensión y se mueve al Icebox V2.
5. **Trazabilidad.** Toda propuesta debe indicar qué regla del blueprint la autoriza y qué documento la
   detalla.
6. **Adaptación controlada.** Ante una tecnología, versión, norma o vulnerabilidad nueva, no improvises ni
   actualices automáticamente: registra una señal y sigue el bucle de `docs/20`. El motor es estable; el
   conocimiento tecnológico es dato versionado.

---

## 1. Visión del Producto y Problema que Resuelve

**Proyecto Orquestador** es una plataforma de gobernanza arquitectónica diseñada para dirigir el
desarrollo de software asistido por inteligencia artificial.

En los flujos tradicionales con agentes de IA, la falta de restricciones suele provocar:

- mezcla de responsabilidades entre Frontend y Backend,
- invención de estructuras de datos incompatibles,
- consumo excesivo de recursos,
- deuda técnica difícil de auditar.

El sistema resuelve este problema mediante un **ciclo determinista** gobernado por cinco mecanismos:

| Mecanismo | Función |
| --- | --- |
| **Prompt Padre versionado** | Especificación central que define propósito, reglas de negocio y límites del proyecto antes de generar código. |
| **Contratos tipados (`/contracts`)** | Esquemas estrictos que actúan como única fuente de verdad para cualquier intercambio de datos entre módulos. |
| **Constitución de agentes (`agents.md`)** | Reglas explícitas sobre fronteras de carpetas, permisos de lectura/escritura y estándares técnicos que los agentes locales deben obedecer. |
| **Interoperabilidad controlada vía MCP** | Conexión estandarizada mediante Model Context Protocol hacia herramientas externas (GitHub, motores espaciales/científicos, CAD/EDA), operando por defecto en solo lectura y con aprobación humana obligatoria antes de cualquier sincronización. |
| **Retroalimentación y radar tecnológico** | Bucle controlado que convierte señales (CVE, versiones, normas, fricción) en decisiones trazables con plan y rollback, manteniendo el conocimiento tecnológico como dato versionado. |

---

## 2. Gobernanza Humana y Protocolo Operativo de la Dupla

Metodología de acompañamiento mutuo entre dos roles complementarios con carga equilibrada (~50% / ~50%).

### 2.1 Matriz de Roles y Balance de Responsabilidades

| Dimensión operativa | Rol A: Felipe (Arquitectura, Información, QA y Negocio) | Rol B: Compañero (Ejecución Técnica e Infraestructura) | Mecanismo de sincronía |
| --- | --- | --- | --- |
| **Definición y alcance** | Traduce ideas en especificaciones, define reglas de negocio, redacta contratos en `/contracts` y filtra ideas extra hacia el Backlog Icebox V2. | Evalúa viabilidad técnica, propone la estructura interna del código y alerta sobre complejidad computacional oculta. | Mini-sync de 15 min ante dudas técnicas o de alcance. |
| **Entorno y orquestación** | Redacta las directivas de `agents.md`, define criterios de aceptación y prepara documentos técnicos de referencia. | Configura `opencode.json`, levanta servidores MCP locales (stdio), gestiona `.env` y prepara la infraestructura. | Validación conjunta del entorno antes de iniciar cada etapa. |
| **Desarrollo y código** | Prepara casos de prueba, datos de validación y actualiza `docs/` y `CHANGELOG.md` en paralelo. | Crea ramas desde `develop`, desarrolla módulos limpios en `/src` apoyado en OpenCode y escribe pruebas unitarias. | Propuesta técnica breve (3 líneas) antes de codificar módulos complejos. |
| **Control de calidad (QA)** | Descarga el Pull Request, ejecuta pruebas de casos borde, verifica cumplimiento de contratos y aprueba merges. | Corrige los hallazgos reportados en el PR y resuelve conflictos de Git. | Nadie hace merge de su propio PR; doble filtro obligatorio. |

### 2.2 Estándares de GitHub y Reglas de Convivencia Técnica

**Estrategia de ramas (Git Flow simplificado):**

- `main`: producción estable; protegida contra commits directos; alimentada únicamente desde `develop` al
  cerrar un hito.
- `develop`: rama principal de integración donde convergen las funcionalidades validadas.
- Ramas de trabajo (nacen siempre de `develop`): `feat/<modulo>`, `fix/<error>`, `docs/<seccion>`,
  `refactor/<mejora>`.

**Commits semánticos:** prefijos obligatorios `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`.

**Regla anti-bloqueo (30 minutos):** si cualquiera de los integrantes permanece más de 30 minutos atascado
en un error de entorno, contrato o integración MCP, detiene la búsqueda individual y solicita una llamada
rápida de 10–15 minutos para destrabarlo en conjunto.

**Daily check-in asíncrono:** reporte diario breve de tres puntos en el canal del equipo:
(1) qué se cerró ayer, (2) qué contrato/rama se trabaja hoy, (3) bloqueos o riesgos detectados.

---

## 3. Arquitectura del Sistema y Fronteras de Capas

La arquitectura separa la gobernanza, la orquestación de agentes, la interoperabilidad MCP y la ejecución
del producto. Las funcionalidades avanzadas de la Versión 2 se conectan mediante interfaces desacopladas sin
alterar el núcleo del MVP.

```mermaid
flowchart TD
    classDef human fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#fff
    classDef gov fill:#4c1d95,stroke:#a78bfa,stroke-width:2px,color:#fff
    classDef mcp fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#fff
    classDef mvp fill:#1e3a8a,stroke:#60a5fa,stroke-width:2px,color:#fff
    classDef v2 fill:#374151,stroke:#9ca3af,stroke-width:2px,stroke-dasharray: 5 5,color:#e5e7eb

    DUPLA["👨‍💻 Dupla de Ingeniería<br/>Rol A (Felipe: Arq/Docs/QA) + Rol B (Dev/Infra)"]:::human --> PP["📜 Prompt Padre + Criterios de Aceptación"]:::gov

    subgraph CAPA_GOBERNANZA ["Capa de Gobernanza Arquitectónica"]
        AG["🛡️ agents.md<br/>(Reglas de Frontera entre Capas)"]:::gov
        CT["📐 /contracts<br/>(Contratos TypeScript Inmutables)"]:::gov
        SK["🧠 .agents/skills/<br/>(Base en MVP | Generador Automático en V2)"]:::gov
    end

    PP --> AG
    PP --> CT
    AG <--> OC["⚡ OpenCode CLI<br/>(Motor de Ejecución en Terminal)"]:::mvp
    CT <--> OC
    SK <--> OC

    subgraph CAPA_MCP ["Capa de Interoperabilidad MCP (opencode.json)"]
        M_AUD["🔌 MCP Auditor Local (stdio)<br/>Validación de Contratos y Capas [MVP]"]:::mcp
        M_GH["🔍 MCP GitHub Read-Only<br/>Control SHA y Descubrimiento [MVP/V2]"]:::mcp
        M_EXT["🛠️ MCP Especializados (stdio/remote)<br/>Geomática, Física, Parsers Rust, EDA [V2]"]:::mcp
    end

    OC <--> M_AUD
    OC <--> M_GH
    OC <--> M_EXT

    subgraph NUCLEO_MVP ["Núcleo Activo — Horizonte 1 (MVP: Etapas 1A y 1B)"]
        API["⚙️ Backend Core (API & Motor de Auditoría)"]:::mvp
        UI["🖥️ Consola Web (Gestión Prompt Padre & Auditoría)"]:::mvp
        DB[("🗄️ PostgreSQL<br/>Proyectos, Contratos y Logs SHA")]:::mvp
    end

    M_AUD --> API
    M_GH --> API
    API <--> UI
    API <--> DB

    subgraph HORIZONTE_V2 ["Horizonte 2 — Backlog Icebox (Versión 2 Post-MVP)"]
        V2_SK["🤖 Generador SKILL.md (GitHub + Ciencia/Geomática)"]:::v2
        V2_FIN["💰 Módulo Empresarial, Contable (Decimal) y Logístico"]:::v2
        V2_GEO["🌍 Motor Espacial/Físico (PostGIS, PyProj, Open3D)"]:::v2
    end

    NUCLEO_MVP -.->|"Hooks de Extensión Limpios"| HORIZONTE_V2
```

### Leyes Fundamentales de `agents.md` (Constitución del Repositorio)

1. **Contratos Primero.** Ningún módulo en `src/frontend/` o `src/backend/` puede definir interfaces de
   intercambio propias; toda estructura de entrada/salida debe importarse desde `/contracts`.
2. **Aislamiento estricto de capas.** La capa `frontend` tiene prohibido importar código interno de
   `backend` o consultar directamente la base de datos; toda comunicación ocurre a través de los endpoints
   definidos en los contratos.
3. **Operación externa en solo lectura por defecto.** Todo conector MCP o servicio hacia GitHub inicia con
   permisos de lectura (`READONLY=1`, `githubReadOnlyService`) y exige confirmación explícita humana antes
   de escribir o sincronizar cambios.
4. **Higiene numérica y espacial (preparación para V2).** Queda prohibido utilizar tipos de punto flotante
   binario (`float`) para representar valores monetarios o contables (se emplea aritmética decimal exacta o
   enteros en centavos), y toda entidad con componente territorial debe reservar un campo explícito para su
   código de sistema de referencia (`srid` / `epsg`).

---

## 4. Stack Tecnológico Unificado (MVP vs. Versión 2)

El stack separa las tecnologías ligeras necesarias para construir y validar el MVP de las herramientas
especializadas reservadas para la Versión 2.

| Capa del sistema | Stack activo — Horizonte 1 (MVP: 1A y 1B) | Stack reservado — Horizonte 2 (V2 / Icebox) | Justificación técnica |
| --- | --- | --- | --- |
| **Orquestación IA** | OpenCode CLI, `opencode.json`, `agents.md` | Estándar Agent Skills (`.agents/skills/*/SKILL.md`) | Ejecución controlada en terminal con aislamiento de contexto (`TOOLSET=minimal`). |
| **Protocolo MCP** | Model Context Protocol (stdio local y HTTP/SSE remoto) | Servidores MCP especializados (parsers binarios en Rust, puentes CAD/EDA) | Interoperabilidad estándar sin acoplar herramientas externas al núcleo. |
| **Contratos** | TypeScript + Zod / JSON Schema | Pydantic v2 + metadatos de unidades SI y CRS/EPSG | Validación en tiempo de compilación y ejecución desde una única fuente. |
| **Backend y motores** | Node.js (TypeScript) y Python 3.11+ (venv) | FastAPI, NumPy, SciPy, Decimal | Rapidez para puentes MCP en MVP y potencia científica/contable exacta en V2. |
| **Geomática y 3D** | Interfaces reservadas en `/contracts` | PyProj, Shapely, PDAL/Laspy, Open3D | Rigor geodésico (EPSG:4326 / EPSG:9377), topología OGC y nubes de puntos LAS/LAZ. |
| **Persistencia** | PostgreSQL 16 + GitHub API (control SHA) | PostGIS (índices GiST) + libro contable ACID (`NUMERIC(18,4)`) | Integridad relacional en MVP y soporte espacial/contable nativo en V2. |
| **Interfaz web** | React 18 + TypeScript + Vite + Tailwind CSS | Three.js / MapLibre GL (visores técnicos) | Consola ligera y modular para gestionar el Prompt Padre, contratos y auditorías. |

---

## 5. Estructura Oficial del Monorepo

Unifica los estándares del manual operativo de la dupla con los directorios exigidos por Proyecto
Orquestador y OpenCode.

```text
proyecto-orquestador/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── feature-contrato.md      # Plantilla de requerimiento con contrato y criterios
│   │   └── bug-qa.md                # Plantilla de reporte de fallos en QA
│   └── pull_request_template.md     # Lista de verificación obligatoria antes de merge
├── .agents/
│   └── skills/                      # Carpeta estándar (estructura base en MVP; activa en V2)
│       └── .gitkeep
├── contracts/                       # [MVP] Única fuente de verdad (Single Source of Truth)
│   ├── project.contract.ts          # Esquema de proyecto, Prompt Padre y estados de etapa
│   ├── audit.contract.ts            # Esquema de auditoría cruzada de capas y hashes SHA
│   └── extensions.contract.ts       # Interfaces reservadas para Skills V2 y módulo contable
├── src/
│   ├── frontend/                    # [MVP] Consola web (React + TypeScript + Tailwind)
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/                # Clientes HTTP tipados contra /contracts
│   ├── backend/                     # [MVP] API y motor de validación arquitectónica
│   │   ├── auditor/                 # Verificador de fronteras de capas y contratos
│   │   ├── github-service/          # Cliente GitHub en solo lectura (control SHA)
│   │   └── api/                     # Endpoints REST validados con Zod
│   └── mcp-bridges/                 # [MVP] Servidores MCP locales (comunicación stdio)
│       └── audit-server.ts          # Servidor MCP para inspección segura desde OpenCode
├── tests/
│   ├── contracts/                   # Pruebas de validación de esquemas
│   └── auditor/                     # Pruebas de casos borde y violaciones de frontera
├── docs/
│   ├── arquitectura.md              # Diagramas de sistema, decisiones técnicas (ADRs)
│   ├── reglas-negocio.md            # Reglas de gobernanza, alcance MVP vs V2
│   └── manual-usuario.md            # Guía de instalación, entorno y operación
├── agents.md                        # [MVP] Constitución de reglas para OpenCode y agentes IA
├── opencode.json                    # [MVP] Configuración estándar de servidores MCP
├── .env.example                     # Plantilla documentada de variables de entorno
├── .gitignore                       # Exclusión de node_modules, .venv, .env, dist
├── CHANGELOG.md                     # Historial de versiones e hitos cerrados
└── README.md                        # Portada del proyecto y guía de arranque rápido
```

> **Nota:** la carpeta `docs/` del blueprint original listaba tres archivos. Este paquete documental la
> expande a `docs/00-…` … `docs/19-…` manteniendo los tres documentos originales como secciones
> equivalentes (`03-arquitectura.md`, `02-gobernanza-proceso.md`, `18-manual-operativo.md`).

---

## 6. Especificación Detallada — Horizonte 1 (MVP: Etapas 1A y 1B)

El MVP concentra todos los esfuerzos actuales de la dupla para entregar un núcleo funcional, probado y
desplegable.

### 6.1 Etapa 1A: Cimientos, Contratos y Configuración Base

**Objetivo:** establecer el repositorio gobernado, las reglas de frontera y los contratos tipados antes de
construir lógica de negocio.

**Entregables:**

- Repositorio inicializado con ramas `main` y `develop`, plantillas de Issues/PR y archivo `agents.md`.
- Archivo `opencode.json` en la raíz configurado bajo el esquema estricto de OpenCode (clave raíz `mcp`,
  `type: "local"`, `command` como array y variables aisladas en `environment`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "orquestador-auditor": {
      "type": "local",
      "command": [
        "node",
        "./dist/mcp-bridges/audit-server.js"
      ],
      "environment": {
        "ORQUESTADOR_READONLY": "1",
        "ORQUESTADOR_TOOLSET": "minimal"
      },
      "enabled": true
    }
  }
}
```

- Esquemas iniciales en `/contracts` (ejemplo de contrato base en TypeScript):

```ts
// contracts/project.contract.ts
export type EtapaProyecto = 'ETAPA_1A' | 'ETAPA_1B' | 'ICEBOX_V2';

export interface ReglaFrontera {
  capaOrigen: 'frontend' | 'backend' | 'mcp-bridges';
  rutasProhibidas: string[];
  descripcion: string;
}

export interface ProyectoOrquestador {
  id: string;
  nombre: string;
  repositorioUrl: string;
  ramaActiva: string;
  ultimoShaValidado: string;
  promptPadre: string;
  etapaActual: EtapaProyecto;
  reglasFrontera: ReglaFrontera[];
}
```

### 6.2 Etapa 1B: Motor de Auditoría Cruzada, GitHub Read-Only y Consola Web

**Objetivo:** implementar el ciclo completo de validación arquitectónica y visualización web.

**Entregables:**

- **Motor Auditor de Capas** (`src/backend/auditor/`): analiza las importaciones y rutas de archivos en un
  proyecto destino para detectar violaciones a `agents.md` (por ejemplo, si `frontend` importa directamente
  desde `backend`) y reporta hallazgos estructurados según `audit.contract.ts`.
- **Servicio GitHub en solo lectura** (`githubReadOnlyService`): consulta árboles de archivos, ramas y
  hashes SHA mediante la API de GitHub sin permisos de escritura destructiva, exigiendo confirmación humana
  y verificación de SHA antes de cualquier sincronización.
- **Servidor MCP Local** (`src/mcp-bridges/audit-server.ts`): expone herramientas ligeras por stdio para que
  OpenCode consulte los contratos vigentes y ejecute auditorías locales sin saturar su ventana de contexto.
- **Consola Web MVP** (`src/frontend/`): interfaz en React + TypeScript + Tailwind CSS para editar el Prompt
  Padre, visualizar los contratos activos, revisar reportes de auditoría y gestionar el paso entre etapas.

---

## 7. Especificación de Evolución — Horizonte 2 (Backlog Icebox / Versión 2)

Todas las capacidades avanzadas ideadas para la herramienta quedan documentadas aquí como hoja de ruta
futura (post-MVP). Su inclusión permite que OpenCode conozca el destino final del sistema y diseñe
interfaces preparadas sin comprometer la entrega del MVP.

### 7.1 Módulo de Descubrimiento en GitHub y Generación de Skills (V2)

Este módulo prepara el terreno técnico antes de programar cada nueva funcionalidad, evitando reinventar
soluciones probadas e inyectando rigor científico a los agentes locales.

**Pilar 1A — Rastreador de Soluciones en GitHub (Buscador):**

- Consulta la API de GitHub en modo lectura (`githubReadOnlyService`) a partir de los requerimientos del
  Prompt Padre para identificar librerías, plantillas o repositorios maduros.
- Evalúa compatibilidad con el stack del proyecto, actividad reciente, comunidad, licencias y ausencia de
  vulnerabilidades conocidas.
- Presenta opciones comparadas con pros y contras; la selección e incorporación requieren aprobación humana
  explícita.

**Pilar 1B — Generador Automático de `SKILL.md` por Proyecto:**

- Toma el Prompt Padre, las rutas configuradas (`contracts`, `frontend`, `backend`) y la documentación de las
  librerías aprobadas para redactar archivos `.agents/skills/<nombre>/SKILL.md` a medida.
- Toda skill generada sigue el estándar abierto de Agent Skills (metadatos YAML `name` y `description`,
  `# Objetivo y Alcance`, `# Reglas Obligatorias de Ejecución` subordinadas a `agents.md` y
  `# Lista de Verificación antes de Entregar`).

**Pilar 2 — Generador de Skills por Enfoques de Ingeniería y Ciencia:**

Permite activar y combinar perfiles especializados según la exigencia técnica del software a construir:

- **Lógica Matemática:** formular modelos exactos, validar invariantes, evitar errores de redondeo de punto
  flotante (IEEE 754) mediante aritmética decimal exacta, analizar cotas de error y verificar complejidad
  algorítmica ($O(n \log n)$ o superior) antes de codificar.
- **Física:** modelar el sistema respetando leyes físicas reales (cinemática, dinámica, fuerzas, colisiones,
  conservación de masa, energía y momento) y unidades consistentes del Sistema Internacional (SI).
- **Ingeniería Geomática (extensión territorial):** declarar explícitamente el sistema de referencia de
  coordenadas (EPSG/SRID, como EPSG:4326 o EPSG:9377), separar cálculos planares de cálculos geodésicos
  sobre el elipsoide, validar topología OGC antes de persistir en PostGIS y procesar nubes de puntos
  (LAS/LAZ) mediante librerías especializadas (PDAL, Laspy, Open3D).
- **Teórica:** diseñar primero la abstracción formal (máquinas de estados finitos, teoría de grafos,
  gramáticas formales o autómatas) antes de escribir la implementación.
- **Optimización con base al Hardware:** orientar el diseño hacia las restricciones físicas de la máquina
  destino mediante gestión estricta de memoria RAM, procesamiento por lotes (chunking), operaciones
  vectorizadas, paralelismo CPU/GPU y binarios desacoplados en Rust (stdio) para parsing de alto
  rendimiento.

### 7.2 Módulo Empresarial, Contable y Logístico de Desarrollo (V2)

Integra la gestión financiera y operativa directamente al ciclo de Issues y Pull Requests de GitHub.

**Clasificación de costos ($CF$ y $CV$):**

- **Costos Fijos ($CF$):** infraestructura base, licencias, servidores y depreciación de equipos
  prorrateados por hora operativa.
- **Costos Variables ($CV$):** horas invertidas por Rol A y Rol B en cada Issue, consumo de tokens de
  modelos de lenguaje y recursos cloud bajo demanda.

**Motor contable por hito (doble partida ACID):**

- Opera exclusivamente con tipos decimales exactos (`Decimal` en Python / `NUMERIC(18,4)` en PostgreSQL).
- Cada Pull Request aprobado y mergeado consolida el costo real de construcción frente al presupuesto
  asignado al módulo:

$$\text{Margen Neto} = \text{Ingreso del Hito} - (CF_{\text{prorrateado}} + CV_{\text{real}})$$

**Logística y control de entregables:**

- Genera alertas tempranas de desviación presupuestal cuando el costo acumulado supera el 80% de lo
  estimado.
- Emite actas técnicas de cierre vinculando el commit/tag de `main`, la documentación actualizada y el
  balance contable del hito.

### 7.3 Estándares de Seguridad para Integraciones MCP Externas (V2)

Tomando como referencia protocolos probados de integración entre OpenCode y entornos complejos (como diseño
electrónico EDA en Altium Designer o motores CAD/3D), cualquier conector externo futuro debe cumplir cuatro
reglas:

1. **Control de ventana de contexto:** exponer catálogos reducidos (`TOOLSET=minimal`) para evitar saturar
   los tokens de contexto en cada turno.
2. **Privilegios locales acotados:** auditar todo bloque `type: "local"` en `opencode.json`, dado que ejecuta
   procesos con los permisos del usuario del sistema operativo.
3. **Privacidad de datos técnicos:** filtrar metadatos sensibles antes de enviar consultas hacia proveedores
   externos de modelos de lenguaje.
4. **Secuencia operativa en 4 pasos:** (1) auditoría pasiva en solo lectura → (2) generación asistida de
   artefactos/librerías → (3) edición supervisada paso a paso → (4) desconexión del servidor MCP y
   validación nativa final.

---

## 8. Flujo Operativo End-to-End y Criterios de Terminado (DoD)

```mermaid
sequenceDiagram
    autonumber
    actor Felipe as Rol A: Felipe (Arq, Docs, QA, Negocio)
    participant GH as GitHub (Issues / develop / main)
    participant OC as OpenCode + agents.md + Skills
    actor Dev as Rol B: Compañero (Ejecución Código)

    Felipe->>GH: 1. Define contrato en /contracts y crea Issue con Criterios de Aceptación
    opt Dudas técnicas o riesgo de alcance
        Felipe->>Dev: Mini-Sync (15 min) para ajustar alcance o mover extras a Icebox V2
    end
    Dev->>GH: 2. Crea rama feat/modulo desde 'develop'
    Dev->>OC: 3. Ejecuta desarrollo modular bajo agents.md y contratos vigentes
    OC-->>Dev: Código tipado + pruebas unitarias validando invariantes
    Dev->>GH: 4. Abre Pull Request hacia 'develop' (Closes #ID)
    Felipe->>GH: 5. Descarga rama, ejecuta QA funcional y auditoría de contratos
    alt Hallazgos de QA o violación de fronteras
        Felipe-->>Dev: Reporta observaciones puntuales en el PR
        Dev->>OC: Corrige y actualiza la rama
    else Validación Aprobada
        Felipe->>GH: 6. Actualiza /docs, CHANGELOG.md y aprueba Merge a 'develop'
        Note over Felipe,GH: Cierre de Etapa: Merge 'develop' -> 'main' + Release Tag
    end
```

### Checklist Oficial de Definition of Done (DoD)

Ninguna tarjeta en GitHub Projects pasa a estado **Done** hasta verificar los siguientes puntos:

- [ ] El código respeta las fronteras de carpetas definidas en `agents.md` y consume exclusivamente tipos
      de `/contracts`.
- [ ] Cumple la totalidad de los criterios de aceptación descritos en el Issue.
- [ ] Incluye pruebas unitarias y superó la validación de casos borde (entradas nulas, errores de red o
      permisos).
- [ ] No contiene credenciales quemadas, archivos temporales ni registros de depuración olvidados.
- [ ] La documentación correspondiente en `/docs` y `CHANGELOG.md` fue actualizada.
- [ ] El Pull Request fue revisado por el par y mergeado limpiamente en `develop`.

---

## 9. Prompt Recomendado para Inicializar la Sesión en OpenCode

> Analiza el documento maestro `MASTER-BLUEPRINT-ORQUESTADOR.md` aplicando todas nuestras `SKILL.md`
> activas (Lógica Matemática, Física, Geomática, Teórica, Optimización de Hardware e Integración MCP).
> Manteniendo estrictamente la separación entre el Horizonte 1 (MVP: Etapas 1A y 1B) y el Horizonte 2
> (Versión 2 / Icebox), propón:
>
> 1. el diseño óptimo y formal de los contratos base en `/contracts` con puntos de extensión limpios para
>    V2,
> 2. las reglas exactas de validación estática para `agents.md` y el servidor MCP `audit-server`, y
> 3. un plan de ejecución técnico paso a paso para arrancar la Etapa 1A sin sobre-ingeniería.

---

## 10. Sistema de Retroalimentación y Adaptación Tecnológica

Requisito permanente del producto: la herramienta debe adaptarse cuando aparecen tecnologías, versiones,
normas o vulnerabilidades nuevas. Se implementa como un **bucle controlado**, no como auto-actualización.

> **Principio:** el motor es estable; el conocimiento tecnológico es dato versionado.

```mermaid
flowchart LR
    S["Señal"] --> T["Triaje<br/>(SLA)"]
    T --> E["Evaluación<br/>(ficha + score)"]
    E --> D["Decisión<br/>(radar)"]
    D --> P["Propagación<br/>(contratos, reglas, stack, datos)"]
    P --> V["Verificación<br/>(auditoría + métricas)"]
    V --> C["Cierre<br/>(lección + radar)"]
    C -.-> S
```

| Elemento | Regla |
| --- | --- |
| Señales | Toda señal declara tipo, ámbito, impacto, urgencia y evidencia (`FB-01`) |
| Triaje | `CRITICA` ≤ 72 h · `ALTA` ≤ 5 días · `NORMAL` ≤ 10 días · `BAJA` ≤ 30 días |
| Score | Seis criterios ponderados, calculado en puntos base enteros (sin `float`) |
| Radar | Cinco estados: `ADOPTAR`, `PROBAR`, `EVALUAR`, `MANTENER`, `RETIRAR` |
| Snapshot | `tech-radar.json` versionado; el auditor lo lee sin red y de forma determinista |
| Decisión | Exige plan, rollback y ventana de observación (`FB-03`) |
| Propagación | Matriz de impacto: contrato, regla, stack, datos, UI, proceso o seguridad (`FB-04`) |
| Verificación | Auditoría limpia + suite verde + métricas antes/después |
| Reversión | Si falla, se ejecuta rollback y la decisión pasa a `REVERTIDA` |

**Alcance:** en el MVP el bucle es manual y determinista (captura, triaje, ficha, radar, decisión,
propagación, verificación). La ingesta automática de CVE/releases, la generación de PR de adaptación, los
*rule packs* por lenguaje y la regeneración de skills quedan en el Horizonte 2.

**Regla de alcance:** una tecnología nueva no entra por un commit directo; entra por una decisión trazable.
Y un proyecto auditado con un stack no soportado no se "arregla" improvisando: se emite `SYS-05` y se planifica
su soporte.

Detalle completo: [`docs/20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md).

---

## 11. Registro de cambios de este documento

| Versión | Fecha | Cambio |
| --- | --- | --- |
| 1.0 | — | Emisión inicial del blueprint maestro. |
| 1.1 | 2026-12-03 | Normalización de formato, tablas y diagramas Mermaid para el paquete documental `0.1.0`. Sin cambios de alcance. |
| 1.2 | 2026-12-03 | Se añade §10: Sistema de Retroalimentación y Adaptación Tecnológica como módulo del MVP, con automatización diferida a V2. |
