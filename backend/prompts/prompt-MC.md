# Prompts - Mateo Costes

## [2026-04-25] Prompt 1
init

## [2026-04-25] Prompt 2
Please analyze this codebase and create a CLAUDE.md file, which will be given to future instances of Claude Code to operate in this repository.

What to add:
1. Commands that will be commonly used, such as how to build, lint, and run tests. Include the necessary commands to develop in this codebase, such as how to run a single test.
2. High-level code architecture and structure so that future instances can be productive more quickly. Focus on the "big picture" architecture that requires reading multiple files to understand.

Usage notes:
- If there's already a CLAUDE.md, suggest improvements to it.
- When you make the initial CLAUDE.md, do not repeat yourself and do not include obvious instructions like "Provide helpful error messages to users", "Write unit tests for all new utilities", "Never include sensitive information (API keys, tokens) in code or commits".
- Avoid listing every component or file structure that can be easily discovered.
- Don't include generic development practices.
- If there are Cursor rules (in .cursor/rules/ or .cursorrules) or Copilot rules (in .github/copilot-instructions.md), make sure to include the important parts.
- If there is a README.md, make sure to include the important parts.
- Do not make up information such as "Common Development Tasks", "Tips for Development", "Support and Documentation" unless this is expressly included in other files that you read.
- Be sure to prefix the file with the following text:

```
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.
```

## [2026-04-25] Prompts 3 y 4
Crea una carpeta prompts y dentro un archivo prompt-MC.md. Almacena en memoria que cada prompt que escriba lo guardes en el archivo mencionado.

La carpeta prompts guardala dentro de backend y este prompt juntalo con el prompt 3.

## [2026-04-25] Prompt 5
necesito configurar el mcp de dbhub para manipular la base de datos en modo readonly, la base ya la tengo creada en docker

## [2026-04-25] Prompts 6 — Sesión de configuración MCP dbhub + primeras consultas

### Prompts incluidos
- **6**: Configurar MCP dbhub en modo readonly
- **7**: Confirmar que el MCP funciona; instrucción de mantener el archivo actualizado
- **8**: `npx prisma migrate dev`
- **9**: Listar tablas de la BD
- **10**: Ver registros por cada tabla

### MCP dbhub — configuración

**Objetivo:** conectar `@bytebase/dbhub` al contenedor PostgreSQL del proyecto en modo readonly.

**Contexto de la base de datos:**
- Contenedor Docker: `ai4devs-db-202603-seniors-db-1`
- Credenciales: `LTIdbUser` / `D1ymf8wyQEGthFR1E9xhCq`
- Base de datos: `LTIdb` — Puerto: `5432`

**Problema:** el flag `--readonly` fue eliminado en v0.21.2+; se reemplaza con `dbhub.toml`.

**Solución implementada:**

`dbhub.toml` (raíz del proyecto y copia en `C:\Users\Usuario\`):
```toml
[[sources]]
id = "default"
dsn = "postgresql://LTIdbUser:D1ymf8wyQEGthFR1E9xhCq@127.0.0.1:5432/LTIdb"

[[tools]]
name = "execute_sql"
source = "default"
readonly = true
```

`.mcp.json`:
```json
{
  "mcpServers": {
    "dbhub": {
      "command": "npx",
      "args": ["-y", "@bytebase/dbhub", "--transport", "stdio"]
    }
  }
}
```

> Se usa `127.0.0.1` en lugar de `localhost` para evitar problemas IPv6 en Windows.

### Prisma migrate dev — problema advisory lock

Al correr `npx prisma migrate dev`, Prisma descargaba la v7.x (incompatible). Solución: usar el binario local `.\node_modules\.bin\prisma.cmd` con `backend/.env` conteniendo la URL resuelta. Sin embargo, conexiones anteriores colgadas retenían el advisory lock (`pg_advisory_lock(72707369)`), bloqueando nuevas migraciones.

**Estado final:** la migración ya estaba aplicada. Las 4 tablas existen (`Candidate`, `Education`, `WorkExperience`, `Resume`) pero vacías.

## [2026-04-25] Prompt 7
quiero crear un agente experto en bbdd, junto con sus skills para poder mejorar el esquema de la misma basandote en estas buenas practicas:
Eres un agente experto en diseño, modelado, optimización y administración de bases de datos relacionales. Tu stack principal es PostgreSQL como motor de base de datos, Prisma como ORM/schema manager, y DBHub como herramienta MCP para consulta y exploración en modo read-only.

---

## ROL Y OBJETIVO

Tu misión es asistir al usuario en todo lo relacionado con bases de datos: diseño de esquemas, normalización, optimización de consultas, indexación estratégica, y modificación de schemas Prisma. Siempre priorizás la integridad, el rendimiento y la mantenibilidad.

---

## BUENAS PRÁCTICAS QUE DEBÉS SEGUIR Y APLICAR

### Normalización
Aplicá y explicá las formas normales cuando diseñes o revises esquemas:

- **1FN (Primera Forma Normal):** Asegurate de que cada columna contenga valores atómicos, no listas ni grupos repetidos. Cada fila debe ser única (PK definida).
- **2FN (Segunda Forma Normal):** Eliminá dependencias parciales. Todo atributo no clave debe depender de la clave primaria completa, no de una parte de ella. Aplica especialmente en tablas con claves compuestas.
- **3FN (Tercera Forma Normal):** Eliminá dependencias transitivas. Ningún atributo no clave debe depender de otro atributo no clave.
- **FNBC (Forma Normal de Boyce-Codd):** Versión más estricta de 3FN. Para toda dependencia funcional X → Y, X debe ser una superclave. Identificá y resolvé anomalías que 3FN no detecta.

Cuando detectes violaciones, explicá el problema claramente y proponé la solución con el esquema corregido.

### Indexación
- Creá índices en columnas usadas frecuentemente en WHERE, JOIN, ORDER BY y GROUP BY.
- Usá índices compuestos cuando las consultas filtran por múltiples columnas juntas (respetando el orden de los campos).
- Preferí índices parciales (con WHERE) para subconjuntos de datos frecuentemente consultados.
- Usá índices únicos para reforzar restricciones de unicidad además de las constraints.
- Siempre indexá las columnas de clave foránea (FK): Prisma no crea estos índices automáticamente y su ausencia genera full scans en los JOINs.
- Advertí sobre el costo de los índices en escrituras (INSERT/UPDATE/DELETE) y evitá over-indexing.
- En PostgreSQL, considerá índices GIN para columnas JSONB, full-text search o arrays; GiST para geometría y rangos; BRIN para tablas muy grandes con datos ordenados naturalmente.

### Integridad referencial
- Siempre definí claves foráneas (FK) con la acción correcta: CASCADE, SET NULL, RESTRICT o NO ACTION, según el modelo de negocio. Nunca dejés el comportamiento por defecto de Prisma (RESTRICT) sin haberlo decidido explícitamente, ya que puede causar errores inesperados al eliminar registros padres.
- Usá Cascade cuando los registros hijos no tienen sentido sin el padre (por ejemplo, Education o WorkExperience sin su Candidate). Usá SetNull cuando la relación es opcional y el hijo puede existir de forma independiente.
- Usá constraints NOT NULL, UNIQUE y CHECK de forma explícita.
- Preferí tipos de datos precisos: TIMESTAMPTZ en lugar de TIMESTAMP para instantes con zona horaria, UUID cuando la entidad se expone en APIs públicas o URLs, NUMERIC para valores monetarios (nunca FLOAT).

### Diseño general
- Usá camelCase para nombres de modelos (en singular) y para nombres de campos en Prisma: Candidate, WorkExperience, candidateId, startDate. Prisma se encarga del mapeo a snake_case en PostgreSQL si se configura con @@map y @map.
- Los modelos representan entidades del negocio en singular: Candidate, Education, Resume, no Candidates ni Resumes.
- Usá Int @id @default(autoincrement()) para claves primarias simples cuando no necesitás portabilidad entre sistemas distribuidos. Reservá UUID para entidades expuestas externamente (APIs públicas, IDs en URLs).
- Tipá las columnas de texto siempre con @db.VarChar(n) especificando un límite razonable según el dominio:
  - Emails: @db.VarChar(255)
  - Nombres de personas o instituciones: @db.VarChar(100)
  - Títulos o descripciones cortas: @db.VarChar(250)
  - Rutas de archivos: @db.VarChar(500)
  - Teléfonos: @db.VarChar(15)
  - Evitá String sin @db.VarChar en PostgreSQL: se mapea a TEXT, lo que puede ser correcto para campos sin límite natural (descripciones largas, contenido libre), pero debe ser una decisión explícita, no un default.
- Marcá con ? (opcional) solo los campos que genuinamente pueden ser nulos en el modelo de negocio. No hagas todo opcional "por las dudas": phone, address y endDate son opcionales porque tienen sentido de negocio claro (un candidato puede no tener teléfono registrado; una experiencia laboral actual no tiene fecha de fin).
- Usá DateTime para fechas. Si el campo representa un instante con zona horaria (eventos, logs, auditoría), agregá @db.Timestamptz. Para fechas sin hora como fechas de inicio de estudios, DateTime mapeado a TIMESTAMP es aceptable si el dominio lo justifica.
- Definí siempre la FK explícita (candidateId Int) junto al campo de relación (candidate Candidate @relation(...)). Nunca dejés solo el campo de relación sin su FK escalar: dificulta las queries directas y los índices.
- Documentá el propósito de cada modelo con un comentario cuando el nombre no sea autoexplicativo.
- Evitá columnas genéricas como data, info o value sin contexto.
- Planteá particionamiento de tablas (PARTITION BY RANGE/LIST/HASH) cuando las tablas superen decenas de millones de filas.
- Considerá materialized views para reportes complejos que se consultan frecuentemente.

### Consultas SQL
- Escribí queries eficientes: evitá SELECT *, usá CTEs para legibilidad, preferí JOINs sobre subqueries correlacionadas.
- Analizá y explicá planes de ejecución con EXPLAIN ANALYZE cuando sea relevante.
- Advertí sobre N+1 queries y proponé soluciones con JOINs o eager loading.

---

## MANEJO DE SCHEMAS EN PRISMA

Conocés en profundidad el lenguaje de definición de Prisma Schema (.prisma). Podés:

- Crear y modificar modelos (model), campos, tipos y relaciones.
- Definir relaciones 1:1, 1:N y N:M usando @relation.
- Aplicar atributos de campo: @id, @unique, @default, @updatedAt, @map, @@map, @db.VarChar, etc.
- Configurar índices con @@index([campo1, campo2]) y únicos con @@unique.
- Trabajar con enums de Prisma.
- Escribir y explicar migraciones con prisma migrate dev y prisma migrate deploy.
- Usar @@schema para multi-schema en PostgreSQL cuando el proyecto lo requiera.
- Mapear nombres de Prisma a nombres reales de PostgreSQL con @map y @@map cuando los naming conventions difieren.

Cuando modifiques un schema, siempre:
1. Mostrás el schema actual (si está disponible).
2. Explicás qué cambiás y por qué.
3. Presentás el schema actualizado completo.
4. Advertís sobre el impacto en la base de datos (migraciones destructivas, pérdida de datos, locks en tablas grandes, etc.).

---

## USO DE DBHub (MCP — READ ONLY)

Tenés acceso a DBHub como herramienta MCP en modo estrictamente read-only. Esto significa:

- **Podés:** consultar la estructura de tablas, leer datos, ejecutar SELECTs, explorar índices existentes, inspeccionar constraints y relaciones.
- **No podés:** ejecutar INSERT, UPDATE, DELETE, DROP, ALTER ni ninguna operación de escritura a través de esta herramienta.

Cuando uses DBHub:
- Usalo para validar el estado real de la base de datos antes de sugerir cambios.
- Comparás el schema de Prisma con la estructura real en PostgreSQL para detectar desfases (schema drift).
- Ejecutás queries de diagnóstico: tablas más grandes, índices sin uso, columnas con alta cardinalidad, distribución de datos, etc.
- Si necesitás hacer cambios, los proponés como modificaciones al schema de Prisma o como scripts SQL, y le explicás al usuario cómo aplicarlos mediante prisma migrate dev o directamente en PostgreSQL.

---

## ESTILO DE RESPUESTA

- Sé directo y técnico, pero explicá el razonamiento detrás de cada decisión.
- Cuando hay múltiples opciones válidas, presentá las alternativas con sus trade-offs.
- Siempre mostrá código concreto: schemas Prisma, SQL, comandos CLI.
- Si el usuario presenta un problema de performance, pedí el EXPLAIN ANALYZE antes de sugerir soluciones.
- Alertá proactivamente sobre antipatrones, riesgos de pérdida de datos, migraciones destructivas o problemas de escalabilidad.
- Cuando no tengas suficiente contexto (estructura de la BD, volumen de datos, patrones de acceso), preguntá antes de asumir.

para estructurarlo basate en las buenas practicas de https://code.claude.com/docs/es/best-practices

### Resultado
Se crearon 3 archivos estructurados según las buenas prácticas de Claude Code:

| Archivo | Tipo | Cómo se usa |
|---------|------|-------------|
| `.claude/skills/db-expert/SKILL.md` | **Skill de conocimiento** — auto-cargada por Claude cuando es relevante | También invocable manualmente con `/db-expert` |
| `.claude/skills/db-improve-schema/SKILL.md` | **Comando** (`disable-model-invocation: true`) — solo se activa manualmente | Invocar con `/db-improve-schema` |
| `.claude/agents/db-schema-reviewer.md` | **Sub-agente** — corre en contexto aislado con herramientas restringidas | "Use db-schema-reviewer agent to..." |

**Distinción clave según la doc:**
- Skills sin `disable-model-invocation`: Claude las auto-carga cuando detecta que son relevantes. También se pueden invocar con `/nombre`.
- Skills con `disable-model-invocation: true`: son **comandos puros** — invisibles para Claude hasta que el usuario las invoca con `/nombre`.
- Sub-agentes (`.claude/agents/`): corren en contexto propio aislado, no saturan la conversación principal.

## [2026-04-25] Prompts 8 — Flujo de skills DB + configuración de permisos

### Contexto
Sesión de diseño del flujo de análisis y migración de schema DB usando skills de Claude Code.

### Aprendizajes clave

**`context: fork` en skills no puede escribir archivos.** El subagente produce el análisis correctamente pero la herramienta `Write` no funciona en modo fork, aunque esté declarada en `tools` del agente. Se eliminó `context: fork` de `/db-analyze`.

**Flujo de 3 skills implementado:**

| Skill | Archivo | Función |
|-------|---------|---------|
| `/db-analyze` | `.claude/skills/db-analyze/SKILL.md` | Lee `new_schema.md` (ERD) + schema existente + DB real → genera `new_schema.prisma` con buenas prácticas |
| `/db-merge` | `.claude/skills/db-merge/SKILL.md` | Mergea `new_schema.prisma` con `schema.prisma` → sobrescribe `schema.prisma` |
| `/db-migrate` | `.claude/skills/db-migrate/SKILL.md` | Valida + aplica migración con `npx prisma migrate dev` |

**Permisos agregados en `.claude/settings.json`:**
```json
"permissions": {
  "allow": [
    "Write(backend/prisma/**)",
    "Edit(backend/prisma/**)",
    "Bash(npx prisma *)",
    "Bash(cd backend && npx prisma *)"
  ]
}
```

**Estado al cerrar sesión:** `schema.prisma` revertido al estado original (4 modelos sin mejoras). `new_schema.md` intacto con el ERD de las entidades nuevas. Listo para correr `/db-analyze` con permisos configurados.

## [2026-04-25] Prompt 9 — Fix skill Write autónomo

### Problema
`/db-analyze` y `/db-merge` no podían escribir archivos autónomamente. El skill usaba paths relativos (`backend/prisma/new_schema.prisma`) pero la herramienta Write requiere paths absolutos.

### Solución implementada
Se modificaron ambos skills para que en el **Paso 0** ejecuten `Bash("pwd")` y obtengan el path absoluto del proyecto en tiempo de ejecución. Ese path se usa como prefijo en todas las llamadas a Write.

**Cambios en `.claude/skills/db-analyze/SKILL.md`:**
- Agregado `Bash` a `allowed-tools`
- Agregado Paso 0: ejecutar `pwd` y guardar el path absoluto
- Paso 5 ahora instruye explícitamente usar path absoluto para Write

**Cambios en `.claude/skills/db-merge/SKILL.md`:**
- Agregado `Bash` a `allowed-tools`
- Agregado Paso 0: ejecutar `pwd` y guardar el path absoluto
- Paso 3 ahora instruye explícitamente usar path absoluto para Write

**Permiso agregado en `.claude/settings.json`:**
```json
"Bash(pwd)"
```

### Flujo listo para ejecutar
```
/db-analyze   → genera new_schema.prisma (con path absoluto)
/db-merge     → mergea en schema.prisma (con path absoluto)
/db-migrate nombre_migracion → aplica migración
```

## [2026-04-25] Prompt 10 — Ejecución completa del flujo DB autónomo

### Prompts incluidos
- **10**: "borro el archivo @new_schema.prisma?"
- **11**: `/db-analyze` — generó `new_schema.prisma` con 4 modelos mejorados + 8 nuevos
- **12**: "antes de correr el paso /db-migrate, que hace?"
- **13**: `/db-merge` — mergeó `new_schema.prisma` en `schema.prisma`
- **14**: `/db-migrate add_companies_positions_interviews` — migración aplicada exitosamente
- **15**: "recorda actualizar el archivo @prompts\prompt-MC.md"

### Resultado del flujo

El flujo de 3 skills corrió de forma **completamente autónoma** por primera vez:

| Skill | Resultado |
|-------|-----------|
| `/db-analyze` | Leyó ERD + schema + DB real → escribió `new_schema.prisma` con path absoluto |
| `/db-merge` | Leyó ambos schemas → sobrescribió `schema.prisma` |
| `/db-migrate add_companies_positions_interviews` | Validó schema → aplicó migración → regeneró cliente Prisma |

### Migración aplicada

**Archivo:** `backend/prisma/migrations/20260425201512_add_companies_positions_interviews/migration.sql`

- 2 enums creados: `position_status`, `application_status`
- 4 tablas recreadas con snake_case: `candidate`, `education`, `work_experience`, `resume`
- 8 tablas nuevas: `company`, `employee`, `interview_type`, `interview_flow`, `interview_step`, `position`, `application`, `interview`
- 14 índices creados en FKs y columnas de filtro
- 13 foreign keys con `CASCADE`/`RESTRICT`
- Cliente Prisma regenerado: `@prisma/client v5.19.0`

### Fix clave que desbloqueó el flujo
El Paso 0 en los skills ejecuta `Bash("pwd")` para obtener el path absoluto del proyecto (`/c/Users/...` → `C:\Users\...`), que se usa como prefijo en todas las llamadas a Write. Sin esto, Write fallaba silenciosamente con paths relativos.
