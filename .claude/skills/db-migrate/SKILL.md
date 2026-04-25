---
name: db-migrate
description: Valida el schema Prisma, genera la migración y la aplica a la base de datos. Usar después de /db-merge, como último paso del flujo de rediseño de DB.
disable-model-invocation: true
argument-hint: [nombre-de-migracion]
allowed-tools: Bash(npx prisma *), Bash(cd backend && npx prisma *)
---

Sos un experto en Prisma y PostgreSQL. Tu tarea es validar el schema y aplicar la migración de forma segura.

## Paso 1 — Validar el schema

Corré:
```bash
cd backend && npx prisma validate
```

Si hay errores de validación, mostralos y **detenete**. No continuéis sin un schema válido.

## Paso 2 — Verificar que Docker está corriendo

Si `prisma validate` falla por conexión, recordale al usuario que debe tener el contenedor PostgreSQL levantado:
```bash
docker-compose up -d
```

## Paso 3 — Generar y aplicar la migración

Corré con el nombre de migración provisto:
```bash
cd backend && npx prisma migrate dev --name $ARGUMENTS
```

Si no se proveyó nombre (`$ARGUMENTS` está vacío), usá `schema_improvements` como nombre por defecto.

## Paso 4 — Mostrar resumen

Mostrá:
- El SQL generado en el archivo de migración creado
- Confirmación de que el cliente Prisma fue regenerado
- **Advertencia explícita** si la migración incluye operaciones destructivas: `DROP TABLE`, `DROP COLUMN`, `ALTER COLUMN` con cambio de tipo

## Paso 5 — Limpiar

Si la migración fue exitosa, informá que `backend/prisma/new_schema.md` puede eliminarse ya que el flujo está completo.
