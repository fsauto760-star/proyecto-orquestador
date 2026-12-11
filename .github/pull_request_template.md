# Pull Request

## Qué

<!-- Una frase. -->

## Por qué

Closes #<!-- ID del Issue -->

## Tipo de cambio

- [ ] `feat` — nueva capacidad
- [ ] `fix` — corrección
- [ ] `docs` — documentación
- [ ] `refactor` — sin cambio de comportamiento
- [ ] `test` — pruebas
- [ ] `chore` — configuración

## Alcance

- Horizonte: <!-- MVP (1A / 1B) | V2 -->
- Capa: <!-- frontend | backend | mcp-bridges | contracts | docs -->
- ¿Introduce algo de V2? <!-- no | sí (explicar y justificar) -->

## Checklist de frontera

- [ ] No declaro interfaces de intercambio fuera de `contracts/` (`FR-01`).
- [ ] `frontend` no importa `backend` ni drivers de BD (`FR-02`).
- [ ] `backend` no importa `frontend` (`FR-03`).
- [ ] `mcp-bridges` no accede a la BD (`FR-04`).
- [ ] Todo tipo de entrada/salida viene de `contracts/`.

## Checklist de calidad

- [ ] `npm run check` en verde (adjuntar resumen).
- [ ] Pruebas unitarias incluidas.
- [ ] Casos borde cubiertos (nulo, red, permisos, límite).
- [ ] Sin `any`, `@ts-ignore` ni `eslint-disable` injustificados.
- [ ] Sin credenciales, rutas personales ni logs de depuración.
- [ ] Sin dependencias nuevas sin justificar.
- [ ] Toda dependencia nueva figura en `tech-radar.json` (`DEP-02`).
- [ ] Cobertura ≥ 80 % en el módulo tocado.

## Checklist de documentación

- [ ] `docs/` actualizado si cambió comportamiento, contrato o regla.
- [ ] `CHANGELOG.md` actualizado.
- [ ] ADR registrado si la decisión es difícil de revertir.
- [ ] Si cambia una dependencia: ficha tecnológica y radar actualizados.
- [ ] Enlaces internos verificados.

## Evidencia

```text
npm run check
→ <resumen>

npm test
→ <X passed, Y failed>

auditoría local
→ estado: <APROBADA|RECHAZADA>, blockers: <N>
```

## Riesgos

<!-- Ninguno | descripción + mitigación -->

## Notas para el revisor

<!-- Dónde mirar primero, qué decisión conviene cuestionar. -->

---

## Para el revisor (Rol A)

- [ ] Fronteras verificadas con auditoría.
- [ ] Criterios de aceptación marcados uno por uno.
- [ ] Casos borde probados.
- [ ] Sin artefactos ni secretos.
- [ ] Documentación y CHANGELOG actualizados.
- [ ] Merge squash a `develop` y rama eliminada.
