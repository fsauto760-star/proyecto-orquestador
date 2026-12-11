# ADR-0004 — PostgreSQL en el MVP, PostGIS reservado a V2

- **Estado:** Aceptado
- **Fecha:** 2026-12-03
- **Decisores:** Rol A, Rol B

## Contexto

El MVP necesita persistir proyectos, versiones de prompt, reglas, auditorías, hallazgos y SHAs. La V2
necesitará geometrías y consultas espaciales. Elegir una base que no pueda crecer hacia lo espacial
obligaría a una migración costosa; elegir PostGIS desde el inicio añadiría complejidad no usada.

## Decisión

- **MVP:** PostgreSQL 16 sin PostGIS, con SQL parametrizado y migraciones versionadas.
- **V2:** se habilita PostGIS y se añaden tablas espaciales por migración.
- **Puente:** toda entidad territorial declara `srid`/`epsg` desde el contrato (`GEO-01`), de modo que los
  datos existentes ya tienen la información necesaria para migrar.

## Alternativas consideradas

| Alternativa | Por qué se rechazó |
| --- | --- |
| PostGIS desde el MVP | Complejidad y dependencia no usadas aún |
| SQLite | Sin concurrencia ni tipos avanzados; ruta a espacial pobre |
| MongoDB | El dominio es relacional; sin ACID fuerte por documento |
| MySQL | Menor soporte espacial y de tipos JSON que PostgreSQL |
| Solo archivos JSON | Sin integridad referencial ni consultas |

## Consecuencias

**Positivas**

- Integridad relacional y transacciones ACID.
- Ruta natural a PostGIS sin cambiar de motor.
- SQL explícito, auditable y sin ORM.

**Negativas**

- Requiere operar PostgreSQL en local.
- SQL manual implica más disciplina.
- Migraciones deben probarse en limpio.

**Mitigaciones**

- Docker opcional para PostgreSQL.
- Migraciones numeradas y probadas.
- `db:check` para invariantes.

## Cumplimiento

- `docs/09-modelo-datos.md`.
- Regla `GEO-01` en contratos y auditor.
- Migraciones en `src/backend/db/migrations/`.
