---
layout: page
title: Configuration
description: Configure an5 ORM for your environment, target languages, and database providers
---

# Configuration

an5 ORM uses configuration files, environment variables, and runtime adapters to tailor behavior to your architecture.

{% assign code = page.docs_code | default: 'typescript' %}
{% assign provider = page.docs_provider | default: 'sqlite' %}

<p class="guide-note">
  <strong>Active Context:</strong> Currently configuring for <strong>{{ code | capitalize }}</strong> with <strong>{{ provider | capitalize }}</strong>.
  The connection string and client runtime examples below are customized for your selection.
</p>

## an5Orm.config.js

Create `an5Orm.config.js` in your project root to configure code generation and schema options:

```javascript
module.exports = {
  // Database for db:push, db:pull, db:migrate:* and db:cleanup.
  // DATABASE_URL overrides this, so commit a development database here and
  // let CI set its own. Keep passwords in the environment.
  connectionString: {% case provider %}{% when 'postgresql' %}"postgres://user:password@localhost:5432/mydb"{% when 'mysql' %}"mysql://user:password@localhost:3306/mydb"{% when 'sqlite' %}"sqlite://./dev.db"{% when 'googlesheets' %}"googlesheets://spreadsheetId;clientEmail=sa@project.iam.gserviceaccount.com;privateKey=..."{% when 'nbase' %}"nbase://localhost:1307"{% when 'qdrant' %}"qdrant://localhost:6333?collection=documents"{% when 'chroma' %}"chroma://localhost:8000?collection=documents"{% when 'pinecone' %}"pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret"{% when 'weaviate' %}"weaviate://localhost:8080?className=Document"{% when 'milvus' %}"milvus://localhost:19530?collection=documents"{% else %}"sqlserver://localhost:1433;database=mydb;user=sa;password=..."{% endcase %},

  // Schema directory (default: 'an5Schema')
  schemaDir: "an5Schema",

  // Output configuration
  outputs: {
    typescript: {
      outputDir: "an5Client/typescript",
      metadataFile: "an5Client/typescript/an5Metadata.ts",
    },
    python: {
      metadataFile: "an5Client/python/an5_metadata.py",
    },
    dotnet: {
      outputDir: "an5Client/dotnet",
    },
    golang: {
      outputDir: "an5Client/golang",
    },
    rust: {
      outputDir: "an5Client/rust",
    },
  },

  // Database pull options
  pull: {
    exclude: ["^__", "^sys\\."], // Exclude system tables
    preserveRelations: true,
  },

  // Code generation options
  generation: {
    generateMetadata: true, // Write the generated metadata module
  },
};
```

`outputs` also defines the generation scope: when it lists targets, `generate` writes only those targets; omit it (or run without a config file) to generate all eight languages. The CLI and generator load `.env` through `dotenv`, so `DATABASE_URL` can live there instead of in the config.

### Validation

The file is checked before anything uses it, so a mistyped key or a wrong type
stops generation instead of quietly changing where the output goes:

```text
❌ Invalid an5Orm.config.js:
  outputs.typescript.outputDirs  unknown option; did you mean "outputDir"?
  pull.exclude                   expected an array of strings, received string
  generation.generateComments    unknown option; expected one of "generateMetadata"
```

Every problem is reported at once. Each key is known, each value has an expected
type, and a key that is close to a real one gets a suggestion. The four CLI
commands and the generator all read the file through this loader.

### Provider Detection

The connection string selects the database provider and determines allowed schema field types:

- `sqlserver://`, `mssql://` &rarr; SQL Server
- `postgres://` or `postgresql://` &rarr; PostgreSQL
- `mysql://`, `mysql2://`, or `mariadb://` &rarr; MySQL
- `sqlite://`, `sqlite:`, `file:`, `:memory:`, or a `.sqlite`/`.sqlite3`/`.db` path &rarr; SQLite
- `googlesheets://` &rarr; Google Sheets
- `nbase://` &rarr; NBase vector database
- `qdrant://` &rarr; Qdrant vector database
- `chroma://` &rarr; Chroma vector database
- `pinecone://` &rarr; Pinecone vector database
- `weaviate://` &rarr; Weaviate vector database
- `milvus://` &rarr; Milvus vector database

The generator's `detectProvider()` and the adapter runtimes also accept scheme-less
ADO/ODBC keyword strings: PostgreSQL (`Host=...;Port=5432;...`, or `Host=...` with
`Database`/`DBName`/`SSL Mode`/`Username`), MySQL (`Server=...;Port=3306;...`, or
`AllowPublicKeyRetrieval=`/`AllowUserVariables=`), and SQLite
(`Data Source=:memory:` or a `.sqlite`/`.sqlite3`/`.db` path). SQL Server
`Data Source=<host>` strings stay SQL Server; only `Data Source=:memory:` or a
database-file suffix resolves to SQLite. `file:` URIs ignore query parameters when
resolving the SQLite path. Generated `.NET`, Go, and Rust clients apply the same
connection detection and SQLite DSN rules: `IsSqliteDataSource` in `An5Provider.Detect()`,
`detectDialect()`/`NormalizeSqliteDsn()` in Go, and `Dialect::detect()` in Rust. The generated
Swift client resolves SQLite paths through `An5Db.path()`, which extracts ADO `Data Source=...`,
strips `sqlite://`/`sqlite:` prefixes and query parameters, and preserves POSIX triple-slash
absolute paths.

```ini
# Selected provider connection string
DATABASE_URL={% case provider %}{% when 'postgresql' %}postgres://user:password@localhost:5432/mydb{% when 'mysql' %}mysql://user:password@localhost:3306/mydb{% when 'sqlite' %}sqlite:///path/to/database.db{% when 'googlesheets' %}googlesheets://spreadsheetId;clientEmail=sa@project.iam.gserviceaccount.com;privateKey=your-key{% when 'nbase' %}nbase://localhost:1307{% when 'qdrant' %}qdrant://localhost:6333?collection=documents{% when 'chroma' %}chroma://localhost:8000?collection=documents{% when 'pinecone' %}pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret{% when 'weaviate' %}weaviate://localhost:8080?className=Document{% when 'milvus' %}milvus://localhost:19530?collection=documents{% else %}sqlserver://localhost:1433;database=mydb;user=sa;password=yourpassword{% endcase %}
```

## Runtime Adapter Setup

{% case code %}
{% when 'typescript' %}
In TypeScript / Node.js or browser environments:

```typescript
import { createAn5Adapter } from "@an5/adapters";

const db = createAn5Adapter({
  connectionString: process.env.DATABASE_URL!,
});

await db.$connect();
```

{% when 'python' %}
In Python applications:

```python
import os
from an5_adapter import create_an5_adapter

conn_str = os.getenv("DATABASE_URL", "{% case provider %}{% when 'postgresql' %}postgres://user:pass@localhost:5432/db{% when 'sqlite' %}sqlite:///dev.db{% when 'nbase' %}nbase://localhost:1307{% when 'qdrant' %}qdrant://localhost:6333?collection=documents{% when 'chroma' %}chroma://localhost:8000?collection=documents{% when 'pinecone' %}pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret{% when 'weaviate' %}weaviate://localhost:8080?className=Document{% when 'milvus' %}milvus://localhost:19530?collection=documents{% else %}sqlserver://localhost:1433;database=db{% endcase %}")
db = create_an5_adapter(conn_str)
```

{% when 'dotnet' %}
In .NET (C#) applications:

```csharp
using an5Adapters.Dotnet;

var connStr = Environment.GetEnvironmentVariable("DATABASE_URL")
    ?? "{% case provider %}{% when 'postgresql' %}Host=localhost;Database=db{% when 'sqlite' %}Data Source=dev.db{% when 'nbase' %}nbase://localhost:1307{% when 'qdrant' %}qdrant://localhost:6333?collection=documents{% when 'chroma' %}chroma://localhost:8000?collection=documents{% when 'pinecone' %}pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret{% when 'weaviate' %}weaviate://localhost:8080?className=Document{% when 'milvus' %}milvus://localhost:19530?collection=documents{% else %}Server=localhost;Database=db{% endcase %}";
var adapter = new An5Adapter(connStr);
```

{% when 'golang' %}
In Go services:

```go
package main

import (
    "os"
    "github.com/an5ORM/an5Adapters/golang"
)

func main() {
    connStr := os.Getenv("DATABASE_URL")
    adapter, err := an5adapters.NewAn5Adapter(connStr)
    if err != nil {
        panic(err)
    }
    defer adapter.Close()
}
```

{% when 'rust' %}
In Rust crates:

```rust
use an5_adapters::An5Adapter;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let conn_str = std::env::var("DATABASE_URL")
        .unwrap_or_else(|_| "{% case provider %}{% when 'postgresql' %}postgres://localhost/db{% when 'sqlite' %}sqlite://dev.db{% when 'nbase' %}nbase://localhost:1307{% when 'qdrant' %}qdrant://localhost:6333?collection=documents{% when 'chroma' %}chroma://localhost:8000?collection=documents{% when 'pinecone' %}pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret{% when 'weaviate' %}weaviate://localhost:8080?className=Document{% when 'milvus' %}milvus://localhost:19530?collection=documents{% else %}sqlserver://localhost/db{% endcase %}".into());
    let adapter = An5Adapter::connect(&conn_str).await?;
    Ok(())
}
```

{% when 'java' %}
In Java applications:

```java
import an5.adapters.An5Adapter;
import an5.client.An5Config;

try (An5Adapter adapter = new An5Adapter(An5Config.connectionString())) {
  adapter.queryRaw("SELECT 1");
}
```

`An5Adapter` is `AutoCloseable`. The generated `An5DbContext` builds one for you —
`new An5DbContext(connStr)` — and hands it back through `db.adapter()` when you need
raw SQL or a table outside the schema.

{% when 'kotlin' %}
In Kotlin applications:

```kotlin
import an5.adapters.An5
import an5.client.An5Config

An5(An5Config.connectionString()).use { adapter ->
    adapter.queryRaw("SELECT 1")
}
```

`An5` is `AutoCloseable` and exposes `table(model)` for row-level access. The generated
`An5Db(connStr)` wraps the same runtime and adds the typed handles (`db.user`,
`db.order`).

{% when 'swift' %}
In Swift applications:

```swift
import An5Adapters

let adapter = try An5Adapter(path: "dev.db")  // file-backed SQLite
let rows = try adapter.query("SELECT 1")
```

The Swift runtime drives the system SQLite library, so the connection string is turned
into a file path: `try An5Db(connectionString:)` is the generated client over the same
adapter, and `db.an5` is that adapter itself. Its path resolution accepts ADO
`Data Source=...` strings, strips `sqlite://`/`sqlite:` prefixes and query parameters,
and preserves `sqlite:///absolute/path` as an absolute path.
{% endcase %}

## SQLite Vector Search

SQLite ranks a `VECTOR(n)` column inside the database. Two adapter options control
it, and the TypeScript adapter takes both at construction:

{% if code == "typescript" %}
```typescript
const db = createAn5Adapter({
  connectionString: 'sqlite:///app.db',
  // Load the sqlite-vec extension. Optional: without it the adapters rank with
  // their own distance functions or `json_each`.
  sqliteVec: require('sqlite-vec').getLoadablePath(),
  // Pin one strategy instead of probing: 'sqlite-vec' | 'udf' | 'sql' | 'memory'.
  vectorStrategy: 'auto',
});
```
{% endif %}

| Option | Type | Default | Applies to |
|--------|------|---------|------------|
| `sqliteVec` | `string` | unset | SQLite only |
| `vectorStrategy` | `'auto' \| 'sqlite-vec' \| 'udf' \| 'sql' \| 'memory'` | `'auto'` | SQLite only |

Other runtimes spell the same option `sqlite_vec` / `vector_strategy` (Python),
`SqliteVec` / `VectorStrategy` (.NET), `VectorSupport` (Go), `vector_strategy`
(Rust), `sqliteVecPath` / `vectorStrategy` (Swift), `An5.vectorStrategy(…)`
(Kotlin) and `setVectorStrategy(…)` (Java). See [Vector Search]({{ '/' | append: code | append: '/' | append: provider | append: '/guides/vector-search/' | relative_url }}#sqlite).

## LLM & Embedding Runtime Config

This API belongs to the TypeScript runtime: `getLlmConfig`, `setLlmConfig`,
`getEmbeddingConfig`, `setEmbeddingConfig` and `resetAdapter` are exported from
`@an5/adapters`, and no other runtime exposes them.

{% if code == "typescript" %}
```typescript
import {
  getLlmConfig,
  setLlmConfig,
  getEmbeddingConfig,
  setEmbeddingConfig,
  resetAdapter,
} from "@an5/adapters";

const current = getLlmConfig();
setLlmConfig({ provider: "openai", model: "gpt-4o-mini", apiKey: "..." });
setEmbeddingConfig({
  provider: "openai",
  model: "text-embedding-3-small",
  apiKey: "...",
});
resetAdapter();
```
{% endif %}

## Next Steps

- [Database Providers]({{ '/' | append: code | append: '/' | append: provider | append: '/guides/providers/' | relative_url }}) - Comprehensive database provider guide
- [Client Languages]({{ '/' | append: code | append: '/' | append: provider | append: '/guides/client-languages/' | relative_url }}) - Multi-language runtime reference
