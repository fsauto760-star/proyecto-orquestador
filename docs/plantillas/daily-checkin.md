# Daily Check-in

Formato fijo. Tres líneas. Sin narrativa.

```text
Ayer:    <qué se cerró> (#Issue)
Hoy:     <contrato / rama / Issue>
Bloqueo: <ninguno | descripción + qué necesito + a quién>
```

## Ejemplo

```text
Ayer:    cerré contracts/audit.contract.ts con pruebas (#14)
Hoy:     feat/auditor-fr implementando FR-02 y FR-05 (#15)
Bloqueo: ninguna
```

## Ejemplo con bloqueo

```text
Ayer:    cerré migraciones 0001–0004 (#21)
Hoy:     feat/auditor-parser resolviendo imports en Windows (#22)
Bloqueo: el parser falla con rutas `C:\...`; necesito 15 min con Rol B para decidir
         si normalizamos en el escáner o en el parser
```

## Reglas

1. Se publica antes de empezar a trabajar, no al final del día.
2. Si hay bloqueo, se etiqueta a la persona y se propone horario.
3. Un bloqueo de más de 30 minutos activa la llamada de 10–15 minutos.
4. No se usa para reportar avances parciales ni para discutir diseño: eso va al Issue o al PR.
