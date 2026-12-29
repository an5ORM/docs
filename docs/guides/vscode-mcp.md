---
layout: page
title: VS Code MCP Server
description: Model Context Protocol (MCP) server for AN5 ORM in VS Code, GitHub Copilot, Cursor, and Claude Desktop
---

# VS Code MCP Server

The [AN5 ORM Schema Tooling extension](https://marketplace.visualstudio.com/items?itemName=an5orm.an5-orm-vscode) (`an5-orm-vscode`) ships a native [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server over standard I/O (stdio).

This server bridges your database models, SQL execution engine, and schema workflows directly to AI agent assistants—including **GitHub Copilot in VS Code**, **Cursor**, **Claude Desktop**, and any standard MCP client.

---

## Architecture & Integration Flow

```mermaid
flowchart TD
  subgraph Clients["1. AI Agent Clients"]
    Copilot["GitHub Copilot (VS Code)"]
    Cursor["Cursor IDE (MCP)"]
    Claude["Claude Desktop"]
  end

  subgraph Server["2. AN5 ORM MCP Server (dist/mcp/server.js)"]
    RO["16 Read-Only Inspection Tools<br/>(readOnlyHint: true)"]
    Mut["7 Mutating Operations<br/>(confirm: true required)"]
    Safety["Safety Guards: Path Traversal & SQL Read Guard"]
  end

  subgraph Runtime["3. Workspace & Database Execution"]
    Workspace["Workspace Context<br/>(an5Schema/*.an5 · an5Orm.config.js)"]
    Engine["Database & Engine<br/>(@an5/adapters · @an5/orm)"]
  end

  Clients -->|"JSON-RPC (stdio)"| Server
  Server --> Workspace
  Server --> Engine
```

---

## 1. Quick Setup & Discovery

<div class="arch-grid-2">
  <div class="arch-module-card">
    <div class="arch-module-header">
      <div class="arch-module-title">
        <i class="fas fa-magic"></i> Automatic Discovery
      </div>
      <span class="arch-module-badge">VS Code 1.101+</span>
    </div>
    <p style="font-size: 0.9rem; color: #cbd5e1; margin-bottom: 12px;">
      The extension registers an automatic <code>mcpServerDefinitionProviders</code> handler. No configuration file needed.
    </p>
    <ul class="arch-item-list">
      <li class="arch-item">
        <code>Ctrl+Shift+P</code>
        <span class="arch-item-desc">Open Command Palette</span>
      </li>
      <li class="arch-item">
        <code>MCP: List Servers</code>
        <span class="arch-item-desc">Browse available servers</span>
      </li>
      <li class="arch-item">
        <code>Start AN5 ORM</code>
        <span class="arch-item-desc">Click to run immediately</span>
      </li>
    </ul>
  </div>

  <div class="arch-module-card">
    <div class="arch-module-header">
      <div class="arch-module-title">
        <i class="fas fa-terminal"></i> Workspace Install
      </div>
      <span class="arch-module-badge">Cursor / Portable</span>
    </div>
    <p style="font-size: 0.9rem; color: #cbd5e1; margin-bottom: 12px;">
      Writes resolved execution paths into the workspace <code>.mcp.json</code> (the portable format shared with other agent tools), preserving other servers.
    </p>
    <ul class="arch-item-list">
      <li class="arch-item">
        <code>AN5: Install MCP Server</code>
        <span class="arch-item-desc">Generate workspace config</span>
      </li>
      <li class="arch-item">
        <code>AN5: Show MCP Server Config</code>
        <span class="arch-item-desc">Inspect JSON definition</span>
      </li>
      <li class="arch-item">
        <code>Status Bar &gt; AN5 ORM</code>
        <span class="arch-item-desc">One-click quick actions</span>
      </li>
    </ul>
  </div>
</div>

### Sample Generated Workspace Configuration

When running **AN5: Install MCP Server** or inspecting via **AN5: Show MCP Server Configuration**, the server outputs the exact path to the active extension bundle:

```json
{
  "mcpServers": {
    "an5-orm": {
      "type": "stdio",
      "command": "/usr/bin/node",
      "args": [
        "~/.vscode/extensions/an5orm.an5-orm-vscode-1.3.12/dist/mcp/server.js"
      ],
      "cwd": "${workspaceFolder}"
    }
  }
}
```

> **Runtime Execution Note**: The server uses Node.js to launch the script. System Node and version manager binaries (`nvm`, `fnm`, `volta`, `asdf`) are fully supported. When running inside VS Code, the extension automatically discovers the host runtime path.

---

## 2. Workspace Context Discovery

When started, the MCP server analyzes your repository environment without requiring manual CLI arguments:

1. **Configuration**: Evaluates `an5Orm.config.js` or `an5Orm.config.cjs` to locate `schemaDir` (defaults to `an5Schema/`).
2. **Schema Files**: Scans `.an5` files up to 4 directory levels deep, filtering out `node_modules`, `.git`, `dist`, and `target`. If `an5Schema/` is empty, it falls back to scanning the project root.
3. **Database URL**: Automatically reads `DATABASE_URL` from active process environment variables or parses the workspace `.env` file.
4. **Local Engine**: Detects the project's installed `@an5/orm` and `@an5/adapters` packages to ensure scripts run against the project's exact dependency versions.

When `@an5/orm` is not resolved in the workspace, the built-in fallback `.an5` parser mirrors the ORM schema parser for `model` and `view` blocks: it handles braces inside attributes and triple-quoted `@@sql` blocks, empty schemas (`@@schema("")`), `@@map`, parenthesized/multi-word SQL types (`DECIMAL(10, 2)`, `DOUBLE PRECISION`), balanced attributes such as `@unique(map: "...")` and `@description("...")`, and read-only views (skipped by `an5_analyze_schema`).

---

## 3. Tool Reference (23 Tools)

Tools are organized into two distinct safety tiers:

<div class="arch-grid-2">
  <div class="arch-module-card">
    <div class="arch-module-header">
      <div class="arch-module-title">
        <i class="fas fa-eye"></i> Tier 1: Read-Only
      </div>
      <span class="arch-module-badge" style="background: rgba(56, 189, 248, 0.15); color: #38bdf8; border-color: rgba(56, 189, 248, 0.3);">Autonomous</span>
    </div>
    <div class="arch-subgroup">
      <div class="arch-subgroup-title">
        <i class="fas fa-shield-alt"></i> Safe &bull; readOnlyHint: true
      </div>
      <ul class="arch-item-list">
        <li class="arch-item"><code>an5_list_models</code> <span class="arch-item-desc">Overview of all models</span></li>
        <li class="arch-item"><code>an5_describe_model</code> <span class="arch-item-desc">Fields, types, relations</span></li>
        <li class="arch-item"><code>an5_get_relations</code> <span class="arch-item-desc">Relation graph (FK/LK)</span></li>
        <li class="arch-item"><code>an5_analyze_schema</code> <span class="arch-item-desc">Audit keys, indexes, audit</span></li>
        <li class="arch-item"><code>an5_read_schema_file</code> <span class="arch-item-desc">Read raw .an5 file</span></li>
        <li class="arch-item"><code>an5_describe_table</code> <span class="arch-item-desc">Columns &amp; constraints</span></li>
        <li class="arch-item"><code>an5_database_health</code> <span class="arch-item-desc">Latency &amp; connection check</span></li>
        <li class="arch-item"><code>an5_query_database</code> <span class="arch-item-desc">Read-only SELECT / CTE</span></li>
        <li class="arch-item"><code>an5_vector_search</code> <span class="arch-item-desc">Dense, BM25 &amp; hybrid search</span></li>
        <li class="arch-item"><code>an5_list_vector_collections</code> <span class="arch-item-desc">List external vector collections</span></li>
        <li class="arch-item"><code>an5_verify_query</code> <span class="arch-item-desc">Check SQL: columns, latency, samples</span></li>
        <li class="arch-item"><code>an5_preview_push</code> <span class="arch-item-desc">Dry-run the DDL db:push would run</span></li>
        <li class="arch-item"><code>an5_preview_cleanup</code> <span class="arch-item-desc">Dry-run orphan cleanup plan</span></li>
        <li class="arch-item"><code>an5_list_snapshots</code> <span class="arch-item-desc">List saved database snapshots</span></li>
        <li class="arch-item"><code>an5_preview_restore</code> <span class="arch-item-desc">Dry-run snapshot or dump restore</span></li>
        <li class="arch-item"><code>an5_generate_code</code> <span class="arch-item-desc">Schema/API context for the calling model</span></li>
      </ul>
    </div>
  </div>

  <div class="arch-module-card">
    <div class="arch-module-header">
      <div class="arch-module-title">
        <i class="fas fa-pen-nib"></i> Tier 2: Mutating
      </div>
      <span class="arch-module-badge" style="background: rgba(249, 115, 22, 0.15); color: #fb923c; border-color: rgba(249, 115, 22, 0.3);">confirm: true</span>
    </div>
    <div class="arch-subgroup">
      <div class="arch-subgroup-title">
        <i class="fas fa-user-shield"></i> Requires User Approval
      </div>
      <ul class="arch-item-list">
        <li class="arch-item"><code>an5_generate_client</code> <span class="arch-item-desc">TS/Python/.NET/Go/Rust/Java/Kotlin/Swift</span></li>
        <li class="arch-item"><code>an5_push_schema</code> <span class="arch-item-desc">Additive DDL push to DB</span></li>
        <li class="arch-item"><code>an5_pull_schema</code> <span class="arch-item-desc">Introspect DB into .an5</span></li>
        <li class="arch-item"><code>an5_migrate</code> <span class="arch-item-desc">diff, apply, rollback</span></li>
        <li class="arch-item"><code>an5_seed</code> <span class="arch-item-desc">Execute db:seed script</span></li>
        <li class="arch-item"><code>an5_cleanup</code> <span class="arch-item-desc">Drop orphan views, FKs &amp; tables</span></li>
        <li class="arch-item"><code>an5_snapshot</code> <span class="arch-item-desc">Create or restore database snapshots</span></li>
      </ul>
    </div>
  </div>
</div>

### Detailed Tool Specifications

| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `an5_list_models` | *(none)* | Returns the total count, physical table mapping, and field/relation summaries for every declared model. |
| `an5_describe_model` | `model: string` | Returns full field metadata (`sqlType`, `optional`, `primaryKey`, `unique`, `hasDefault`, `description`) and relation connections. |
| `an5_get_relations` | *(none)* | Returns an edge array representing foreign-key and local-key links between models (`one-to-many`, `many-to-one`). |
| `an5_analyze_schema` | *(none)* | Runs automated static analysis: flags missing primary keys, unindexed foreign keys, and missing audit timestamps (`createdAt`, `updatedAt`). |
| `an5_read_schema_file` | `file: string` | Returns full raw text of a `.an5` file. Validates that the target path is strictly within the workspace root to prevent path traversal. |
| `an5_describe_table` | `table: string` | Checks the schema model first (with column nullability, primary key, and `unique` metadata); if absent, inspects live database columns and indexes across PostgreSQL (`current_schema()`, `UDT_NAME` resolution for `pgvector`/array columns, `indisvalid`), SQL Server, MySQL, SQLite, and Google Sheets (header row introspection via `readRange`). |
| `an5_database_health` | *(none)* | Performs a round-trip connection probe, reporting connection state, provider (including `googlesheets` via live `listSheets()` verification returning `spreadsheetId` and `sheetCount`, and external vector stores via `$vectorHealth()`), and latency in milliseconds. |
| `an5_query_database` | `sql: string` | Executes read-only queries. Permits single-statement `SELECT` and read-only CTEs (`WITH ... SELECT`, including `WITH RECURSIVE`). Rejects multi-statements and mutation keywords (`INTO`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `REPLACE`, `GRANT`, `REVOKE`, `EXEC`/`EXECUTE`, `CALL`, `PRAGMA`, `ATTACH`, `DETACH`, `VACUUM`, `REINDEX`, `COPY`, `RETURNING`, `OUTFILE`, `DUMPFILE`, `LOCK`), including data-modifying CTEs. |
| `an5_vector_search` | `table: string`, `vector?: number[]`, `text?: string`, `take?: number`, `collection?: string`, `namespace?: string`, `vectorField?: string`, `distanceMetric?: string`, `alpha?: number`, `rrfK?: number`, `rerank?: boolean`, `includeText?: boolean` | Executes read-only dense vector similarity, NBase BM25 text, or dense+BM25 hybrid search on a SQL table, Google Sheets tab (including spaced/punctuated tab names), model, or external vector collection. Requires a non-empty finite `vector` and/or `text` query, caps `take` at 1-50 (default 10), and validates numeric ranges and identifiers. |
| `an5_list_vector_collections` | *(none)* | Lists external vector collections from the configured vector database (`$listVectorCollections()` across NBase, Qdrant, Chroma, Pinecone, Weaviate, and Milvus, with configured fallback) along with `provider` and `vectorOnly` status. |
| `an5_verify_query` | `sql: string` | Validates a read-only `SELECT` or `WITH ... SELECT` CTE against the live database, returning `valid`, `columns`, `latencyMs`, `rowCount` and up to 5 `sampleRows`; on failure it returns the driver error plus a hint to inspect the schema or run `db:push`. |
| `an5_preview_push` | *(none)* | Dry-runs `db:push` (`--dry-run`) and returns the DDL that would be applied, without touching the database. |
| `an5_preview_cleanup` | *(none)* | Dry-runs `db:cleanup --preview` and lists orphan views, blocking foreign keys, and tables not in the `.an5` schema without dropping anything. |
| `an5_list_snapshots` | *(none)* | Lists saved snapshots and logical dumps in `.an5/snapshots/` (SQLite `.bak` files or PostgreSQL/MySQL/SQL Server `.json`/`.json.gz` dumps via `db:snapshot list`), newest first. |
| `an5_preview_restore` | `file?: string` | Dry-runs `db:restore --preview` for a saved `.bak`, `.json`, or `.json.gz` snapshot (defaulting to the newest snapshot) without modifying the database. |
| `an5_generate_code` | `request: string`, `language?: string` | Returns schema and real generated API references for the calling model to write application code in `auto`, `typescript`, `python`, `dotnet`, `golang`, `rust`, `java`, `kotlin` or `swift`. Does not call an LLM, write files or execute SQL. |
| `an5_generate_client` | `language: string`, `outputDir?: string`, `confirm: boolean` | Triggers the code generator for `typescript`, `python`, `dotnet`, `golang`, `rust`, `java`, `kotlin` or `swift`. |
| `an5_push_schema` | `noSnapshot?: boolean`, `confirm: boolean` | Executes an additive schema sync (`db:push`) to create tables and add missing columns. Pass `noSnapshot: true` to skip the automatic pre-mutation SQLite snapshot. |
| `an5_pull_schema` | `confirm: boolean` | Overwrites local `.an5` schemas with introspected database structure (`db:pull`). |
| `an5_migrate` | `action: string`, `steps?: number`, `to?: string`, `preview?: boolean`, `allowDestructive?: boolean`, `noSnapshot?: boolean`, `confirm: boolean` | Manages schema migrations: `diff`, `generate`, `apply`, `rollback`, or `status`. Rollback takes either `steps` or a migration filename in `to`, not both; `allowDestructive: true` forwards `--allow-destructive` for `diff` or `generate`; `noSnapshot: true` forwards `--no-snapshot` for `apply` or `rollback`. |
| `an5_seed` | `confirm: boolean` | Populates the connected database using the project seed script (`db:seed`). |
| `an5_cleanup` | `preview?: boolean`, `noSnapshot?: boolean`, `confirm: boolean` | Drops orphan views, blocking foreign keys, and tables not represented in the `.an5` schema (`db:cleanup`). Supports `preview: true` for dry-run output and `noSnapshot: true` to skip the automatic SQLite snapshot; destructive runs require explicit `confirm: true`. |
| `an5_snapshot` | `action: string`, `compress?: boolean`, `tables?: string[]`, `pageSize?: number`, `maxRows?: number`, `file?: string`, `preview?: boolean`, `noSnapshot?: boolean`, `confirm: boolean` | Creates (`action: "create"`) or restores (`action: "restore"`) SQLite `.bak` snapshots or non-SQLite logical `.json`/`.json.gz` dumps in `.an5/snapshots/`. Create supports `compress: true` (`--compress`), `tables`, `pageSize`, and `maxRows` for logical dumps; confirmed restore forwards `--yes` and supports optional `file`, `preview: true`, and `noSnapshot: true`. |

---

## 4. Cursor & Claude Desktop Setup

### Claude Desktop

Open `claude_desktop_config.json`:
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

Add the server definition:

```json
{
  "mcpServers": {
    "an5-orm": {
      "command": "node",
      "args": [
        "/absolute/path/to/an5orm.an5-orm-vscode/dist/mcp/server.js"
      ],
      "cwd": "/path/to/your/project",
      "env": {
        "DATABASE_URL": "sqlserver://localhost:1433;database=mydb;user=sa;password=secret"
      }
    }
  }
}
```

### Cursor IDE

1. Open **Settings** &rarr; **Features** &rarr; **MCP**.
2. Click **+ Add New MCP Server**.
3. Select **Type**: `command` (stdio).
4. Paste the command and argument values obtained from **AN5: Show MCP Server Configuration**.

---

## 5. Security & Isolation Guarantees

- **Path Traversal Protection**: File operations in `an5_read_schema_file` verify that canonical paths remain strictly within the workspace boundary. Relative escapes (`../`) and external symlinks are rejected.
- **SQL Guardrails**: `an5_query_database` and `an5_verify_query` accept a single read-only `SELECT` or `WITH ... SELECT` CTE and block schema-altering statements, chained semicolons, data-modifying CTEs, and write queries (including `TRUNCATE`, `REPLACE`, `RETURNING`, `PRAGMA`, `ATTACH`/`DETACH`, `VACUUM`, `REINDEX`, `COPY`, `GRANT`/`REVOKE`).
- **Protocol Separation**: Standard output (`stdout`) is strictly reserved for JSON-RPC MCP messages. Diagnostic outputs and warnings are redirected to `stderr` (`[an5-orm-mcp]`) to prevent protocol corruption.
- **Credential Redaction**: Connection probe `stderr`, MCP `an5_verify_query` errors, and `an5_database_health` endpoint/error responses redact URI passwords (including unencoded `@`), key/value secrets (`password`, `pwd`, `privateKey`, `apiKey`, `token`, `accessToken`, `refreshToken`, `clientSecret`, `authToken`, `secret`), `?key=`/`&key=` query secrets, and `Bearer` tokens before returning them.
- **Mandatory Human Confirmation**: Destructive operations cannot be executed autonomously by an AI agent; the parameter `confirm: true` must be explicitly approved.

---

## 6. Extension UI & Agent Skills Sync

Beyond the MCP server, the `an5-orm-vscode` extension provides dedicated developer tools in the Activity Bar:

### Activity Bar Views

- **Connections (`an5.connections`)**: Securely manage database profiles. Test live connections, set active profile for tasks and debug terminals, or remove stale credentials.
- **Schema Explorer (`an5.schema`)**: Inspect parsed `.an5` models, primary keys, fields, and relations directly in the sidebar tree.
- **Project Actions (`an5.actions`)**: Fast one-click shortcuts for `an5 generate`, `an5 push` (`--dry-run` preview and confirmed push), `an5 pull`, `an5 migrate` (`status`, `diff`, `generate`, `apply --preview`/confirmed `apply`, `rollback --preview`/confirmed `rollback`), `an5 seed`, `an5 cleanup` (preview and execute), cross-provider snapshot/restore (`db:snapshot list`/`create` and `db:restore --preview`/confirmed `--yes` restore for SQLite `.bak` and non-SQLite `.json`/`.json.gz` dumps), and MCP installation.

### Workspace Tooling Webview

The connection manager webview is organized into five top-level tabs: **Connections** (with a profile count badge), **Explorer** (data and vector explorer), **Actions** (grouped **Schema & Sync**, **Migrations**, and **Snapshots & Cleanup** cards), **Settings** (project schema and client output paths), and **MCP & Agent** (descriptive cards for MCP configuration, agent skills, IDE rules, and registered MCP servers). Tabs expose ARIA `tablist`/`tab`/`tabpanel` state, support `ArrowLeft`, `ArrowRight`, `Home`, and `End` keyboard navigation, and scroll horizontally on narrow viewports.

The connection editor uses segmented ARIA sub-tabs for **Visual Builder** and **Raw Connection String**. Focused configure mode (for example, opening a connection configuration) hides the workspace tabs and unrelated panels so only the connection form is shown.

### Extension Updates

The extension checks the latest `an5ORM/an5OrmVScode` GitHub Release silently shortly after activation. Run **AN5: Check Extension Update (GitHub Releases)** (`an5.checkUpdate`) from the Command Palette or the status bar menu to check on demand. When a newer version is available, the prompt offers **Install Update** and **Open Release**. Installing downloads the `.vsix` over HTTPS from allowlisted GitHub hosts (`github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`) with no URL userinfo, follows up to five manual redirects while re-validating every hop against that allowlist, checks the downloaded file's ZIP magic bytes (`PK`), and verifies its SHA-256 against the release's `SHA256SUMS.txt` when that asset is present (a missing entry or mismatch aborts installation), installs the update into VS Code, and offers to reload the window. Each GitHub Release publishes `SHA256SUMS.txt` alongside the packaged `.vsix`.

### Agent Skills Synchronization

Running **AN5: Sync Agent Skills** (`an5.agentSkills.sync`) automatically provisions repository agent context:
1. Copies the managed ORM instructions template to `.agents/skills/an5-orm/SKILL.md`.
2. Inspects `an5Orm.config.js` and `package.json` npm scripts.
3. Updates the `<!-- AN5 agent context: start -->` block in `AGENTS.md` so coding assistants immediately recognize local project conventions without leaking credentials.

## Application code from a user request

Call `an5_generate_code` with `request` and optional `language`. It returns schema, configured client location and generated API references for the calling AI model to write the requested snippet. It does not invoke a separate LLM or write application files. Choose the language explicitly in multilingual workspaces. The installed ORM must export `prepareCodeRequest`; older builds report an upgrade error.

## Configure project paths and sign in to Google Sheets

The connection manager includes **Project configuration** for editing schema and client output paths without manually rewriting the ORM config. It preserves existing custom settings and writes a managed path block. Saving settings does not run generation or change the database.

Choose **Sheets**, then import a Google Desktop OAuth client JSON or enter the Client ID in **Google OAuth application setup**. Enable Sheets API and Drive API and configure consent/test users in your Google Cloud application. Click **Sign in with Google** and select a spreadsheet from the account. Tokens and OAuth client settings stay in VS Code SecretStorage, and the updated Sheets adapter refreshes access automatically.

The Google flow requests spreadsheet read/write access and Drive metadata to list files. It currently needs a local VS Code window: remote/Codespace extension hosts can continue using service accounts. A real OAuth client must be configured before testing with a Google account.
