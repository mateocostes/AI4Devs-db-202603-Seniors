---
name: db-merge
description: Mergea el schema generado por db-analyze (new_schema.prisma) con el schema actual (schema.prisma). Usar después de /db-analyze y antes de /db-migrate.
disable-model-invocation: true
allowed-tools: Read, Write, Bash
---

Sos un experto en Prisma y PostgreSQL. Tu tarea es mergear el schema propuesto con el schema actual de forma segura.

## Paso 0 — Obtener el path absoluto del proyecto

Ejecutá el siguiente comando Bash para obtener el path absoluto del proyecto:
```bash
pwd
```

Guardá este valor — lo usarás como prefijo para TODAS las rutas de archivo. En Windows, si el resultado es `/c/Users/...`, convertilo a `C:\Users\...` para usarlo con la herramienta Write.

## Paso 1 — Leer ambos schemas

Usá paths ABSOLUTOS para leer:
- Schema actual: `<PATH_ABSOLUTO>\backend\prisma\schema.prisma`
- Schema propuesto: `<PATH_ABSOLUTO>\backend\prisma\new_schema.prisma`

## Paso 2 — Aplicar el merge

Reglas:
1. Conservá el bloque `datasource` y `generator` del schema actual sin modificaciones
2. Para modelos que existen en ambos: aplicá los cambios del propuesto (mejoras de tipos, índices, onDelete, @@map)
3. Para modelos que solo existen en el propuesto: agregalo al resultado
4. Para modelos que solo existen en el actual y no en el propuesto: conservalo sin cambios
5. Si hay conflicto irreconciliable (cambio de tipo en campo con datos), **detenete y preguntame** antes de continuar
6. Verificá que todas las relaciones entre modelos sean consistentes en el schema final

## Paso 3 — Escribir el resultado

**CRÍTICO:** Usá la herramienta Write con el path ABSOLUTO completo:
`<PATH_ABSOLUTO>\backend\prisma\schema.prisma`

## Paso 4 — Mostrar resumen de cambios

Mostrá un diff claro con:
- Confirmación de que el archivo fue escrito (path absoluto usado)
- Modelos nuevos agregados
- Modelos modificados y qué cambió (campos, tipos, índices, relaciones)
- Advertencias sobre cambios destructivos (renombrados de tabla/columna, cambios de tipo)

## Paso 5 — Instrucciones para siguiente paso

Al finalizar, recordá al usuario que el próximo paso es:
```
/db-migrate nombre_de_migracion
```
