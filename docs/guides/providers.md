---
layout: page
title: Database Providers
description: "Complete guide for all supported AN5 ORM database and vector providers: PostgreSQL, SQL Server, MySQL, SQLite, Google Sheets, NBase, Qdrant, Chroma, Pinecone, Weaviate, Milvus."
---

{% assign code = page.docs_code | default: 'typescript' %}
{% assign provider = page.docs_provider | default: 'sqlite' %}

# Database Providers

<p class="guide-note">
  <strong>Selected Provider:</strong> You are currently viewing documentation targeting <strong>{{ provider | capitalize }}</strong>.
  The specifications, connection string formats, and type mappings below are aligned with your selection.
</p>

AN5 ORM supports relational databases, Google Sheets serverless tables, and 6 dedicated vector database engines.

---

## Quick Comparison

| Provider | Protocol | Dialect | Pagination | Parameters | Vector Search | CLI Push / Pull / Migrate / Cleanup |
|---|---|---|---|---|---|---|
| **PostgreSQL** | `postgres://`, `postgresql://`, libpq/ADO | Postgres SQL | `LIMIT / OFFSET` | `%s`, `$1` | Native via `pgvector` | `db:push`, `db:pull`, `db:migrate`, `db:cleanup` |
| **SQL Server** | `sqlserver://`, `mssql://`, `ADO/ODBC` | T-SQL | `OFFSET ... FETCH` | `@p_0`, `?` | Native (2025) / In-memory | `db:push`, `db:pull`, `db:migrate`, `db:cleanup` |
| **MySQL** | `mysql://`, `mysql2://`, `mariadb://`, ADO | MySQL / MariaDB | `LIMIT / OFFSET` | `?`, `%s`, `@name` | In-memory fallback | `db:push`, `db:pull`, `db:migrate`, `db:cleanup` |
| **SQLite** | `sqlite://`, `sqlite:`, `file:`, `.db`, `.sqlite`, ADO `Data Source=` | SQLite3 | `LIMIT / OFFSET` | `?` | Native (sqlite-vec / built-in distance functions / `json_each`) | `db:push`, `db:pull`, `db:migrate`, `db:cleanup` |
| **Google Sheets** | `googlesheets://` | In-memory query | Array slicing | N/A | In-memory (`SheetsTableClient.vectorSearch`, TypeScript only) | Serverless sync |
| **Vector DBs** (NBase, Qdrant, Chroma, Pinecone, Weaviate, Milvus) | `nbase://`, `qdrant://`, `chroma://`, `pinecone://`, `weaviate://`, `milvus://` | Vector Engine | Vector `topK` | N/A | Native Vector Store / ANN | Vector indexing |

Named parameters passed as a map (`adapter.exec(query, { id: 1 })`) bind `@name` placeholders to each driver's native form: PostgreSQL converts them to `$1, $2, ...`, MySQL and Google Sheets convert them to their positional placeholder, and SQL Server and SQLite bind `@name` natively. Substitution skips SQL string literals (including MySQL backslash and SQL doubled-quote escapes), quoted/bracketed identifiers, PostgreSQL dollar-quoted strings, `--`/`/* */` comments, `@@` system variables, and undeclared `@name` references; the latter are left in the SQL untouched.

In the TypeScript adapter, `$queryRawUnsafe`, `$executeRaw`, and `$executeRawUnsafe` also accept positional values using dialect-native placeholders: `$1`, `$2`, ... on PostgreSQL (a placeholder may be reused or referenced out of order) and `?` on SQLite and MySQL. Translation skips string literals, quoted/bracketed identifiers, `--`/`/* */` comments, and PostgreSQL dollar-quoted blocks. Python's `query_raw`/`execute_raw` translate portable `$N` (with reuse/out-of-order binding) and `?` to `%s` on PostgreSQL/MySQL or to `?` on SQLite/SQL Server, leaving queries that already contain the dialect's native placeholder untouched. Python's translator skips string literals, quoted identifiers, comments, and PostgreSQL dollar-quoted blocks, and escapes literal `%` when rewriting to `%s`. Generated `.NET`, Go, and Rust clients apply the same connection detection and SQLite path rules as the adapters (`IsSqliteDataSource` in `An5Provider.Detect()`, Go `detectDialect()`/`NormalizeSqliteDsn()`, and Rust `Dialect::detect()`), including SQL Server `Data Source=<host>` preservation; generated Swift resolves its SQLite path through `An5Db.path()`, which extracts ADO `Data Source=...`, strips `sqlite://`/`sqlite:` prefixes and query parameters, and preserves POSIX absolute paths.

---

## 1. PostgreSQL

### Connection String
```ini
DATABASE_URL=postgres://user:password@localhost:5432/dbname?sslmode=disable
# or
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
# or ADO / libpq keyword form
DATABASE_URL=Host=localhost;Port=5432;Database=dbname;Username=user;Password=password;SSL Mode=Require
```

### Features & Capabilities
* **Dialect**: Standard ANSI SQL with PostgreSQL extensions.
* **Connection formats**: Accepts `postgres://`/`postgresql://` URIs and libpq/ADO keyword strings (`Host=...;Port=5432;Database=...;Username=...`). The TypeScript adapter maps either form to `pg.Pool` options (`SSL Mode`, `Timeout`/`Connection Timeout` in seconds), and the Java runtime converts ADO strings to `jdbc:postgresql://` URLs (including `Search Path` as `currentSchema`).
* **Pagination**: Uses `LIMIT {take} OFFSET {skip}`.
* **Parameters**: Placeholder `%s` in Python, `$1, $2` in native drivers.
* **Types**: Supports `INTEGER`, `BIGINT`, `TEXT`, `VARCHAR`, `BOOLEAN`, `TIMESTAMP WITH TIME ZONE`, `JSONB`, `BYTEA`.
* **Schema Tools**: Full support for `db:push`, `db:pull`, `db:migrate:*`, and `db:cleanup` across tables, indexes, unique constraints (`map:`), defaults, non-default schemas (`@@schema`), extension types (`VECTOR(n)`), and views.
* **Vector Search**: Native integration with `pgvector` extension. Cosine distance (`<=>`), L2 distance (`<->`), and inner product (`<#>`).

---

## 2. SQL Server (MSSQL)

### Connection String
```ini
# Semicolon-delimited native form
DATABASE_URL=sqlserver://localhost:1433;database=mydb;user=sa;password=YourPassword123!;trustServerCertificate=true
# RFC URI form with credentials, optional IPv6 host, database path, and query options
DATABASE_URL=mssql://sa:YourPassword123%21@localhost:1433/mydb?encrypt=false&trustServerCertificate=true
# ADO/ODBC keyword form (scheme-less)
DATABASE_URL=Server=localhost,1433;Database=mydb;User ID=sa;Password=YourPassword123!;Encrypt=yes
```

### Features & Capabilities
* **Dialect**: Microsoft Transact-SQL (T-SQL).
* **Connection formats**: Accepts native `sqlserver://` semicolon strings, RFC `sqlserver://`/`mssql://` URIs (credentials, IPv6 hosts, database path segment, and query options), and schemaless ADO/ODBC keyword strings (`Server=host,port;Database=...`). In the TypeScript adapter, percent-encoded credentials and values are decoded and boolean/timeout options such as `Encrypt`/`TrustServerCertificate` (`true`/`false`/`1`/`0`/`yes`) and `Connection Timeout`/`Connect Timeout` (seconds) are normalized. SQL Server `Data Source=sqlhost,1433;Initial Catalog=app` is detected as SQL Server rather than SQLite in every runtime and generated `.NET`, Go, and Rust client.
* **Pagination**: Uses `ORDER BY ... OFFSET {skip} ROWS FETCH NEXT {take} ROWS ONLY`.
* **Parameters**: Placeholders `@p_0`/`@p_1` (TypeScript), `@p1`/`@p2` (Go), or `?`.
* **Types**: Supports `INT`, `BIGINT`, `NVARCHAR`, `VARCHAR`, `BIT`, `DATETIME2`, `VARBINARY`.
* **Schema Tools**: Full support for `db:push`, `db:pull`, `db:migrate:*`, `db:cleanup`, and schema catalog reflection via `sys.*`.
* **Pull & migrate parity**: `db:pull` keeps byte-length `VARCHAR`/`CHAR` sizes (only UTF-16 `NVARCHAR`/`NCHAR` halve `max_length`), preserves non-default `DATETIME2`/`TIME`/`DATETIMEOFFSET` scale and native `VECTOR(n)`, writes covered/filtered indexes as `@@index(..., include: [...], filter: "...")`, and qualifies view names with their schema. `db:migrate` reads `vector_dimensions`/`vector_base_type_desc`, normalizes SQL Server type whitespace, `VECTOR(n, float32)` and the default `(7)` scale, and strips leading `--`/`/* */` comments before comparing view bodies, so a pulled schema diffs in sync without spurious `ALTER COLUMN` or `CREATE_VIEW` changes.
* **Vector Search**: Native support in SQL Server 2025 via `VECTOR_DISTANCE()`, with automatic fallback to in-memory cosine ranking on earlier versions.

---

## 3. MySQL / MariaDB

### Connection String
```ini
DATABASE_URL=mysql://user:password@localhost:3306/mydb
# or
DATABASE_URL=mysql2://user:password@localhost:3306/mydb
# or
DATABASE_URL=mariadb://user:password@localhost:3306/mydb
# or ADO/ODBC keyword form
DATABASE_URL=Server=localhost,3306;Database=mydb;User ID=root;Password=secret;SslMode=None
```

### Features & Capabilities
* **Dialect**: MySQL 8.0+ and MariaDB 10.5+.
* **Connection formats**: Accepts `mysql://`, `mysql2://`, and `mariadb://` URIs plus ADO/ODBC keyword strings (`Server=host,port;Database=...;User ID=...`; `AllowPublicKeyRetrieval`/`AllowUserVariables`). The TypeScript adapter parses ADO strings into `mysql2` pool options (TLS via `SslMode`, `Connect Timeout`/`Connection Timeout` in seconds) and enables `allowPublicKeyRetrieval` on loopback connections when no security option is set.
* **Pagination**: Uses `LIMIT {take} OFFSET {skip}`.
* **Identifiers**: Enclosed in backticks (`` `table`.`column` ``).
* **Parameters**: Positional `?` placeholders in TypeScript, Go, Java, Kotlin, and Rust; `%s` in Python; named `@name` placeholders in .NET.
* **Types**: Supports `INT`, `BIGINT`, `DECIMAL`, `VARCHAR`, `TEXT`, `ENUM`, `SET`, `BIT`, `TINYINT(1)` for boolean, `DATETIME`, `JSON`, `BLOB` and spatial types.
* **Schema Tools**: Full support for `db:push`, `db:pull`, `db:migrate:*`, and `db:cleanup` across tables, columns (`MODIFY COLUMN`), named unique constraints and indexes (`map:`), defaults, and views. `db:pull` reads `information_schema`, maps `tinyint(1)` to `BOOLEAN`, keeps `ENUM`/`SET`/`BIT(n)` and precision (`DECIMAL(p,s)`, `DATETIME(n)`), and preserves `AUTO_INCREMENT`, `uuid()`/`CURRENT_TIMESTAMP` defaults and `b'1'`/`b'0'` bit literals.

---

## 4. SQLite

### Connection String
```ini
DATABASE_URL=sqlite://./dev.db
# or file URI
DATABASE_URL=file:./dev.db?mode=rwc
# or ADO keyword form
DATABASE_URL=Data Source=./dev.db;Mode=ReadWrite
# or relative file path
DATABASE_URL=./dev.db
```

### Features & Capabilities
* **Dialect**: SQLite3 embedded engine.
* **Connection formats**: Accepts `sqlite://`/`sqlite:` and `file:` URIs, `:memory:`, bare file paths ending in `.db`/`.sqlite`/`.sqlite3`, and ADO `Data Source=...` strings. Both the TypeScript adapter and `@an5/orm`'s SQLite snapshot tools strip `file:`/`sqlite:` prefixes (including `//localhost/`), query/fragment parameters, and extract `Data Source=...` when resolving the database path. SQL Server `Data Source=<host>,<port>;Initial Catalog=...` stays SQL Server; only `Data Source=:memory:` or a database-file suffix resolves to SQLite.
* **Zero Configuration**: No standalone database server required; operates directly on local disk or `:memory:`.
* **Pagination**: Uses `LIMIT {take} OFFSET {skip}`.
* **Parameters**: Positional `?` placeholders.
* **Schema Tools**: `db:push`, `db:pull`, `db:migrate:*`, `db:cleanup`, and `db:snapshot`/`db:restore` read and write SQLite tables, indexes, defaults, and views, generating automatic table-rebuild DDL (with index/constraint preservation and reversible rollback SQL) for `ALTER COLUMN` changes, saving pre-mutation `.an5/snapshots/*.bak` backups before `db:push`, `db:migrate:apply`, `db:migrate:rollback`, and `db:cleanup` (unless `--preview`/`--dry-run` or `--no-snapshot` is passed), and safely restoring snapshots with stale WAL/SHM/journal sidecar cleanup; `db:pull` keeps declared column types and falls back to SQLite's type affinity for untyped view expressions.
* **Vector Search**: A `VECTOR(n)` column stores a BLOB of little-endian float32, and the search is ranked inside the database — by [sqlite-vec](https://github.com/asg017/sqlite-vec) when it loads, otherwise by the runtime's own `an5_vec_*` functions or `json_each`. No extension is required. See [Vector Search]({{ '/' | append: code | append: '/' | append: provider | append: '/guides/vector-search/' | relative_url }}#sqlite) for which strategy each runtime reaches.
* **Ideal for**: Rapid local development, integration tests, and edge/desktop applications.

---

## 5. Google Sheets

### Connection String
```ini
DATABASE_URL=googlesheets://spreadsheet_id?credentials=./service-account.json
```

### Features & Capabilities
* **Serverless Storage**: Uses Google Spreadsheet tabs as structured database tables.
* **Query Execution**: Evaluates structured queries, filters, projections, `distinct`, `omit` (mutually exclusive with `select`), `cursor` pagination (including backward negative `take`), and returning writes in memory over sheet rows; `findFirstOrThrow`/`findUniqueOrThrow` raise `An5NotFoundError` (`code: 'P2025'`).
* **Primary keys and writes**: String/UUID primary keys (including parameterized or nullable SQL types) receive a UUID when omitted, omitted integer `@id` columns receive sequential numeric ids based on the existing maximum, and new sheet headers include generated ids plus all schema columns. `select`/`omit` projection applies consistently to reads, `createManyAndReturn`/`updateManyAndReturn`, and nested includes. Bidirectional nested writes (`create`, `connect`, `connectOrCreate`, `set`, `update`/`updateMany`, `upsert`, `disconnect`, `delete`/`deleteMany`) resolve FK-holding to-one targets before writing and reject nested relation writes in `updateManyAndReturn`. `aggregate()` accepts string, array, or boolean-map field selectors and returns flattened `_sum_field`/`_avg_field`/`_min_field`/`_max_field` keys while `groupBy()` returns nested buckets.
* **Vector search**: TypeScript `SheetsTableClient.vectorSearch({ vector, where?, take?, vectorField?, distanceMetric?, maxDistance? })` ranks rows in memory over `findMany({ where })` using cosine (default), euclidean, or dot distance. It defaults to `vectorField: 'embedding'` and `take: 10`, rejects non-finite vector elements, validates `maxDistance` as a finite number and excludes rows over it, parses stringified JSON embeddings, skips missing or dimension-mismatched embeddings, and returns matched rows with a `distance`.
* **Use Cases**: Lightweight CMS, rapid prototyping, admin data entry without running database servers.

---

## 6. Dedicated Vector Databases (NBase, Qdrant, Chroma, Pinecone, Weaviate, Milvus)

AN5 ORM supports 6 specialized vector database engines through a unified abstraction, usable either as a primary vector database or as a sidecar vector store paired with a SQL database.

### Connection Strings

```ini
# NBase
DATABASE_URL=nbase://localhost:1307?token=secret&method=hnsw

# Qdrant
DATABASE_URL=qdrant://localhost:6333?collection=articles&apiKey=secret

# Chroma / ChromaDB
DATABASE_URL=chroma://localhost:8000?collection=articles&tenant=default_tenant&database=default_database

# Pinecone
DATABASE_URL=pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret&namespace=articles

# Weaviate
DATABASE_URL=weaviate://localhost:8080?className=Article&apiKey=secret

# Milvus / Zilliz Cloud
DATABASE_URL=milvus://localhost:19530?collection=articles&token=root:Milvus&dbName=default
```

### Provider Defaults

Each engine speaks its own REST dialect behind the same client. What differs
between them is the auth header, where health is probed, and the path that runs
a search:

| Provider | Auth header | Health probe | Search call |
|---|---|---|---|
| **NBase** | `Authorization: Bearer <token>` | `GET /health` | `POST /api/search` |
| **Qdrant** | `api-key: <apiKey>` | `GET /healthz` | `POST /collections/{collection}/points/search` |
| **Chroma** | `Authorization: Bearer <token>` | `GET /api/v2/heartbeat` | `POST /api/v2/tenants/{tenant}/databases/{database}/collections/{id}/query` |
| **Pinecone** | `api-key: <apiKey>` | `POST /describe_index_stats` | `POST /query` |
| **Weaviate** | `Authorization: Bearer <apiKey>` | `GET /v1/.well-known/ready` | `POST /v1/graphql` (`nearVector`) |
| **Milvus** | `Authorization: Bearer <token>` | `POST /v2/vectordb/collections/list` | `POST /v2/vectordb/entities/search` |

Details worth knowing before you pick one:

* **NBase** takes `token` for auth and `method` (`hnsw`, `lsh`, `knn`) to choose
  the index. Vector ids are `uint64`, so an5 maps `Model:id` onto the same
  63-bit FNV-1a hash in every runtime and keeps the original id in the vector
  metadata.
* **Qdrant** stores points in a `collection`; a missing collection is created on
  first write, and a point's `score` is returned as `distance`.
* **Chroma** addresses collections through `tenant` and `database`
  (`default_tenant` / `default_database` unless you pass your own) and resolves
  the collection's uuid once, then reuses it.
* **Pinecone** is reached over HTTPS at the index service host, so there is no
  `localhost` default; `namespace` scopes upserts and queries.
* **Weaviate** takes the collection as a GraphQL class name (`className`, or
  `collection`) and searches with `nearVector`.
* **Milvus** sends `token` as `username:password` (or an API key) and `dbName`
  selects a non-default database.

### Features & Capabilities
* **Unified REST Clients**: Zero third-party SDK dependencies across all runtimes (TypeScript, Python, .NET, Go, Rust, Java, Kotlin, Swift).
* **Unified `connectionString` Configuration**: Pass any vector database URI directly via `connectionString` (or `DATABASE_URL`).
* **Consistent Search API**: Query nearest neighbors directly via `vectorSearch()` with `cosine`, `euclidean`, or `dot` distance metrics.
