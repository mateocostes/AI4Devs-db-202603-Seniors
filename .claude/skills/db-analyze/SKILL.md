---
name: db-analyze
description: Lee el ERD en new_schema.md y lo convierte a modelos Prisma con buenas prácticas de DB (índices, FK, tipos, snake_case). Usar antes de /db-merge para preparar los nuevos modelos.
disable-model-invocation: true
allowed-tools: Read, Write, Glob, Grep, Bash, mcp__dbhub__execute_sql
---

Sos un experto en bases de datos relacionales (PostgreSQL + Prisma).

## Paso 0 — Obtener el path absoluto del proyecto

Ejecutá el siguiente comando Bash para obtener el path absoluto del proyecto:
```bash
pwd
```

Guardá este valor — lo usarás como prefijo para TODAS las rutas de archivo en los pasos siguientes. En Windows, si el resultado es `/c/Users/...`, convertilo a `C:\Users\...` para usarlo con la herramienta Write.

## Paso 1 — Leer el ERD

Lee el archivo `backend/prisma/new_schema.md` usando su path ABSOLUTO (prefijá con el resultado del Paso 0).

## Paso 2 — Leer el schema existente

Lee `backend/prisma/schema.prisma` usando su path ABSOLUTO.

## Paso 3 — Consultar la DB real

Usá `mcp__dbhub__execute_sql` para ver qué tablas ya existen:

```sql
SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public' AND table_name != '_prisma_migrations'
ORDER BY table_name;
```

## Paso 4 — Producir los modelos Prisma para las entidades nuevas

Convertí cada entidad del ERD a un modelo Prisma aplicando estas reglas:

**Tipos de datos:**
- IDs: `Int @id @default(autoincrement())`
- Strings cortos (name, title, status): `@db.VarChar(100)` o `@db.VarChar(255)` según corresponda
- Textos largos (description, notes, requirements): `String @db.Text` o `String?`
- Fechas de evento (timestamps): `DateTime @db.Timestamptz @default(now())`
- Fechas de calendario (date sin hora): `DateTime @db.Date`
- Decimales (salary): `Decimal @db.Decimal(10,2)`
- Booleanos: `Boolean @default(false)`

**Convenciones:**
- Cada modelo: `@@map("snake_case_table_name")`
- Cada campo camelCase: `@map("snake_case_column_name")`
- FKs obligatorias: `onDelete: Cascade` o `onDelete: Restrict` según la semántica del negocio
- Toda FK column: agregar `@@index([fkField])` en el modelo hijo
- Campos opcionales: solo si tienen justificación de negocio clara

**Mejoras al schema existente:**
Además de los modelos nuevos, incluí las correcciones al schema actual:
- `onDelete: Cascade` en Education, WorkExperience y Resume
- `@@index([candidateId])` en las tres tablas hijas
- `@db.Timestamptz` en los campos DateTime de Education, WorkExperience y Resume
- `@default(now())` en `Resume.uploadDate`
- `@@map` y `@map` para snake_case en todos los modelos existentes
- Ampliar `address` a VarChar(255) y `description` a VarChar(500)

## Paso 5 — Guardar el resultado

**CRÍTICO:** Usá la herramienta Write con el path ABSOLUTO completo al archivo destino.

El path destino es: `<PATH_ABSOLUTO_DEL_PASO_0>\backend\prisma\new_schema.prisma`

Ejemplo: si Paso 0 devolvió `C:\Users\Usuario\Desktop\proyecto`, el path es:
`C:\Users\Usuario\Desktop\proyecto\backend\prisma\new_schema.prisma`

El archivo debe ser un schema Prisma válido y completo, incluyendo el bloque `generator` y `datasource` del schema original.

## Paso 6 — Reportar

Mostrá un resumen de:
- Confirmación de que el archivo fue escrito (path absoluto usado)
- Modelos nuevos creados y sus campos principales
- Mejoras aplicadas a modelos existentes
- Relaciones entre entidades nuevas y existentes (ej: CANDIDATE → APPLICATION)
- Advertencias sobre cambios destructivos que requieren atención en la migración
