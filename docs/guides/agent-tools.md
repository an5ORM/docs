---
layout: page
title: AI Agent Tools
description: 8 intelligent tools for database operations and task management
---

# AI Agent Tools

an5 Agent provides **8 consolidated tools** for schema exploration, query generation, database operations, and task management.

In VS Code, the same capabilities are reachable without writing any integration code: the [an5OrmVScode](https://github.com/an5ORM/an5OrmVScode) extension ships an [MCP server]({{ '/guides/vscode-mcp/' | relative_url }}) exposing schema tools, read-only queries and the schema operations to Copilot and other MCP clients. It registers itself — run `MCP: List Servers` and start **AN5 ORM** — or run **AN5: Install MCP Server** to write the config file.

## Tool Overview

| Tool | Actions | Description |
|------|---------|-------------|
| `schema` | list, describe, relations | Explore data models |
| `query` | generate, explain, validate | Work with SQL queries |
| `database` | execute, describe, health, vector_search, list_collections | Database & vector operations |
| `generateClientCode` | - | Generate client code |
| `generateCode` | - | Request-specific application code through a model callback, or schema/API context for the calling model |
| `analyzeSchema` | - | Analyze schema issues |
| `retrieve` | schema, queries | Semantic search |
| `task` | create, list, update, delete | Manage tasks |

---

## schema

Explore database schema structure.

### Actions

| Action | Description | Required Params |
|--------|-------------|-----------------|
| `list` | List all models | - |
| `describe` | Get model details | `modelName` |
| `relations` | Get foreign keys | - (optional: `modelName`) |

### Examples

**List all models:**
```typescript
await agent.executeTool('schema', { action: 'list' });
// Returns: { models: [...], totalModels: 5 }
```

**Describe a model:**
```typescript
await agent.executeTool('schema', { 
  action: 'describe', 
  modelName: 'User' 
});
// Returns: { model: { name, fields, relations }, found: true }
```

**Get relations:**
```typescript
await agent.executeTool('schema', { 
  action: 'relations',
  modelName: 'User'  // Optional: filter by model
});
// Returns: { relations: [...] }
```

Each relation reports its model/field endpoints and the relation `type`. When the
schema declares `@description(...)` on the relation, the text is returned as
`description`.

---

## query

Work with SQL queries.

Generated SQL is dialect-aware: `mssql`/`tsql`, `postgres`/`postgresql`, `mysql`/`mysql2`/`mariadb` and
`sqlite` are all supported. The dialect comes from `ToolContext.connectionString` when
one is set, otherwise it is read off the SQL you pass in, defaulting to `mssql`.
Connection strings may be URIs (`postgres://`/`postgresql://`, `mysql://`/`mysql2://`/`mariadb://`,
`sqlserver://`/`mssql://`, `sqlite:`/`file:`) or ADO keyword strings (`Port=3306` for
MySQL; `Host=...` with `Port=5432`/`DbName=`/`SslMode=` for PostgreSQL; `Server=` or
`Data Source=` for SQL Server).
`generate` also grounds itself in the project `.an5` schema at `ToolContext.schemaPath`
— it resolves `@@map` physical table names and `@relation` foreign-key joins rather than
guessing them — so set `schemaPath` if you want joins that match your schema.

### Actions

| Action | Description | Required Params |
|--------|-------------|-----------------|
| `generate` | Generate SQL from natural language | `description` |
| `explain` | Analyze SQL query | `sql` |
| `validate` | Check SQL syntax | `sql` |

### Examples

**Generate SQL:**
```typescript
await agent.executeTool('query', {
  action: 'generate',
  description: 'Find all users with their orders',
  tables: ['User', 'Order']  // Optional
});
// Returns: { sql: 'SELECT ...', explanation: '...', tables: [...] }
```

**Explain query:**
```typescript
await agent.executeTool('query', {
  action: 'explain',
  sql: 'SELECT u.*, COUNT(o.id) FROM users u LEFT JOIN orders o ON u.id = o.userId GROUP BY u.id'
});
// Returns: { interpretedIntent: '...', estimatedComplexity: 'moderate', notes: [...] }
```

**Validate query:**
```typescript
await agent.executeTool('query', {
  action: 'validate',
  sql: 'UPDATE users SET name = "John"'  // Invalid: uses double quotes
});
// Returns: { isValid: false, errors: [...], suggestions: [...] }
```

---

## database

Database operations.

`describe` looks in the `.an5` schema first (and in the generated client metadata when no
`schemaPath` is set), reporting `source: 'schema'`; only an unknown table falls through to
live introspection over a single adapter connection. Live introspection covers PostgreSQL,
SQLite, MySQL, SQL Server, and Google Sheets, returning an `indexes` array next to
`columns` along with dialect-appropriate default schema names (`public`, `main`,
`googlesheets`, `mysql`, or `dbo`) across both schema/metadata resolution and live database probes.

`execute` runs a single read-only `SELECT` or `WITH ... SELECT` CTE (including `WITH RECURSIVE`), with optional named `params`. Multi-statement input, executable comments, and mutation keywords (`INTO`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `REPLACE`, `GRANT`, `REVOKE`, `EXEC`/`EXECUTE`, `CALL`, `PRAGMA`, `ATTACH`, `DETACH`, `VACUUM`, `REINDEX`, `COPY`, `RETURNING`, `OUTFILE`, `DUMPFILE`, `LOCK`) are rejected, including data-modifying CTEs.

Errors returned by the `database` tool's `execute`, `describe`, `health`, `vector_search`, and `list_collections` actions pass through credential redaction before being surfaced. URI passwords (including unencoded `@`), key/value secrets (`password`, `pwd`, `privateKey`, `apiKey`, `token`, `accessToken`, `refreshToken`, `clientSecret`, `authToken`, `secret`), `?key=`/`&key=` query secrets, and `Bearer` tokens are masked while unrelated keys such as `primaryKey=` are left intact.

### Actions

| Action | Description | Required Params |
|--------|-------------|-----------------|
| `execute` | Run read-only `SELECT` or `WITH ... SELECT` CTE | `sql` |
| `describe` | Get table structure (schema-first, with live PostgreSQL `UDT_NAME`, SQL Server, MySQL, SQLite, and Google Sheets header introspection) | `tableName` |
| `health` | Check SQL database, Google Sheets, or external vector store connectivity (`$vectorHealth()`) | - |
| `vector_search` | Run dense similarity, NBase BM25 `text`, or hybrid vector search (with optional `alpha`, `rrfK`, `rerank`, `includeText`, `collection`, `namespace`, `vectorField`, `distanceMetric`, `take` 1–50) | `tableName`, `vector` or `text`, `connectionString` |
| `list_collections` | Discover collections or namespaces across configured external vector stores (NBase, Qdrant, Chroma, Pinecone, Weaviate, and Milvus) | `connectionString` |

### Examples

**Execute query:**
```typescript
await agent.executeTool('database', {
  action: 'execute',
  sql: 'SELECT TOP 10 * FROM users',
  connectionString: process.env.DATABASE_URL
});
// Returns: { success: true, rows: [...], rowCount: 10 }
```

**Execute a read-only CTE:**
```typescript
await agent.executeTool('database', {
  action: 'execute',
  sql: 'WITH recent AS (SELECT id, email FROM users) SELECT email FROM recent',
  connectionString: process.env.DATABASE_URL
});
```

**Describe table (reads from schema first):**
```typescript
await agent.executeTool('database', {
  action: 'describe',
  tableName: 'User'
});
// Returns: { 
//   tableName: 'User',
//   source: 'schema',  // or 'database' if not in schema
//   columns: [...]
// }
```

**Health check:**
```typescript
await agent.executeTool('database', {
  action: 'health',
  connectionString: process.env.DATABASE_URL
});
// Returns: { connected: true, serverVersion: '...', latencyMs: 12 }
```

**List vector collections:**
```typescript
await agent.executeTool('database', {
  action: 'list_collections',
  connectionString: process.env.DATABASE_URL
});
// Returns: { success: true, provider: 'nbase', collections: ['docs', 'kb_v2'], collectionCount: 2 }
```

**Hybrid vector + BM25 search:**
```typescript
await agent.executeTool('database', {
  action: 'vector_search',
  tableName: 'docs',
  collection: 'kb_v2',
  vector: [0.12, 0.85, 0.44],
  text: 'oauth refresh token',
  alpha: 0.65,
  rrfK: 60,
  rerank: true,
  includeText: true,
  take: 5,
  connectionString: process.env.DATABASE_URL
});
// Returns: { success: true, provider: 'nbase', rows: [...], rowCount: 5 }
```

---

## generateClientCode

Generate type-safe client code from schema, for any language the ORM supports:
`typescript`, `python`, `dotnet`, `golang`, `rust`, `java`, `kotlin` or `swift`.

```typescript
await agent.executeTool('generateClientCode', {
  schemaPath: 'an5Schema',
  language: 'rust'  // or 'typescript' | 'python' | 'dotnet' | 'golang' | 'java' | 'kotlin' | 'swift'
});
// Returns: { success: true, files: [...], message: '...' }
```

The tool runs the real `@an5/orm` generator, so its output matches
`npm run generate` — the same files, with the same relations, filters and
metadata. Without `outputDir` it generates into a temporary directory, reads the
artifacts back and cleans up. When `An5Agent.process()` routes a client-code
request without an explicit `schemaPath`, it resolves the project's default
`an5Schema/` (or `schema/`) directory automatically.

```typescript
// Write straight into the project
await agent.executeTool('generateClientCode', {
  schemaPath: 'an5Schema',
  language: 'typescript',
  outputDir: 'an5Client/typescript',
});
```

---

## analyzeSchema

Analyze schema for design issues using `@an5/orm`'s `SchemaParser` (honoring `schemaPath`, composite/multiple `@@index` and `@@unique` directives, `@unique`/`@index` modifiers, and `@relation(fields: [...])` foreign keys while excluding read-only `view` blocks).

The built-in fallback scanner used when `@an5/orm` is not resolved handles the same block syntax without truncating on braces: `@default("{}")` and `@description("... {}")` stay intact, triple-quoted view `@@sql("""...""")` blocks are skipped cleanly, parameterized and multi-word SQL types (`DECIMAL(10, 2)?`, `DOUBLE PRECISION`, `CHARACTER VARYING`, `TIMESTAMP WITH TIME ZONE`) are recognized, `@@schema("")` and `@unique(map: "...")` are parsed, and read-only views are excluded from analysis and schema counts.

```typescript
await agent.executeTool('analyzeSchema', {
  schemaPath: 'an5Schema'
});
// Returns: {
//   issues: [...],
//   summary: { totalModels, totalFields, totalRelations, missingPrimaryKeys, missingIndexes }
// }
```

---

## retrieve

Semantic search over schema and query samples.

### Types

| Type | Description |
|------|-------------|
| `schema` | Find model definitions |
| `queries` | Find SQL examples |

### Examples

**Search schema:**
```typescript
await agent.executeTool('retrieve', {
  type: 'schema',
  query: 'user authentication and permissions',
  k: 3  // Optional: max results
});
// Returns: { results: [...], query: '...' }
```

**Search query samples:**
```typescript
await agent.executeTool('retrieve', {
  type: 'queries',
  query: 'aggregate sales by month'
});
// Returns: { results: [...], query: '...' }
```

---

## task

Manage tasks from code reviews.

### Actions

| Action | Description | Required Params |
|--------|-------------|-----------------|
| `create` | Create task from issue | `type`, `description` |
| `list` | List tasks | - (optional: `status`, `priority`) |
| `update` | Update task | `taskId` + `status`/`priority` |
| `delete` | Delete task | `taskId` |

### Examples

**Create task:**
```typescript
await agent.executeTool('task', {
  action: 'create',
  type: 'BUG',
  description: 'User email not validated properly',
  file: 'src/services/user.ts'
});
// Returns: { id: '...', title: '...', priority: 'medium', status: 'todo' }
```

**List tasks:**
```typescript
await agent.executeTool('task', {
  action: 'list',
  status: 'todo',
  priority: 'high'
});
// Returns: [{ id: '...', title: '...', ... }]
```

**Update task:**
```typescript
await agent.executeTool('task', {
  action: 'update',
  taskId: 'task-abc123',
  status: 'in-progress'
});
```

**Delete task:**
```typescript
await agent.executeTool('task', {
  action: 'delete',
  taskId: 'task-abc123'
});
// Returns: true
```

---

## Natural Language Processing

```typescript
import { An5Agent } from '@an5/agent';

// Registers the 8 default tools; optionally pass extra tools
const agent = new An5Agent();

// Ask questions in natural language
const result = await agent.process({
  userQuestion: 'Show me all users with their recent orders',
  toolContext: { connectionString: process.env.DATABASE_URL }
});

console.log(result.toolCalls);
console.log(result.answer);
```

## Best Practices

1. **Use `schema` tool first** - Understand your data structure before querying
2. **Validate with `query` tool** - Always validate SQL before executing
3. **Read from schema** - `database describe` reads from `.an5` files first
4. **Use parameterized queries** - Prevent SQL injection
5. **Check health** - Verify connection before operations

## generateCode

Accepts `request`, optional `language` (`auto`, `typescript`, `python`, `dotnet`, `golang`, `rust`, `java`, `kotlin`, `swift`), `projectRoot` and `schemaPath`. Automatic detection uses manifests directly in the selected project directory. Missing or multiple language markers require an explicit language.

The tool returns schema models, the configured client output directory and real generated API references. Configure `ToolContext.generateCode` with your application's model callback to return application code. Without a callback it returns `status: context_ready`; it does not pretend a snippet has been generated. Returned code is uncompiled and must be validated by the application. It never writes application files or executes SQL.

```ts
await agent.executeTool('generateCode', {
  request: 'Write a function that lists User email addresses',
  projectRoot: '/path/to/app',
  schemaPath: 'an5Schema',
  language: 'typescript',
}, {
  generateCode: async context => yourModel(JSON.stringify(context)),
});
```

`yourModel` is supplied by the application. Vietnamese code requests are also supported by `agent.process`. Requires an ORM build exporting `prepareCodeRequest`.
