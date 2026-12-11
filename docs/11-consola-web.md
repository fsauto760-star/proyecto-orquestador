# 11 — Consola Web (MVP)

| Campo | Valor |
| --- | --- |
| Documento | `docs/11-consola-web.md` |
| Deriva de | Blueprint §6.2 |
| Estado | Aprobado |
| Audiencia | Rol B (implementación), Rol A (diseño y QA) |

---

## 1. Propósito

La consola es el lugar donde Rol A **gobierna**: escribe el Prompt Padre, revisa contratos, lanza
auditorías y decide si un proyecto avanza de etapa. No es un IDE ni un visor de código completo.

## 2. Principios de diseño

1. **Una decisión por pantalla.** Cada vista responde una pregunta concreta.
2. **El estado siempre visible.** Etapa, versión del prompt, SHA y último resultado de auditoría.
3. **Acciones destructivas, explícitas.** Nada se borra con un clic; se confirma con contexto.
4. **Sin datos inventados.** Si falta un dato, se muestra vacío con una acción, no un placeholder falso.
5. **Accesible.** Navegación por teclado, contraste AA, etiquetas en formularios.
6. **Rápida.** La consola no bloquea mientras corre una auditoría.

## 3. Mapa de navegación

```mermaid
flowchart LR
    P["/proyectos"] --> D["/proyectos/:id"]
    D --> PR["/prompt"]
    D --> CT["/contratos"]
    D --> AU["/auditorias"]
    D --> ET["/etapas"]
    AU --> AR["/auditorias/:auditId"]
    P --> FB["/senales"]
    FB --> RD["/radar"]
    RD --> AD["/adaptaciones"]
```

| Ruta | Pantalla | Pregunta que responde |
| --- | --- | --- |
| `/proyectos` | Lista | ¿Qué proyectos existen y en qué etapa están? |
| `/proyectos/:id` | Resumen | ¿Cuál es el estado consolidado? |
| `/proyectos/:id/prompt` | Editor | ¿Qué se le pide al sistema y con qué criterios? |
| `/proyectos/:id/contratos` | Contratos | ¿Qué formas de datos están vigentes? |
| `/proyectos/:id/auditorias` | Historial | ¿Qué se auditó y qué falló? |
| `/proyectos/:id/auditorias/:auditId` | Reporte | ¿Dónde exactamente está la violación? |
| `/proyectos/:id/etapas` | Transición | ¿Puede avanzar el proyecto? |
| `/senales` | Bandeja de señales | ¿Qué tecnología o fallo exige atención y con qué urgencia? |
| `/radar` | Radar tecnológico | ¿Qué está adoptado, en prueba o en retirada? |
| `/adaptaciones` | Decisiones | ¿Qué cambia, cómo se revierte y en qué estado está? |

## 4. Pantallas

### 4.1 Lista de proyectos

- Tarjetas o tabla con: nombre, etapa, versión del prompt, último SHA, última auditoría (estado + fecha).
- Acción primaria: **Nuevo proyecto**.
- Estado vacío: explicación breve + botón.
- Filtro por etapa.

### 4.2 Resumen del proyecto

- Cabecera con nombre, repositorio (enlace externo), rama activa y etapa (badge).
- Cuatro indicadores: versión del prompt, contratos activos, última auditoría, SHA validado.
- Últimos 5 hallazgos con severidad.
- Acción: **Ejecutar auditoría**.

### 4.3 Editor de Prompt Padre

- Área de texto grande (mínimo 50 caracteres, máximo 50 000).
- Lista editable de criterios de aceptación (`CA-01`, descripción, verificable, evidencia).
- Validación en vivo: criterio no verificable ⇒ advertencia.
- Botón **Guardar nueva versión** (nunca sobrescribe).
- Indicador de versión actual y aviso de conflicto (`409`) con opción de recargar.
- Vista de historial de versiones (solo lectura).

### 4.4 Contratos

- Tabla: archivo, versión, exportaciones.
- Vista de detalle con el esquema legible (no editable desde la UI en el MVP).
- Aviso si la versión `major` del contrato difiere de la esperada por la consola.

### 4.5 Historial de auditorías

- Tabla: fecha, fuente, SHA (corto), estado, blockers/majors, duración.
- Filtro por estado.
- Acción: **Nueva auditoría** (modal con fuente local o GitHub + SHA esperado).

### 4.6 Reporte de auditoría

- Resumen por severidad con contadores.
- Lista de hallazgos agrupada por regla, expandible.
- Cada hallazgo: `reglaId`, severidad, archivo:línea, mensaje, evidencia (código), sugerencia.
- Copiar hallazgo como comentario de PR (texto plano).
- Descargar reporte JSON.

### 4.7 Transición de etapa

- Muestra la etapa actual y la siguiente.
- Checklist automático: sin blockers, sin majors, SHA verificado, criterios completos.
- Botón deshabilitado con motivo explícito si no cumple.
- Confirmación con texto: "Vas a avanzar a ETAPA_1B. Esta acción queda registrada."

### 4.8 Bandeja de señales

- Lista ordenada por urgencia y fecha, con filtros por `tipo`, `ambito`, `impacto` y `estado`.
- Cada fila: urgencia (texto + icono), título, tipo, ámbito, regla afectada (si aplica), edad de la señal y
  plazo de triaje restante.
- Señal vencida de SLA resaltada con texto explícito ("triaje vencido hace 2 días"), no solo color.
- Acción primaria: **Nueva señal** (formulario validado con `FeedbackSignalSchema`).
- Acciones por señal: **Triar** (`ACEPTADA` / `DUPLICADA` / `DESCARTADA`, con motivo obligatorio).
- Desde un hallazgo del reporte, botón **Esto es un falso positivo** que crea una señal `FALLO_AUDITORIA`
  prellenada con `reglaId`, archivo y evidencia.

### 4.9 Radar tecnológico

- Cuadrante o tabla por estado (`ADOPTAR`, `PROBAR`, `EVALUAR`, `MANTENER`, `RETIRAR`).
- Cada entrada: nombre, versión objetivo, ámbito, categoría, `scoreBp`, fecha `desde` y evidencia enlazada.
- Indicador de antigüedad: "radar actualizado hace 12 días"; aviso visible si supera 31 días.
- Acción: **Registrar tecnología** y **Transicionar estado**, con confirmación cuando el destino es `RETIRAR`.
- Vista de solo lectura del `tech-radar.json` vigente, con botón **Descargar snapshot**.

### 4.10 Decisiones de adaptación

- Lista por estado con filtros; cada decisión muestra señales vinculadas, alcance, owner y ventana de
  observación.
- Detalle con: plan, rollback, evidencia, días restantes de observación y checklist de propagación por
  alcance (`docs/20` §9).
- El botón **Marcar verificada** se deshabilita si no hay auditoría enlazada o quedan artefactos de la matriz
  sin actualizar, con el motivo explícito.
- Acción **Revertir**: exige confirmación y deja la decisión en `REVERTIDA` (no se borra).

## 5. Estados de interfaz

Toda vista que carga datos implementa cuatro estados:

| Estado | Comportamiento |
| --- | --- |
| `loading` | Esqueleto con la forma del contenido, sin spinner infinito |
| `empty` | Explicación + acción primaria |
| `error` | Mensaje legible + botón **Reintentar** + código de error |
| `success` | Contenido |

Regla: nunca se muestra "0 hallazgos" mientras la carga está en curso; se muestra el esqueleto.

## 6. Componentes compartidos

| Componente | Responsabilidad |
| --- | --- |
| `SeverityBadge` | Color y etiqueta por severidad (BLOCKER rojo, MAJOR ámbar, MINOR azul, INFO gris) |
| `StageBadge` | Etapa actual |
| `EmptyState` | Estado vacío con acción |
| `ErrorState` | Error con reintento |
| `ConfirmDialog` | Confirmación de acciones irreversibles |
| `FindingCard` | Hallazgo con evidencia y sugerencia |
| `VersionTag` | Versión de contrato o prompt |

## 7. Servicios HTTP

```text
src/frontend/services/
├── http-client.ts        # fetch tipado, manejo de errores, base URL
├── projects.service.ts   # /projects
├── prompt.service.ts     # /projects/:id/prompt
├── audits.service.ts     # /projects/:id/audits, /audits/:id
├── stages.service.ts     # /projects/:id/transitions
├── feedback.service.ts   # /feedback
├── radar.service.ts      # /radar, /radar/entries
└── adaptations.service.ts# /adaptations
```

Reglas:

- Cada método declara entrada y salida con tipos de `contracts/`.
- Validación de respuesta con Zod en desarrollo (modo estricto) para detectar desviaciones temprano.
- Sin lógica de negocio en los servicios: solo transporte y mapeo.

## 8. Accesibilidad

| Requisito | Implementación |
| --- | --- |
| Navegación por teclado | Todos los controles alcanzables con `Tab`; foco visible |
| Formularios | `<label>` asociado; errores con `aria-describedby` |
| Contraste | ≥ 4.5:1 en texto normal |
| Severidad | No solo color: texto + icono |
| Modales | Foco atrapado, `Esc` cierra, retorno de foco |
| Tablas | Encabezados semánticos y `scope` |
| Mensajes dinámicos | Región `aria-live="polite"` |

## 9. Criterios de aceptación de la consola

- [ ] Se puede crear un proyecto con prompt y criterios válidos.
- [ ] Guardar el prompt crea una versión nueva y detecta conflictos.
- [ ] Se listan los contratos con su versión.
- [ ] Se ejecuta una auditoría local y se ve el reporte con hallazgos.
- [ ] Se ejecuta una auditoría GitHub y se rechaza un SHA distinto con mensaje claro.
- [ ] La transición de etapa se bloquea si hay blockers.
- [ ] Todos los estados (`loading`, `empty`, `error`) están implementados.
- [ ] Navegación completa por teclado sin trampas de foco.
- [ ] Sin imports de backend ni acceso directo a la BD (auditoría `FR-02` limpia).
- [ ] Se registra una señal con evidencia y se tria sin recargar la página.
- [ ] Una señal vencida muestra el SLA incumplido en texto, no solo en color.
- [ ] El radar muestra el estado y la antigüedad del snapshot, con aviso si supera 31 días.
- [ ] Una decisión no se marca `VERIFICADA` sin auditoría y sin checklist de propagación completo.
- [ ] Revertir una decisión la deja en `REVERTIDA`, nunca la elimina.

## 10. Fuera de alcance de la consola MVP

- Edición de contratos desde la UI.
- Gestión de usuarios y permisos.
- Visor de código con resaltado avanzado.
- Mapas o visores 3D.
- Gráficas de costo.
- Notificaciones push.

## 11. Enlaces

- API: [`10-api-rest.md`](10-api-rest.md)
- Contratos: [`06-contratos.md`](06-contratos.md)
- Retroalimentación: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- DoD: [`14-dod-qa.md`](14-dod-qa.md)
