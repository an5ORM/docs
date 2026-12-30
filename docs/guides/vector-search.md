---
layout: page
title: Vector Search
description: AI-powered semantic search with dedicated vector databases (NBase, Qdrant, Chroma, Pinecone, Weaviate, Milvus), SQL Server, PostgreSQL, SQLite, or in-memory
---

# Vector Search

an5 ORM includes built-in vector search capabilities for AI and machine learning applications.

## Overview

Vector search allows you to find similar items based on semantic meaning rather than exact matches. This is useful for:

- Semantic search in documentation
- Recommendation systems
- Image similarity search
- Natural language queries

## Choosing a backend

The TypeScript runtime tries the backends in this order and uses the first one that works. Other runtimes have their own provider support, so switch the language and provider in the header toolbar above to see what yours reaches.

SQLite is the exception: [every runtime stores and ranks a `VECTOR(n)` column the same way](#sqlite), so that section applies whatever language you picked.

| Order | Backend | Needs |
|-------|---------|-------|
| 1 | Dedicated Vector Databases ([NBase](https://github.com/N2FlowJS/nbase), Qdrant, Chroma, Pinecone, Weaviate, Milvus) | Vector store endpoint configured via `connectionString` |
| 2 | PostgreSQL | `pgvector` extension |
| 3 | SQL Server 2025 | `VECTOR_DISTANCE` |
| 4 | SQLite | [sqlite-vec](https://github.com/asg017/sqlite-vec), built-in distance functions, or `json_each` |
| 5 | In-memory | Nothing, but candidate rows are scored in memory |

Use a dedicated vector database when the embedding table is too large to scan: the vectors live in the
vector database and the rows stay in your relational table, so a search never loads the
table into memory.

TypeScript table clients (including Google Sheets) and Python table clients accept an optional finite distance threshold — `maxDistance` in TypeScript and `max_distance` in Python — that drops rows whose distance exceeds the threshold before the final `take`. Booleans, empty strings, `NaN`, and infinite values are rejected. Hydrated vector results decode `VECTOR(n)`/`JSONB` columns back into arrays/objects.

{% include vector-context.html %}

{% assign selected_code = page.docs_code | default: "typescript" %}
{% if selected_code == "typescript" %}

## TypeScript reference across backends

The following sections cover all TypeScript backends, including all six dedicated vector databases (NBase, Qdrant, Chroma, Pinecone, Weaviate, Milvus). Use the selected-provider example above as your starting point.

## Setup

### 1. Enable Vector Search

For the in-database backends, native support requires **SQL Server 2025** for
`VECTOR_DISTANCE`, the `pgvector` extension on PostgreSQL, or the `sqlite-vec`
extension on SQLite. On earlier instances the ORM automatically falls back to
an in-memory cosine-distance search.

SQLite needs no extension at all: the adapters register their own
`an5_vec_cosine` / `an5_vec_l2` / `an5_vec_ip` functions where the driver allows
it, and rank the column with `json_each` where it does not. See
[SQLite](#sqlite) below.

### 2. Create Vector Fields

Declare the column as `VECTOR(n)` and the runtime stores what the provider
needs: the native `VECTOR` type on SQL Server and PostgreSQL, a BLOB of float32
on SQLite. SQLite has no vector type, so the schema's declaration only names the
column — what ends up in it is the runtime's choice.

SQL Server is worth spelling out, because its `VECTOR` type only arrived in
2025. A 2022 instance rejects `VECTOR(3)` outright, so on one you declare the
column as JSON text instead:

```sql
-- SQL Server 2022 and earlier. Still ranked natively on 2025, because the
-- adapters cast the column before measuring it:
--   VECTOR_DISTANCE('cosine', CAST(col AS VECTOR(n, float32)), ...)
CREATE TABLE documents (id NVARCHAR(100) PRIMARY KEY, embedding NVARCHAR(MAX) NULL);
```

On a 2025 instance both spellings return the same distances, so a column created
before the upgrade keeps working. Only 2022 lacks the distance functions at all,
and there the search falls back to scoring rows in memory.

A vector is written and read as `float[]`, and the client converts it in both
directions: to the JSON array SQL Server expects over TDS, and back out of it.

```an5
model Document {
  id        NVARCHAR(1000)  @id @default(uuid())
  title     NVARCHAR(255)
  content   TEXT
  embedding VECTOR(1536)    @description("Vector embedding for semantic search")

  @@map("documents")
}
```

### 3. Generate Embeddings

Embeddings are generated with your own embedding provider (e.g. OpenAI), typically
configured through the `EmbeddingConfig` model:

```typescript
// Generate embedding with your provider, e.g. OpenAI text-embedding-3-small
const embedding: number[] = await myEmbeddingProvider.embed(document.content);

// Store with the document. The runtime encodes a number[] into the column's
// storage form, so pass the array rather than formatting it yourself.
await db.document.create({
  data: {
    title: document.title,
    content: document.content,
    embedding
  }
});
```

A vector that arrives as a string is taken as already stored, which is what keeps
a column written before the runtime encoded one readable. So an older snippet
that passes `JSON.stringify(embedding)` still works; it just stores JSON text
where the array would store compact bytes.

## Basic Vector Search

```typescript
// Search for similar documents
const results = await db.document.vectorSearch({
  vector: queryEmbedding,
  vectorField: 'embedding',
  take: 10,
  distanceMetric: 'cosine'
});

console.log(results);
// [{ id: "...", title: "...", content: "...", distance: 0.85 }, ...]
```

## Advanced Vector Search

### With Filters

```typescript
const results = await db.document.vectorSearch({
  vector: queryEmbedding,
  vectorField: 'embedding',
  where: {
    category: 'technical',
    published: true
  },
  take: 5,
  distanceMetric: 'cosine'
});
```

### Limiting Distance

```typescript
const results = await db.document.vectorSearch({
  vector: queryEmbedding,
  vectorField: 'embedding',
  maxDistance: 0.25,
  take: 10
});
```

### Returned Rows

`vectorSearch` does not apply `include`, `select`, or `omit` projections: every hit is the full hydrated row with a `distance` field. If you need relations, load them in a follow-up query using the returned row ids:

```typescript
const docs = await db.document.vectorSearch({ vector: queryEmbedding, take: 10 });
const ids = docs.map(doc => doc.id);
const hydrated = await db.document.findMany({
  where: { id: { in: ids } },
  include: { author: { select: { name: true } }, tags: true },
});
```

## Dedicated Vector Databases

AN5 ORM includes unified, zero-dependency REST integration for six specialized vector databases:
**NBase**, **Qdrant**, **Chroma**, **Pinecone**, **Weaviate**, and **Milvus / Zilliz Cloud**.

All vector database providers share the common `VectorStoreProvider` contract and are configured directly via `connectionString` (e.g. `createAn5Adapter({ connectionString: 'qdrant://localhost:6333?collection=articles' })`).

### Supported Providers & Connection Schemes

| Provider | Scheme | Default Port | Key Query Options |
|---|---|---|---|
| **[NBase](https://github.com/N2FlowJS/nbase)** | `nbase://` | `1307` | `token`, `method` (hnsw, lsh, knn), `timeoutMs` |
| **[Qdrant](https://qdrant.tech/)** | `qdrant://` | `6333` | `collection`, `apiKey`, `timeoutMs` |
| **[Chroma / ChromaDB](https://www.trychroma.com/)** | `chroma://` | `8000` | `collection`, `tenant`, `database`, `token`, `timeoutMs` |
| **[Pinecone](https://www.pinecone.io/)** | `pinecone://` | `443` (HTTPS) | `apiKey`, `namespace`, `timeoutMs` |
| **[Weaviate](https://weaviate.io/)** | `weaviate://` | `8080` / `443` | `className` (or `collection`), `apiKey`, `tenant`, `timeoutMs` |
| **[Milvus / Zilliz Cloud](https://milvus.io/)** | `milvus://` | `19530` / `443` | `collection`, `token` (username:password or API key), `dbName`, `timeoutMs` |

### Provider Configuration Examples

#### 1. NBase (`nbase://`)
```typescript
const db = createAn5Adapter({
  connectionString: 'nbase://localhost:1307?token=secret&method=hnsw',
});
```

#### 2. Qdrant (`qdrant://`)
```typescript
const db = createAn5Adapter({
  connectionString: 'qdrant://localhost:6333?collection=documents&apiKey=qdrant-key',
});
```

#### 3. Chroma (`chroma://`)
```typescript
const db = createAn5Adapter({
  connectionString: 'chroma://localhost:8000?collection=documents&tenant=default_tenant&database=default_database',
});
```

#### 4. Pinecone (`pinecone://`)
```typescript
const db = createAn5Adapter({
  connectionString: 'pinecone://my-index-svc.region.pinecone.io?apiKey=pcsk_secret&namespace=documents',
});
```

#### 5. Weaviate (`weaviate://`)
```typescript
const db = createAn5Adapter({
  connectionString: 'weaviate://localhost:8080?className=Document&apiKey=weaviate-key',
});
```

#### 6. Milvus / Zilliz Cloud (`milvus://`)
```typescript
const db = createAn5Adapter({
  connectionString: 'milvus://localhost:19530?collection=documents&token=root:Milvus&dbName=default',
});
```

### Querying with `createAn5Adapter`

```typescript
await db.$connect();

// Perform ANN vector similarity search
const results = await db.table('Document').vectorSearch({
  vector: queryEmbedding,
  take: 10,
  distanceMetric: 'cosine', // 'cosine' | 'euclidean' | 'dot'
});
// [{ id: "Document:42", an5Id: "42", an5Model: "Document", distance: 0.12 }, ...]
```

### Standalone Clients & Dynamic Factory

Each vector engine can also be used standalone without a relational adapter:

```typescript
import {
  createVectorStore,
  createQdrantClient,
  createChromaClient,
  createPineconeClient,
  createWeaviateClient,
  createMilvusClient,
  createNBaseVectorClient
} from '@an5/adapters/vector';

// Auto-detect provider from URL:
const store = createVectorStore(process.env.VECTOR_URL!);
await store.health();

// Direct upsert and query:
await store.upsert([
  { id: 'doc-1', vector: [0.1, 0.2, 0.3], metadata: { title: 'Intro' } }
]);
const searchHits = await store.search([0.1, 0.2, 0.3], { k: 5, distanceMetric: 'cosine' });
```

### Multi-Language Runtimes

The vector database provider suite is natively supported across all AN5 language runtimes without requiring external heavy SDK dependencies:

- **Python**:
  ```python
  from an5_adapter import create_an5_adapter

  db = create_an5_adapter("qdrant://localhost:6333?collection=documents")
  hits = db.table("Document").vector_search(vector=query_embedding, take=5)
  ```
- **Go**:
  ```go
  import "an5adapters/vector"

  store, err := vector.CreateVectorStore("pinecone://index.region.pinecone.io?apiKey=...")
  if err != nil {
      return err
  }
  hits, err := store.Search(ctx, queryEmbedding, &vector.SearchOptions{
      K:              5,
      DistanceMetric: "cosine",
  })
  ```
- **Rust**:
  ```rust
  use an5_adapters::{HttpVectorClient, VectorSearchOptions, VectorStoreProvider};

  let store = HttpVectorClient::from_connection_string("chroma://localhost:8000?collection=docs")?;
  let hits = store.search(&query_embedding, &VectorSearchOptions {
      k: Some(5),
      ..Default::default()
  })?;
  ```
- **Java**:
  ```java
  import an5.adapters.vector.VectorStoreProvider;

  VectorStoreProvider store = VectorStoreProvider.fromConnectionString("milvus://localhost:19530?collection=docs");
  boolean healthy = store.health();
  String hits = store.searchRaw(queryEmbedding, 5, "cosine");
  ```
- **Kotlin**:
  ```kotlin
  import an5.adapters.VectorProviders

  val store = VectorProviders.connect("milvus://localhost:19530?collection=docs")
  val healthy = store.health()
  val hits = store.searchRaw(queryEmbedding, 5, "cosine")
  ```
- **.NET (C#)**:
  ```csharp
  var store = An5Adapters.Vector.HttpVectorStoreClient.FromConnectionString("weaviate://localhost:8080?className=Doc");
  var healthy = await store.HealthAsync();
  var hits = await store.SearchAsync(queryEmbedding, k: 5);
  ```
- **Swift**:
  ```swift
  import An5Adapters

  // Swift parses the connection string and routes search/indexing via HttpVectorStoreClient
  let store = try HttpVectorStoreClient.fromConnectionString("qdrant://localhost:6333?collection=docs")
  store.provider // .qdrant
  store.endpoint // "http://localhost:6333"
  ```

Generated typed ORM clients (`An5Client`, `An5DbContext`, `An5Db`) in all eight languages — TypeScript, Python, .NET (`An5DbContext`), Go (`An5DbContext`), Rust, Java, Kotlin, and Swift (`An5Db`) — also expose `indexVectors`/`index_vectors`/`IndexVectors`/`IndexVectorsAsync`, `collection`/`namespace`-scoped `vectorSearch`/`vector_search`/`VectorSearch`, and external store attachment plus `vectorHealth()`/`$vectorHealth()`/`vector_health()` and `listVectorCollections()`/`$listVectorCollections()`/`list_vector_collections()`/`ListVectorCollections()`/`ListVectorCollectionsAsync()` helpers matching these underlying adapter runtimes across all six external vector databases (`NBase`, `Qdrant`, `Chroma`, `Pinecone`, `Weaviate`, and `Milvus`). The generated .NET and Go clients additionally include standalone `IVectorStoreProvider`/`IVectorCollectionLister` (.NET) and `VectorStoreProvider`/`VectorCollectionLister` (Go) interfaces alongside `NBaseVectorClient` (with NBase `SearchText`/`SearchTextAsync`, `SearchHybrid`/`SearchHybridAsync`) and `HttpVectorStoreClient` (`An5Provider.CreateVectorStore` in .NET; `CreateVectorStore`/`NewHttpVectorStore` in Go, supporting `qdrant://`, `chroma://`, `pinecone://`, `weaviate://`, and `milvus://`), exposing `ListVectorCollections`/`ListVectorCollectionsAsync` and `IndexVectors`/`IndexVectorsAsync` (`NewAn5DbContextVector`/`NewAn5DbContextWithVector` plus `SetVectorStore`/`WithVectorStore` in Go; `An5DbContext(connectionString)`/`An5DbContext(connectionString, httpClient)`/`An5DbContext(vectorStore)` plus `SetVectorStore`/`WithVectorStore` in .NET). Across all eight adapter runtimes (`TypeScript` `$listVectorCollections()`, `Python`/`Rust` `list_vector_collections()`, `Go` `An5Adapter.ListVectorCollections(ctx)`, `.NET` `ListVectorCollectionsAsync()`/`ListVectorCollections()`, and `Java`/`Kotlin`/`Swift` `listVectorCollections()`), adapters discover live remote collections or namespaces on NBase, Qdrant, Chroma, Pinecone, Weaviate, and Milvus and, when discovery returns empty, fall back to the configured collection, class name, or Pinecone namespace; vector-only adapters with no configured fallback return an empty list. NBase collection lifecycle and BM25/hybrid search methods are available across the same runtimes with runtime-specific names: `listCollections`/`getCollection`/`createCollection`/`deleteCollection`/`collectionExists`/`ensureCollection` and `searchText`/`searchHybrid` in TypeScript, Java, Kotlin, and Swift; `list_collections`/`get_collection`/`create_collection`/`delete_collection`/`collection_exists`/`ensure_collection` and `search_text`/`search_hybrid` in Python and Rust; `ListCollections`/`GetCollection`/`CreateCollection`/`DeleteCollection`/`CollectionExists`/`EnsureCollection` with `SearchText`/`SearchHybrid` in Go; and `ListNBaseCollectionsAsync`/`GetNBaseCollectionAsync`/`CreateNBaseCollectionAsync`/`DeleteNBaseCollectionAsync`/`NBaseCollectionExistsAsync`/`EnsureNBaseCollectionAsync` with `SearchNBaseTextAsync`/`SearchNBaseHybridAsync` in .NET. Adapter table clients route `text`/`textField` (or camelCase/snake_case equivalents) through NBase BM25/hybrid ranking when indexing and searching.


## Distance Metrics

| Metric | Description | Use Case |
|--------|-------------|----------|
| `cosine` | Cosine distance | General purpose, recommended |
| `euclidean` | Euclidean distance | When magnitude matters |
| `dot` | Dot product | When vectors are normalized. NBase only implements cosine and euclidean, so a `dot` request searches with cosine |

The Java `An5TableClient.vectorSearch` accepts the metric as a string. It
trims and lowercases the value, maps `euclidean` and `dot` through, and falls
back to `cosine` for anything else — so a blank or unsupported metric (or
injected SQL text) is never placed into the query verbatim.

## Hybrid Search

Combine vector search with traditional filters:

```typescript
const results = await db.document.vectorSearch({
  vector: queryEmbedding,
  vectorField: 'embedding',
  where: {
    AND: [
      { category: { in: ['tech', 'science'] } },
      { createdAt: { gte: lastMonth } },
      { views: { gte: 100 } }
    ]
  },
  take: 20
});
```

Results are always returned ordered by `distance` ascending (closest first).

{% endif %}

## SQLite

SQLite has no vector type, so a `VECTOR(n)` column stores a **BLOB of
little-endian float32** — 4 bytes per dimension, about a third of the JSON text
it replaces. Write a plain array of numbers and the adapters encode it for you;
read it back and you get the same array, so nothing in your code deals with
bytes.

{% if selected_code == "typescript" %}
```typescript
await db.document.create({
  data: { title: 'RAG overview', content: '...', embedding: queryEmbedding }
});

const row = await db.document.findFirst({ where: { title: 'RAG overview' } });
row.embedding; // number[] — the float32 bytes were decoded
```
{% endif %}

{% if selected_code == "python" %}
```python
db.document.create(data={"title": "RAG overview", "content": "...", "embedding": query_embedding})

row = db.document.find_first(where={"title": "RAG overview"})
row["embedding"]  # [0.1, ...] — the float32 bytes were decoded
```
{% endif %}

A column that already holds JSON text (`'[0.1, 0.2]'`) keeps working: the
adapters read both, so a database written by an older version needs no
migration.

### How the search is ranked

Every runtime tries the same four strategies in order, and uses the first one
that runs:

| Order | Strategy | Needs | Reaches |
|-------|----------|-------|---------|
| 1 | `sqlite-vec` | The extension loaded | Scalar distance queries over ordinary tables |
| 2 | `udf` | A driver that can register a function | `BLOB` and legacy text columns |
| 3 | `sql` | JSON1 (built in since SQLite 3.38) | Legacy text columns |
| 4 | `memory` | Nothing | Any column, whole table loaded |

Strategies 1-3 rank inside the database and transfer only the rows that match,
which is the reason to prefer them over the in-memory path. A row whose stored
vector cannot be scored — no vector, another dimension — is left out rather than
reported with a null distance.

Which strategies a given runtime can reach:

| Runtime | `sqlite-vec` | `udf` | `sql` | `memory` |
|---------|--------------|-------|-------|----------|
| TypeScript (`better-sqlite3`) | yes | yes | yes | yes |
| TypeScript (browser `sql.js`) | only in a WASM build that can load one | with `registerFunction` | yes | yes |
| Python (`sqlite3`) | yes | yes | yes | yes |
| .NET (`Microsoft.Data.Sqlite`) | yes | yes | yes | yes |
| Go (`database/sql`) | if the driver loaded it | if the driver registered them | yes | yes |
| Rust (`sqlx`) | no | no | yes | yes |
| Java / Kotlin (JDBC) | if the driver loaded it | no | yes | yes |
| Swift (`CSQLite`) | yes | yes | yes | yes |

`sqlx` pools connections and JDBC has no API for either, which is why those two
reach the `sql` and `memory` strategies without driver-specific hooks. For JSON
text columns, SQL avoids transferring all candidate rows. Float32 BLOB columns
use the in-memory fallback when no vector functions are available.

### Loading sqlite-vec

For native support for all three metrics, including dot product, use the
[AN5 C extension](https://github.com/an5ORM/an5Adapters/tree/main/native/sqlite).
Run `npm run build:sqlite:native -w an5Adapters` from the workspace and pass
the printed library path as `sqliteVec`. The extension reads BLOBs directly,
uses SSE2 on x86-64 and caches the query vector per statement. It is discovered
under the existing `udf` strategy, but computes distances in C; adapters keep
the native functions instead of registering language callbacks over them.

[sqlite-vec](https://github.com/asg017/sqlite-vec) provides native vector distance
functions and exact nearest-neighbour search. The adapter uses scalar distance
functions over an ordinary table. Pass the extension binary when opening it:

{% if selected_code == "typescript" %}
```typescript
const db = createAn5Adapter({
  connectionString: 'sqlite:///app.db',
  sqliteVec: require('sqlite-vec').getLoadablePath(),
});
```
{% endif %}

{% if selected_code == "python" %}
```python
db = create_an5_adapter("sqlite:///app.db", sqlite_vec="vec0")
```
{% endif %}

{% if selected_code == "swift" %}
```swift
SQLiteDriver.sqliteVecPath = "path/to/vec0"
```
{% endif %}

Version 0.1.9 supplies cosine and Euclidean scalar distances, but no
inner-product scalar function. `dot` therefore uses a driver function or the
remaining fallback strategies. `vec0` table creation, synchronization and queries
are application-managed through raw SQL; no ANN index is created by the adapter.

### Pinning a strategy

Pinning skips the probing and uses one strategy, which is useful for pinning a
benchmark or for reproducing a query exactly. The four values are the same in
every runtime — `'sqlite-vec'`, `'udf'`, `'sql'`, `'memory'` — and only the
spelling of the option differs: `vectorStrategy` in TypeScript, `vector_strategy`
in Python and Rust, `VectorStrategy` in .NET, `VectorSupport` in Go,
`An5.vectorStrategy(...)` in Kotlin, `An5Adapter.vectorStrategy` in Swift, and
`setVectorStrategy(...)` in Java.

{% if selected_code == "typescript" %}
```typescript
const db = createAn5Adapter({
  connectionString: 'sqlite:///app.db',
  vectorStrategy: 'memory', // or 'sqlite-vec' | 'udf' | 'sql'
});

// Or override per query:
const rows = await db.document.vectorSearch({
  vector: queryEmbedding,
  take: 5,
  vectorStrategy: 'udf',
});
```
{% endif %}

{% if selected_code == "python" %}
```python
db = create_an5_adapter("sqlite:///app.db", vector_strategy="memory")
```
{% endif %}

## In-Memory Fallback

Last resort: for development, or when no vector backend is configured,
`vectorSearch` scans the table and compares vectors in memory. No separate store
class is needed — pass the same arguments and the ORM handles the fallback.

It is correct but does not scale: every call loads the matching rows, so reach
for NBase or a native engine once the table grows.

{% if selected_code == "typescript" %}
```typescript
const results = await db.document.vectorSearch({
  vector: queryEmbedding,
  take: 5
});
```
{% endif %}

{% if selected_code == "typescript" %}

## Use Case: RAG Pipeline

```typescript
// 1. Generate the query embedding with your own provider
const queryEmbedding = await myEmbeddingProvider.embed(question);

// 2. Retrieve relevant documents
const relevantDocs = await db.document.vectorSearch({
  vector: queryEmbedding,
  take: 5
});

// 3. Build context and answer with your LLM of choice
const context = relevantDocs
  .map(doc => `Title: ${doc.title}\nContent: ${doc.content}`)
  .join('\n\n');

const answer = await myLlmProvider.complete({
  prompt: `Based on the following context, answer the question: ${question}\n\nContext:\n${context}`
});

return {
  answer,
  sources: relevantDocs
};
```

## Performance Tips

1. **Index your vector columns** for faster similarity search
   - With dedicated vector stores (NBase, Qdrant, Chroma, Pinecone, Weaviate, Milvus): `indexVectors({ vectorField: 'embedding' })` once, then
     searches run in the vector database instead of scanning the table
2. **Limit results** with `take` to reduce computation
3. **Filter early** with `where` to narrow candidates
4. **Cache embeddings** to avoid regenerating them

{% endif %}

## Next Steps

- [AI Agent]({{ '/guides/agent-tools/' | relative_url }}) - Natural language database queries
- [Raw Queries]({{ '/guides/queries/' | relative_url }}) - Execute raw SQL
