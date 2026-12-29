---
layout: page
title: CLI Commands
description: Comprehensive guide for an5-cli workspace automation and an5Orm schema development commands
---

# CLI Commands

The AN5 ecosystem provides two sets of command-line tools:
1. **`an5-cli`**: The workspace orchestration, release automation, and local UI tool for monorepo development.
2. **`an5Orm` npm scripts**: Core ORM schema operations (generation, push, pull, migrations, seeding).

{% assign code = page.docs_code | default: 'typescript' %}
{% assign provider = page.docs_provider | default: 'sqlite' %}

<p class="guide-note">
  <strong>Active Context:</strong> Currently configuring commands for <strong>{{ code | capitalize }}</strong> with <strong>{{ provider | capitalize }}</strong>.
</p>

## Core Schema Commands (an5Orm)

Schema and database lifecycle operations are exposed by the published `@an5/orm` CLI through the `an5`, `an5-orm`, and `orm` binaries, and mirrored as npm scripts. In this repository run the scripts from `an5Orm/`; in a consuming project call the published CLI:

```bash
cd an5Orm && npm run <command>
npx @an5/orm <command>
```

### 0. Project Bootstrap (`init`, `dev`)

`init` scaffolds a project sandbox: `an5Orm.config.js` with an object-shaped `outputs.typescript` (`outputDir` + `metadataFile`), `.env` with a provider-appropriate `DATABASE_URL`, and starter `.an5` schemas in `an5Schema/`. It defaults to the `basic` template on SQLite.

```bash
# Templates: basic (default), rag-vector, or api
npx @an5/orm init --template basic
npx @an5/orm init -t rag-vector

# Providers: sqlite (default), postgres, mysql, or mssql
# Aliases: postgresql/pg -> postgres, sqlserver -> mssql (case-insensitive)
npx @an5/orm init --provider postgres --template rag-vector

# Also scaffold outputs.python (metadataFile: ./generated/python/an5_metadata.py)
npx @an5/orm init --provider postgres --python

# Overwrite existing config, .env, and starter schemas
npx @an5/orm init --force
```

Provider defaults and schema types:

| `--provider` | Default `DATABASE_URL` | Starter column types |
| --- | --- | --- |
| `sqlite` | `sqlite:./dev.sqlite` | `TEXT`, `BOOLEAN`, `DATETIME`, `VECTOR(1536)` |
| `postgres` | `postgres://postgres@localhost:5432/app` | `TEXT`, `BOOLEAN`, `TIMESTAMPTZ`, `VECTOR(1536)` |
| `mysql` | `mysql://root@localhost:3306/app` | `VARCHAR(64)`, `VARCHAR(255)`, `TEXT`, `BOOLEAN`, `DATETIME`, `JSON` |
| `mssql` | `Server=localhost;Database=app;Trusted_Connection=True;TrustServerCertificate=True;` | `NVARCHAR(64)`, `NVARCHAR(255)`, `NVARCHAR(MAX)`, `BIT`, `DATETIME2`, `VECTOR(1536)` |

`--template`/`-t` accepts a separate value or `--template=<name>`; `--provider`/`-p` accepts a separate value or `--provider=<name>`. Missing provider values, unknown providers, unknown templates, and unknown flags are rejected. Existing `an5Orm.config.js` and `.env` files and non-empty `.an5` schema sets are kept unless `--force`/`-f` is passed.

`dev` initializes the sandbox with the same flags when `an5Orm.config.js` is missing, then runs `db:push` and `generate` inside the target directory and prints the configured TypeScript output path:

```bash
npx @an5/orm dev
npx @an5/orm dev --provider postgres --python
```

### 1. Code Generation (`generate`)

Parses `.an5` schemas in `an5Schema/` and generates type-safe clients. With no `outputs` key in `an5Orm.config.js` (or no config file), every target is generated:

```bash
# Generate all clients (TypeScript, Python, .NET, Go, Rust, Java, Kotlin, Swift)
npm run generate
```

When `outputs` lists targets, `generate` emits only those, so a single-language project does not get seven unused client trees:

```javascript
outputs: {
  typescript: {
    outputDir: './generated/an5-client',
    metadataFile: './generated/an5-client/an5Metadata.ts',
  },
},
```

**Generated Artifacts:**
```text
an5Client/
├── typescript/     # TypeScript interfaces, metadata (an5Metadata.ts), and an5-ir.json
├── python/         # Python dataclasses (an5_client.py, an5_metadata.py)
├── dotnet/         # .NET entity classes and An5DbContext
├── golang/         # Go structs and TableClient[T]
├── rust/           # Rust models and client crate
├── java/           # Java entities, filters and An5DbContext
├── kotlin/         # Kotlin entities, filter DSL and An5Db
└── swift/          # Swift models and An5Db
```

When TypeScript output and metadata generation are both enabled, `generate` also writes a versioned schema IR document (`an5-ir.json`, `schemaVersion: "1.0.0"`) beside the configured metadata file. Generated TypeScript metadata includes `contractVersion` and Python metadata includes `contract_version`; adapters validate the semver major (`1`) and reject unsupported or malformed contract versions.

### 2. Schema Push (`db:push`)

Compares `.an5` definitions with the target database and safely applies additive changes (creates tables, adds missing columns). On PostgreSQL and SQLite the live push runs inside a transaction so partial failures roll back. Dotted/schema-qualified identifiers are split quote-aware, PostgreSQL view comparisons read schema names from `pg_views` and exclude `pg_catalog`/`information_schema` plus `pg_toast%`/`pg_temp_%` system views, and a `VECTOR(...)` column on PostgreSQL automatically provisions `pgvector` with `CREATE EXTENSION IF NOT EXISTS "vector"` when `vector` is not already installed.

```bash
npm run db:push
npm run db:push -- --dry-run
npm run db:push -- --no-snapshot
```

### 3. Schema Pull (`db:pull`)

Introspects an existing SQL Server, PostgreSQL, MySQL, or SQLite database and reverse-engineers `.an5`
model files (tables, indexes, defaults, and views). Other providers are refused by
name before any catalog query runs:

```bash
npm run db:pull
```

PostgreSQL introspection resolves extension/user-defined types (`pgvector` `VECTOR(n)`, schema-qualified extension types), canonicalizes type synonyms and spacing, strips balanced parentheses and schema-qualified casts without truncating nested expressions, and preserves covering/partial indexes as `@@index(..., include: [...], filter: "...")` with escaped option text round-tripping.

Existing model and view blocks are located with brace-balanced scanning and their
attributes are merged without clipping nested arguments. Models containing braces or
nested parentheses in attributes — such as `@default("{}")`,
`@description("... {}")`, filtered indexes, or `@default(now())` — are updated in place
without truncating the block, dropping relations or duplicate `@@map` directives, or
losing preserved `@default`/`@updatedAt` attributes.

### 4. Database Seeding (`db:seed`)

Populates the database with test and development data:

```bash
npm run db:seed
```

### 5. Migration Management (`db:migrate:*`)

Full lifecycle migration tooling (SQL Server, PostgreSQL, MySQL, and SQLite) with rollback and status reporting:

```bash
# Compare schema against database and preview diff
npm run db:migrate diff
npm run db:migrate diff -- --allow-destructive

# Generate timestamped SQL migration files
npm run db:migrate:generate
npm run db:migrate:generate -- --allow-destructive

# Apply pending migrations and record checksums in _an5_migrations
npm run db:migrate:apply
npm run db:migrate:apply -- --preview
npm run db:migrate:apply -- --no-snapshot
npm run db:migrate:apply -- --yes

# Roll back migrations
npm run db:migrate:rollback
npm run db:migrate:rollback -- --preview
npm run db:migrate:rollback -- --no-snapshot
npm run db:migrate:rollback -- --yes
npm run db:migrate:rollback -- 3
npm run db:migrate:rollback -- --to 2026-08-11T10-00-00_migration.sql

# Inspect migration history
npm run db:migrate:status
```

Destructive operations (`DROP COLUMN`, `DROP TABLE`, `DROP VIEW`, stale `DROP INDEX` / `DROP CONSTRAINT`) remain commented out by default; pass `--allow-destructive` to `diff` or `generate` to emit executable `DROP` SQL with risk warnings and explicit manual-rollback markers in `-- migrate:down`. Before running executable destructive SQL (`DROP`, `TRUNCATE`, `ALTER COLUMN` / `MODIFY COLUMN`), `db:migrate:apply` and `db:migrate:rollback` list the affected statements, prompt for interactive confirmation in TTY sessions unless `--yes` (`-y`) is passed, and on non-SQLite providers (`mssql`, `postgres`, `mysql`) write bounded pre-mutation JSON row backups in `.an5/snapshots/pre-migrate-*.json` (retaining the 5 newest backups, up to 1,000 rows per affected table) unless `--no-snapshot` is passed.

PostgreSQL migration diffing resolves pgvector/extension user-defined types and type synonyms, ignores invalid indexes, and splits dotted identifiers quote-aware (including `schema.table` names with dots inside quoted parts). PostgreSQL view migrations support schema-qualified create/replace/rollback while excluding `pg_toast%`/`pg_temp_%` system views. Rollback generation emits only the changed `TYPE` or nullable clause for `ALTER COLUMN`, and SQL statement splitting handles dollar-quoted (`$$...$$`/`$tag$...$tag$`) bodies.

Concurrent runs are serialized per provider: SQL Server takes an exclusive
application lock, PostgreSQL a transaction-scoped advisory lock, MySQL a
database-scoped `GET_LOCK`/`RELEASE_LOCK`, and SQLite a write transaction. Each
run re-reads migration history while holding the lock. `--preview` shows the SQL
without creating the history table or executing it. MySQL commits DDL
implicitly in the engine, while `_an5_migrations` records only completed
migrations — so a migration that fails partway stays unrecorded even though its
earlier DDL has already been applied.

### 6. Database Cleanup (`db:cleanup`)

Detects and drops views and tables that are no longer declared in your `.an5`
schema files on SQL Server, PostgreSQL, MySQL, and SQLite (views first, child
tables before parent tables, plus blocking foreign keys), while preserving
`_an5_migrations` and SQLite internal tables. Other providers are refused by
name before any catalog query runs. Dotted identifiers are split quote-aware, PostgreSQL catalog names are `quote_ident`-quoted, and schema scanning tracks brace depth and block comments so `@default("{}")` or comments cannot misclassify active tables as orphans.

```bash
# Preview the DROP statements without modifying the database
npm run db:cleanup -- --preview
# --dry-run is accepted as an alias

# Drop orphan views and tables (pass --no-snapshot to skip SQLite backup copy)
npm run db:cleanup
npm run db:cleanup -- --no-snapshot
```

On file-backed SQLite databases, `db:push`, `db:migrate:apply`, `db:migrate:rollback`, and `db:cleanup` automatically checkpoint WAL state and save a pre-mutation backup in `.an5/snapshots/` (retaining the 5 most recent snapshots per database file) unless `--preview`/`--dry-run` or `--no-snapshot` is passed.

### 7. Snapshots & Restore (`db:snapshot`, `db:restore`)

Inspect, manually create, and safely restore database snapshots in `.an5/snapshots/`:

- **File-backed SQLite**: stores binary `.an5/snapshots/*.bak` backups with WAL checkpointing and removes stale `-wal`/`-shm`/`-journal` sidecars on restore. Snapshot path resolution handles `file:`/`sqlite:` URI query/fragment parameters, `//localhost/` prefixes, and ADO `Data Source=...` strings while rejecting in-memory targets.
- **SQL Server, PostgreSQL, and MySQL**: streams paginated logical JSON dumps (`data-dump-<provider>.*.json`) or gzip-compressed dumps (`*.json.gz` with `--compress` / `-z` / `--gzip`) across user tables page by page without the 1,000-row migration cap (optional `--tables`, `--page-size`, `--max-rows`, and `--compress`). `list`/`--preview` inspect snapshot metadata with streaming SAX parsing and restore streams rows one at a time in foreign-key-safe order (child-first delete, parent-first insert, automatic SQL Server `SET IDENTITY_INSERT` and PostgreSQL `OVERRIDING SYSTEM VALUE` plus serial/identity sequence synchronization, native PostgreSQL array columns and `json`/`jsonb` scalars preserved, and interactive/`--yes` confirmation on non-SQLite databases).

```bash
# List available snapshots for the active database/provider
npm run db:snapshot -- list

# Create a manual SQLite .bak copy or a full paginated non-SQLite JSON dump
npm run db:snapshot -- create

# Stream a gzip-compressed logical dump for specific non-SQLite tables
npm run db:snapshot -- create --tables users,orders --page-size 500 --compress

# Preview restoring the latest snapshot (no files or rows modified)
npm run db:restore -- --preview

# Restore the latest snapshot (saves a pre-restore backup automatically)
npm run db:restore -- --yes

# Restore a specific snapshot filename without saving a pre-restore backup
npm run db:snapshot -- restore dev.sqlite.2026-12-10T20-00-00-000Z.bak --no-snapshot
```

---

## Workspace & Release CLI (an5-cli)

`an5-cli` automates changelog generation, cross-repo dependency synchronization, Git releases, and local dashboard management.

### Installation

```bash
cd an5Cli
npm install
npm run build
```

This registers the `an5-cli` executable:

```bash
npx an5-cli --help
```

### 1. Web UI Dashboard (`ui`)

Launches the development dashboard on port 5070 with repository statuses, diff inspectors, build/test buttons, and tunnel support:

```bash
# Start local UI on port 5070
npx an5-cli ui

# Launch UI and expose via localtunnel for mobile/remote access
npx an5-cli ui --tunnel --subdomain my-an5
```

### 2. Localtunnel Management (`tunnel`)

Expose local services securely for remote testing and webhook debugging:

```bash
# Start tunnel on default port 5070
npx an5-cli tunnel start

# Start tunnel with custom subdomain and port
npx an5-cli tunnel start --subdomain my-an5 --tunnel-port 5070

# Check tunnel status and stop
npx an5-cli tunnel status
npx an5-cli tunnel stop
```

### 3. Cross-Repo Impact Analysis (`impact`)

Analyzes which downstream repositories and packages are affected by changes in a given component:

```bash
npx an5-cli impact an5Adapters
```

### 4. Multi-Repo Synchronization (`sync`)

Rebuilds, runs tests, and updates documentation across all affected repositories:

```bash
# Sync and rebuild all repos affected by an5Orm
npx an5-cli sync an5Orm

# Skip docs or build steps during rapid iterations
npx an5-cli sync an5Orm --skip-docs
npx an5-cli sync an5Orm --skip-build
```

### 5. AI-Assisted Documentation (`doc` & `doc:diff`)

Generates or updates documentation using LLM analysis of code changes:

```bash
# Generate/improve documentation for a specific file or module
npx an5-cli doc an5Adapters/typescript/src/an5Adapter.ts

# Automatically update docs based on Git diff
npx an5-cli doc:diff an5Orm
```

### 6. Schema Formatting (`format`)

Enforces consistent column and attribute alignment across `.an5` files:

```bash
npx an5-cli format an5Schema/
```

### 7. Task Management (`tasks`)

Integrates with `an5-tasks` for managing development and review work:

```bash
# List tasks with optional status and priority filters
npx an5-cli tasks list
npx an5-cli tasks list --status todo
npx an5-cli tasks list --priority high

# Update or delete a task
npx an5-cli tasks update --id TASK-101 --status done
npx an5-cli tasks delete --id TASK-101
```

### 8. Release Automation (`release` & `ws`)

Automates changelog compilation, SemVer bumps, Git tags, and commits:

```bash
# Preview changes without modifying Git
npx an5-cli release --preview

# Release a single repository
npx an5-cli release an5Adapters --push --tag v0.2.13

# Release all modified submodules across the workspace
npx an5-cli ws . --push
```


Commit messages use current source changes and new files. Generic LLM output falls
back to file/API summaries; `--message` supplies an explicit message. Changelog
notes are generated separately. Ordinary commits accumulate `Unreleased` notes;
`--version` or `--tag` collects commits since the previous release and promotes
pending notes into a dated entry. For untagged workspace packages, the last
committed versioned changelog edit supplies the baseline. `--since <ref>` overrides
it with an ancestor of `HEAD`. Selected-file releases preserve unmatched pending
notes. `--changelog-file <path>` supplies reviewed notes instead of generated ones.

CLI argument validation rejects unknown `--` options and missing or flag-like values for value-taking options (`--tag`, `--message`, `--branch`, `--status`, `--priority`, `--id`, `--subdomain`, `--tunnel-port`, `--version`, `--since`, `--changelog-file`, `--files`). `--tunnel-port` must be an integer from `1` to `65535`, and `--version` requires semver and updates npm manifests plus `pyproject.toml`. `--verify-release` requires both `--tag` and `--push`, and `--since` requires `--version` or `--tag` with an ancestor of `HEAD`. Tag releases reject existing local or remote tags and verify `--tag` matches the package version. Unless previewing, the checkout must be on the target branch, selected `--files` releases reject unrelated staged/automatic changes, and `ws` rejects single-repository-only flags (`--tag`, `--version`, `--files`, `--verify-release`, `--changelog-file`, and `--since`).

```bash
# Preview release notes from a specific previous release
npx an5-cli release . --version 1.1.0 --since v1.0.0 --preview --skip-llm
```

---

## Configuration

### CLI Configuration (`.an5cli.json`)

Configure default behaviors in `.an5cli.json`:

```json
{
  "defaultTarget": "./an5Orm",
  "defaultBranch": "main",
  "preview": false,
  "push": false,
  "skipPrompt": false,
  "tunnel": {
    "subdomain": "my-an5",
    "port": 5070
  }
}
```

### Environment Variables

Configure database connection and LLM keys in `.env`:

```ini
# Database Connection (Active: {{ provider | capitalize }})
DATABASE_URL={% case provider %}{% when 'postgresql' %}postgres://user:password@localhost:5432/mydb{% when 'mysql' %}mysql://user:password@localhost:3306/mydb{% when 'sqlite' %}sqlite:///path/to/database.db{% when 'googlesheets' %}googlesheets://spreadsheetId;clientEmail=sa@project.iam.gserviceaccount.com;privateKey=your-key{% when 'nbase' %}nbase://localhost:1307{% when 'qdrant' %}qdrant://localhost:6333?collection=documents{% when 'chroma' %}chroma://localhost:8000?collection=documents{% when 'pinecone' %}pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret{% when 'weaviate' %}weaviate://localhost:8080?className=Document{% when 'milvus' %}milvus://localhost:19530?collection=documents{% else %}sqlserver://localhost:1433;database=mydb;user=sa;password=yourpassword{% endcase %}

# LLM Provider for automated commit messages & docs
LLM_PROVIDER=openai
LLM_API_KEY=sk-your-api-key
LLM_MODEL=gpt-4o-mini
```

---

## Next Steps

- [Configuration]({{ '/' | append: code | append: '/' | append: provider | append: '/guides/configuration/' | relative_url }}) - Detail config file options and schema mapping
- [Getting Started]({{ '/' | append: code | append: '/' | append: provider | append: '/guides/getting-started/' | relative_url }}) - Quickstart guide for {{ code | capitalize }}
