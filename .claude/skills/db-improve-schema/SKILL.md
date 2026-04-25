---
name: db-improve-schema
description: Analiza el schema Prisma actual contra el estado real de la DB y propone mejoras aplicando buenas prácticas de indexación, integridad referencial y diseño.
disable-model-invocation: true
---

Analizá y mejorá el schema Prisma del proyecto aplicando las buenas prácticas del agente experto en DB.

Seguí estos pasos en orden:

1. **Leé el schema actual**
   Abrí y analizá `@backend/prisma/schema.prisma`.

2. **Inspeccioná la DB real vía MCP**
   Ejecutá estas queries para detectar el estado real y posibles desfases con el schema:

   ```sql
   -- Columnas y tipos reales
   SELECT table_name, column_name, data_type, character_maximum_length, is_nullable
   FROM information_schema.columns
   WHERE table_schema = 'public' AND table_name != '_prisma_migrations'
   ORDER BY table_name, ordinal_position;

   -- Índices existentes
   SELECT tablename, indexname, indexdef
   FROM pg_indexes
   WHERE schemaname = 'public' AND tablename != '_prisma_migrations'
   ORDER BY tablename, indexname;

   -- FK y sus acciones ON DELETE / ON UPDATE
   SELECT tc.table_name, kcu.column_name, ccu.table_name AS foreign_table,
          rc.delete_rule, rc.update_rule
   FROM information_schema.table_constraints tc
   JOIN information_schema.key_column_usage kcu ON tc.constraint_name = kcu.constraint_name
   LEFT JOIN information_schema.referential_constraints rc ON tc.constraint_name = rc.constraint_name
   LEFT JOIN information_schema.constraint_column_usage ccu ON rc.unique_constraint_name = ccu.constraint_name
   WHERE tc.table_schema = 'public' AND tc.constraint_type = 'FOREIGN KEY';
   ```

3. **Detectá schema drift**
   Comparás lo que dice `schema.prisma` con lo que está en la DB. Listás cualquier diferencia.

4. **Auditá contra buenas prácticas**
   Revisá punto por punto:
   - ¿Las FK tienen `onDelete` explícito (no el RESTRICT por defecto)?
   - ¿Las columnas FK tienen `@@index`?
   - ¿Hay índices compuestos justificados por los patrones de acceso?
   - ¿Los campos de texto tienen `@db.VarChar(n)` con límites apropiados?
   - ¿Los timestamps de instantes usan `@db.Timestamptz`?
   - ¿Las tablas usan `@@map("snake_case")`?
   - ¿Hay campos marcados `?` sin justificación de negocio?

5. **Proponé el schema mejorado**
   - Explicás cada cambio y por qué lo hacés.
   - Mostrás el schema completo actualizado.
   - Advertís sobre cualquier migración destructiva (renombrado de tablas, cambio de tipos, drops).

6. **Indicás cómo aplicar los cambios**
   ```sh
   cd backend
   npm run prisma:migrate
   # Cuando Prisma pida nombre, ingresá algo descriptivo, ej: improve_schema_best_practices
   ```
