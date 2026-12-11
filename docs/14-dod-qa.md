# 14 — Definition of Done y QA

| Campo | Valor |
| --- | --- |
| Documento | `docs/14-dod-qa.md` |
| Deriva de | Blueprint §8 |
| Estado | Aprobado |
| Audiencia | Dupla |

---

## 1. Definition of Done (DoD)

Ninguna tarjeta pasa a **Done** sin cumplir **todos** estos puntos. No hay excepciones "por esta vez".

### 1.1 Código

- [ ] Respeta las fronteras de `agents.md` y consume exclusivamente tipos de `contracts/`.
- [ ] No declara interfaces de intercambio fuera de `contracts/` (`FR-01`).
- [ ] No usa `any`, `@ts-ignore` ni `eslint-disable` sin justificación escrita.
- [ ] No contiene credenciales, rutas absolutas personales ni logs de depuración.
- [ ] No añade dependencias sin justificación, licencia y CVE verificados.
- [ ] Toda dependencia nueva está registrada en `tech-radar.json` (`DEP-02`).
- [ ] Compila en modo estricto (`tsc --noEmit`).

### 1.2 Funcionalidad

- [ ] Cumple el 100 % de los criterios de aceptación del Issue.
- [ ] Los criterios están marcados uno por uno en el PR.
- [ ] No rompe funcionalidad existente (suite completa verde).

### 1.3 Pruebas

- [ ] Incluye pruebas unitarias de la lógica nueva.
- [ ] Cubre casos borde: entrada nula, cadena vacía, error de red, permiso denegado, límite excedido.
- [ ] Cobertura de líneas ≥ 80 % en el módulo tocado; ≥ 90 % en `contracts/`.
- [ ] Pruebas de contrato HTTP para endpoints nuevos o modificados.
- [ ] Si toca el motor, incluye fixture de violación **y** de no-violación.

### 1.4 Documentación

- [ ] `docs/` actualizado si cambia comportamiento, contrato o regla.
- [ ] `CHANGELOG.md` con entrada bajo `[Unreleased]` o versión.
- [ ] ADR registrado si la decisión es difícil de revertir.
- [ ] Enlaces internos verificados (sin enlaces rotos).

### 1.5 Proceso

- [ ] PR revisado por el par, no por quien lo escribió.
- [ ] Sin conflictos con `develop`.
- [ ] Commits con prefijo semántico.
- [ ] Merge limpio (squash) y rama eliminada.

## 2. Matriz de QA

### 2.1 QA funcional

| # | Caso | Resultado esperado |
| --- | --- | --- |
| F-01 | Crear proyecto con datos válidos | 201 y proyecto visible |
| F-02 | Crear proyecto con URL no GitHub | 400 `VALIDATION_ERROR` |
| F-03 | Guardar prompt nueva versión | versión +1, historial conserva la anterior |
| F-04 | Guardar prompt con versión vieja | 409 `CONFLICT` |
| F-05 | Auditar proyecto limpio | `APROBADA`, 0 hallazgos |
| F-06 | Auditar proyecto con violación | `RECHAZADA`, hallazgo con regla y línea |
| F-07 | Auditar GitHub con SHA correcto | `APROBADA`, SHA registrado |
| F-08 | Auditar GitHub con SHA distinto | 409 `SHA_MISMATCH` |
| F-09 | Avanzar etapa sin blockers | 200 y transición registrada |
| F-10 | Avanzar etapa con blockers | 422 `CONTRACT_INVALID` |
| F-11 | Registrar señal completa | 201, estado `NUEVA` |
| F-12 | Triar señal aceptada | 200, estado `ACEPTADA`, owner y motivo |
| F-13 | Registrar tecnología en radar | 201, estado inicial `EVALUAR` |
| F-14 | Crear decisión con plan y rollback | 201, estado `PROPUESTA` |
| F-15 | Verificar decisión con auditoría | 200, estado `VERIFICADA` |
| F-16 | Verificar decisión sin auditoría | 422 `CONTRACT_INVALID` |
| F-17 | Revertir decisión | 200, estado `REVERTIDA`, registro conservado |

### 2.2 QA de contratos

| # | Caso | Esperado |
| --- | --- | --- |
| C-01 | Esquema válido mínimo | acepta |
| C-02 | Campo obligatorio ausente | rechaza con `path` |
| C-03 | Enum inválido | rechaza |
| C-04 | Campo extra | rechaza (`.strict()`) |
| C-05 | `Money` con `number` | rechaza |
| C-06 | `SpatialRef` incoherente | rechaza |
| C-07 | Asiento descuadrado | rechaza |
| C-08 | Versión de contrato incompatible | la UI avisa |
| C-09 | Señal `FALLO_AUDITORIA` sin `reglaId` | rechaza |
| C-10 | Señal sin evidencia | rechaza |
| C-11 | Radar con `scoreBp` decimal o fuera de 0–10 000 | rechaza |
| C-12 | Radar con `(nombre, ambito)` duplicado | rechaza |
| C-13 | Decisión con `ventanaObservacionDias` < 7 | rechaza |
| C-14 | Decisión `ADOPTAR` con ventana < 14 | rechaza |

### 2.3 QA de casos borde

| # | Caso | Esperado |
| --- | --- | --- |
| B-01 | Proyecto sin auditorías | etapa `ETAPA_1A`, sin SHA |
| B-02 | Archivo de 0 bytes | se ignora, `INFO` |
| B-03 | Archivo > 512 KB | se omite, `SYS-01` |
| B-04 | Repo con 10 000 archivos | 413 `LIMIT_EXCEEDED` |
| B-05 | Ruta `../../etc/passwd` | rechazo de confinamiento |
| B-06 | GitHub sin conexión | 502 `UPSTREAM_UNAVAILABLE` |
| B-07 | BD caída | `/health` 503 |
| B-08 | Prompt de 49 caracteres | 400 |
| B-09 | Criterio no verificable | advertencia, no bloqueo |
| B-10 | Dos auditorías simultáneas | ambas se registran, sin corrupción |
| B-11 | Señal duplicada | se vincula y se cierra, sin perder la original |
| B-12 | `tech-radar.json` ausente con reglas `DEP` activas | 1 `SYS-04` MAJOR |
| B-13 | Stack no soportado | 1 `SYS-05` INFO + señal sugerida |
| B-14 | Radar con más de 31 días | aviso de antigüedad y señal `OBSOLESCENCIA` |

### 2.4 QA de seguridad

| # | Caso | Esperado |
| --- | --- | --- |
| S-01 | Token en archivo versionado | `SEC-01` BLOCKER |
| S-02 | `.env` en el repo | `SEC-02` BLOCKER |
| S-03 | `eval` en código | `SEC-03` BLOCKER |
| S-04 | Log con token | redactado |
| S-05 | MCP sin `READONLY` | `MCP-01` BLOCKER |
| S-06 | Origen distinto a localhost | 403 |
| S-07 | Inyección SQL en parámetro | consulta parametrizada, sin efecto |
| S-08 | Señal con enlace malicioso | se muestra como texto, no se ejecuta |
| S-09 | `tech-radar.json` editado sin PR | CI lo detecta como cambio no autorizado |

### 2.5 QA de rendimiento

| # | Caso | Umbral |
| --- | --- | --- |
| P-01 | Auditoría de 1 000 archivos | < 5 s |
| P-02 | RAM durante auditoría | < 256 MB |
| P-03 | Respuesta MCP | < 32 KB |
| P-04 | Carga de lista de proyectos (100) | < 300 ms |
| P-05 | Bundle frontend | < 500 KB gzip |
| P-06 | Lectura de `tech-radar.json` | < 50 ms, sin red |

### 2.6 QA de accesibilidad

| # | Caso | Esperado |
| --- | --- | --- |
| A-01 | Navegación completa con teclado | sin trampas |
| A-02 | Foco visible en todos los controles | sí |
| A-03 | Contraste de texto | ≥ 4.5:1 |
| A-04 | Severidad no solo por color | texto + icono |
| A-05 | Modal cierra con `Esc` y devuelve foco | sí |
| A-06 | Urgencia y SLA vencido no dependen solo del color | texto + icono |

## 3. Evidencia exigida en el PR

Cada PR incluye en su descripción:

```text
## Qué
<una frase>

## Por qué
<Issue: Closes #12>

## Cómo se verificó
- [ ] npm run check  → <pegar resumen>
- [ ] npm test       → <X passed>
- [ ] auditoría local → <estado + 0 blockers>

## Riesgos
<ninguno | descripción>

## Alcance
MVP (1A/1B) | V2 (no implementado, solo documentado)
```

## 4. Criterios de rechazo automático

Un PR se rechaza sin revisión de fondo si:

1. Modifica `contracts/` sin actualizar `docs/06-contratos.md`.
2. Introduce un import de `frontend` a `backend`.
3. Añade una dependencia sin justificar.
4. Incluye `.env`, `node_modules/` o `dist/`.
5. Tiene tests deshabilitados (`.skip`, `.only`).
6. Baja la cobertura por debajo del umbral sin justificación.
7. Contiene código de V2 en el MVP.
8. Introduce una dependencia en estado `RETIRAR` (`DEP-01`).
9. Cambia `tech-radar.json` sin la ficha tecnológica y la decisión asociada.

## 5. Checklist de release

- [ ] `develop` verde en CI.
- [ ] Auditoría del propio repositorio sin `BLOCKER`.
- [ ] Radar tecnológico revisado (`edadRadar` ≤ 31 días) y `tech-radar.json` versionado.
- [ ] `CHANGELOG.md` con la versión y fecha.
- [ ] `package.json` con la versión correcta.
- [ ] `docs/` actualizado.
- [ ] PR `develop` → `main` revisado por ambos.
- [ ] Tag `vX.Y.Z` creado.
- [ ] Release publicada con notas.
- [ ] Acta de cierre archivada.

## 6. Plantilla de acta de cierre

Ver [`plantillas/acta-cierre-hito.md`](plantillas/acta-cierre-hito.md).

## 7. Enlaces

- Proceso: [`02-gobernanza-proceso.md`](02-gobernanza-proceso.md)
- Reglas: [`../agents.md`](../agents.md)
- Retroalimentación y radar: [`20-sistema-retroalimentacion.md`](20-sistema-retroalimentacion.md)
- Etapas: [`12-etapa-1a-cimientos.md`](12-etapa-1a-cimientos.md) ·
  [`13-etapa-1b-nucleo.md`](13-etapa-1b-nucleo.md)
