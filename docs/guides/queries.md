---
layout: page
title: Advanced Queries
description: Complex query patterns with filtering, sorting, and aggregation in every client language
---

# Advanced Queries

`@an5/adapters` provides powerful query capabilities for complex data retrieval across SQL dialects (MSSQL, PostgreSQL, MySQL, SQLite) and Google Sheets.

{% include queries-context.html %}

{% if queries_available %}
{% if code == "typescript" %}

## Setup

```typescript
import { createAn5Adapter } from '@an5/adapters';

const db = createAn5Adapter({
  connectionString: process.env.DATABASE_URL!,
});
```

## Filtering

### Comparison Operators

```typescript
const users = await db.user.findMany({
  where: {
    // Equal
    status: 'active',
    
    // Not equal
    status: { not: 'banned' },
    
    // Comparison
    age: { gte: 18 },
    score: { gt: 100 },
    views: { lt: 1000 },
    orderCount: { lte: 10 }
  }
});
```

### String Operators

```typescript
const users = await db.user.findMany({
  where: {
    // Contains
    email: { contains: '@example.com' },
    
    // Starts with
    name: { startsWith: 'John' },
    
    // Ends with
    name: { endsWith: 'son' },
    
    // In list
    role: { in: ['admin', 'moderator'] },
    
    // Not in list
    role: { notIn: ['banned', 'suspended'] }
  }
});
```

`contains`, `startsWith`, and `endsWith` escape literal `%` and `_` wildcards across all eight adapter runtimes (TypeScript, Python, Go, Rust, .NET, Java, Kotlin, and Swift) with `ESCAPE '!'`, plus `[` on SQL Server and `\` detection on MySQL, so literal characters in user search strings match verbatim. With `mode: 'insensitive'`, all eight adapter runtimes emit native PostgreSQL `ILIKE` (with `ESCAPE '!'` when needed). Including `null`/`None` in `in` or `notIn` lists expands to SQL-safe `(... IN (...) OR col IS NULL)` and `(... NOT IN (...) AND col IS NOT NULL)` predicates across all eight adapter runtimes (verified by the shared 20-case `test/fixtures/query-semantics.json` contract).

### Logical Operators

```typescript
const users = await db.user.findMany({
  where: {
    OR: [
      { role: 'admin' },
      { role: 'moderator' }
    ],
    AND: [
      { isActive: true },
      { createdAt: { gte: lastMonth } }
    ],
    NOT: {
      status: 'banned'
    }
  }
});
```

## Sorting

```typescript
const users = await db.user.findMany({
  orderBy: [
    { role: 'asc' },
    { bio: { sort: 'desc', nulls: 'last' } },
    { createdAt: 'desc' }
  ]
});
```

All eight adapter runtimes accept `{ sort: 'asc' | 'desc', nulls?: 'first' | 'last' }` for nullable fields—via `An5.SortOrderInput` (TypeScript), `SortOrderInput` / `{"sort": "desc", "nulls": "last"}` (Python), `orderBy(column, direction, nulls)` on `An5Query`/`An5GroupBy` (Java), `orderBy(column, Sort.DESC, Nulls.LAST)` on `QueryBuilder`/`AggregateBuilder` (Kotlin), `orderBy(_:_:nulls:)` with `NullsOrder.first`/`.last` on `Query`/`Aggregate` (Swift), and map-form sort specs in Go, Rust, and .NET. PostgreSQL and SQLite emit native `NULLS FIRST` / `NULLS LAST`, MySQL and SQL Server use `CASE WHEN ... IS NULL` prefix ordering, and Google Sheets enforces the requested null position in memory across `findMany`, `cursor`, `include`, and `groupBy`.

## Distinct

Deduplicate results across one or more scalar fields after filtering and sorting (before pagination):

```typescript
const latestPerRole = await db.user.findMany({
  distinct: ['role'],
  orderBy: { createdAt: 'desc' },
  take: 10
});
```

`distinct` accepts a field name string or an array of scalar field names; entries are validated against the model, must be non-empty strings, and are deduplicated. SQL and Python adapters implement it with `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`, keep the first row per partition, and strip the internal row-number column; Google Sheets deduplicates in memory. `distinct` composes with `cursor` pagination and `findFirst`.

## Pagination

### Offset-based

```typescript
const users = await db.user.findMany({
  skip: 20,  // Skip first 20
  take: 10   // Take next 10
});
```

When `skip` is used, dialect-aware pagination is automatically generated (`LIMIT/OFFSET` for PostgreSQL/MySQL/SQLite, `OFFSET/FETCH` for MSSQL).

### Cursor-based

```typescript
const nextPage = await db.user.findMany({
  orderBy: { id: 'asc' },
  cursor: { id: lastSeenId },
  skip: 1,   // Skip the cursor record itself
  take: 10,  // Or pass a negative value (e.g. -10) to page backward while keeping orderBy order
});
```

`cursor` takes a non-empty filter object; `skip` must be a non-negative integer and `take` an integer (`take: 0` returns an empty list). A negative `take` pages backward while still returning results in `orderBy` order. When `orderBy` is omitted, cursor pagination defaults to ordering by the primary key (first field) ascending.

## Aggregations

### Basic Aggregations

```typescript
const stats = await db.order.aggregate({
  _count: true,
  _sum: { total: true },
  _avg: { total: true },
  _min: { total: true },
  _max: { total: true }
});

console.log({
  count: stats._count._all,
  total: stats._sum.total,
  average: stats._avg.total,
  min: stats._min.total,
  max: stats._max.total
});
```

### Field Selectors

Across TypeScript SQL, Google Sheets, and Python, `_sum`, `_avg`, `_min`, and `_max` accept a field name string, an array of field names, or a boolean field map:

```typescript
const stats = await db.order.aggregate({
  _count: ['id', 'userId'],
  _sum: ['total'],
  _avg: { total: true },
  _min: 'total',
  _max: 'total',
});
```

`_count: '_all'` (or `true`) counts all rows; field selectors add per-field counts under `_count` alongside `_all`. TypeScript SQL, Google Sheets, and Python all accept a single field-name string (non-`'_all'`), an array of field names, or a boolean map for `_count`, and generated TypeScript `AggregateArgs`/`GroupByArgs` types declare matching string, array, and boolean-map selector unions. TypeScript SQL and Python return nested buckets (`_count._all`, `_sum.total`, `_avg.total`, …) while Google Sheets `aggregate()` returns flattened `_sum_field`/`_avg_field`/`_min_field`/`_max_field` keys and `_count` as a number for `true`/`'_all'` (or an object `{ _all, field }` when count targets are given). `groupBy()` returns nested `_sum`/`_avg`/`_min`/`_max` buckets per group in all three; `_count` is scalar for `true`/`'_all'` and an object with `_all` plus per-field counts for field selectors.

### Group By

```typescript
const ordersByUser = await db.order.groupBy({
  by: ['status'],
  where: { total: { gte: 10 } },
  orderBy: [
    { _sum: { total: { sort: 'desc', nulls: 'last' } } },
    { status: 'asc' }
  ],
  skip: 0,
  take: 10,
  _count: true,
  _sum: { total: true }
});
```

`groupBy()` `orderBy` accepts grouped scalar fields as well as aggregate clauses (`_count` as a direction/object or `{ _all, <field> }`, plus `_sum`, `_avg`, `_min`, and `_max` maps, each supporting `SortOrderInput` `nulls: 'first' | 'last'`) across TypeScript SQL, Google Sheets, and Python.

## Nested Relation Pagination

Inside `include`, `skip` and `take` paginate the related rows **per parent row**:

```typescript
const users = await db.user.findMany({
  include: {
    posts: {
      orderBy: { createdAt: 'desc' },
      skip: 0,
      take: 5,    // first 5 posts for each user
    }
  }
});
```

## Select Specific Fields

```typescript
const users = await db.user.findMany({
  select: {
    id: true,
    email: true,
    name: true,
    _count: true,
  }
});
```

## Omit Sensitive Fields

Use `omit` to exclude sensitive scalar fields across reads (`findMany`, `findFirst`, `findUnique`), writes (`create`, `update`, `upsert`, `delete`), returning writes (`createManyAndReturn`, `updateManyAndReturn`), and nested `include` blocks while retaining all other scalar fields and relations. `omit` must be an object mapping field names to booleans (arrays and non-object values are rejected), unknown field names are rejected, and `select` and `omit` cannot be combined on the same level. SQL queries prune omitted columns from the column list while preserving join keys needed by active includes.

```typescript
const safeUsers = await db.user.findMany({
  omit: { passwordHash: true },
  include: {
    posts: { omit: { internalNote: true } },
  },
});

const mustExist = await db.user.findUniqueOrThrow({
  where: { id: 'u1' },
  omit: { passwordHash: true },
}); // throws An5NotFoundError (code: 'P2025') when no row matches

const createdUsers = await db.user.createManyAndReturn({
  data: [
    { email: 'a@example.com', role: 'member' },
    { email: 'b@example.com', role: 'member' },
  ],
  skipDuplicates: true,
  omit: { passwordHash: true },
});

const promotedUsers = await db.user.updateManyAndReturn({
  where: { role: 'member' },
  data: { role: 'verified' },
  select: { id: true, email: true, role: true },
});
```

## Returning Batch Writes

`createManyAndReturn` and `updateManyAndReturn` return the affected rows instead of only `{ count }`. Both accept `select`, `omit`, or `include` projections (with `select` and `omit` mutually exclusive):

```typescript
const created = await db.user.createManyAndReturn({
  data: [
    { email: 'a@example.com', role: 'member' },
    { email: 'b@example.com', role: 'member' },
  ],
  skipDuplicates: true,
  omit: { passwordHash: true },
});

const promoted = await db.user.updateManyAndReturn({
  where: { role: 'member' },
  data: { role: 'verified' },
  include: { posts: true },
});
```

Dialect behavior:
- **PostgreSQL and SQLite** use batch `RETURNING *` on `INSERT`/`UPDATE`; `skipDuplicates` maps to `ON CONFLICT DO NOTHING` for returning inserts.
- **SQL Server** uses `OUTPUT INSERTED.*` for `updateManyAndReturn` and for `createManyAndReturn` when `skipDuplicates` is off, falling back when a trigger table rejects the `OUTPUT` clause; `createManyAndReturn` with `skipDuplicates` processes rows individually.
- **MySQL**, heterogeneous/paginated batches, and `createManyAndReturn` with nested relation writes fall back to per-row inserts (inside a PostgreSQL savepoint when skipping duplicates in a transaction). `updateManyAndReturn` rejects nested relation writes (`updateManyAndReturn does not support nested relation writes`) and takes a pre-update snapshot plus re-fetch on its fallback path.
- **Google Sheets** implements both over in-memory create/update-many and reprojects the resulting rows.

## Complex Query Example

```typescript
// Find active users with published posts, ordered by join date
const users = await db.user.findMany({
  where: {
    isActive: true,
  },
  include: {
    posts: {
      select: {
        id: true,
        title: true,
        createdAt: true
      },
      orderBy: { createdAt: 'desc' },
      take: 5
    },
    _count: true
  },
  orderBy: { createdAt: 'desc' },
  take: 10
});
```

{% unless provider == 'googlesheets' %}

## Raw SQL Queries

For queries where you need direct SQL execution:

```typescript
const users = await db.$queryRawUnsafe(
  'SELECT id, email FROM users WHERE email = @p_0',
  'reader@example.com'
);
```

`$queryRawUnsafe`, `$executeRaw`, and `$executeRawUnsafe` accept positional values using dialect-native placeholders: `$1`, `$2`, ... on PostgreSQL (a placeholder may be reused or referenced out of order) and `?` on SQLite and MySQL. Translation ignores placeholders inside string literals, quoted/bracketed identifiers, `--`/`/* */` comments, and PostgreSQL dollar-quoted blocks. Transaction handles from `$transaction` and `$begin()` expose the same raw methods.

{% endunless %}
{% endif %}

## Client query capabilities

The examples above use `@an5/adapters` for TypeScript. Every generated client shares the
same query model from the schema, with language-idiomatic builders and a few
runtime-specific differences:

| | TypeScript | Python | .NET | Go | Rust | Java | Kotlin | Swift |
|---|---|---|---|---|---|---|---|---|
| Read rows | `findMany` | `find_many` | `FindMany` | `FindMany` | `find_many` | `findMany` | `findMany` | `findMany` |
| Filter | `where` object | `where` dict / dataclasses | `*WhereInput` (or SQL) | typed `*WhereInput` | typed `*WhereInput` | `An5Query.where` / `*Where` | query block / `*Where` | `Query(filter:)` / `*Where` |
| Sort | `orderBy` | `order_by` | `*OrderByInput` | `*SortOrder` | `SortOrder` | `An5Query.orderBy` | `orderBy(...)` | `Query.orderBy` |
| Paginate | `skip` / `take` | `skip` / `take` | `Skip` / `Take` | `Skip` / `Take` | `skip` / `take` | `skip` / `take` | `skip` / `take` | `skip` / `take` |
| Cursor pagination | `cursor` / `skip` / `take` | `cursor` / `skip` / `take` | — | — | — | — | — | — |
| Distinct | `distinct` | `distinct` | — | — | — | — | — | — |
| Omit fields | `omit` | `omit` | — | — | — | — | — | — |
| Strict lookup | `findFirstOrThrow` / `findUniqueOrThrow` | `find_first_or_throw` / `find_unique_or_throw` | — | — | — | — | — | — |
| Returning batch writes | `createManyAndReturn` / `updateManyAndReturn` | `create_many_and_return` / `update_many_and_return` | — | — | — | — | — | — |
| Select columns | `select` | `select` | `Select` | `Select` | `select` | `select` | `select` | `select` |
| Load relations | `include` | `include` | `Include` | `Include` | `include` | `include` | `include` | `include` |
| Aggregate | `aggregate` | `aggregate` | `Aggregate` | `Aggregate` | `aggregate` | `aggregate` | `aggregate` | `aggregate` |
| Group by | `groupBy` | `group_by` | `GroupBy` | `GroupBy` | `group_by` | `groupBy` | `groupBy` | `groupBy` |
| Raw SQL | `$queryRawUnsafe` | `query_raw` | `QueryRaw` | `QueryRaw` | `adapter().query_raw` | `queryRaw` | `query` | `query` |

The examples below use the fields of the generated example schema — `User` with
`id`, `email`, `name`, `createdAt`, and `Order` with `userId`, `total` — so the
queries line up across languages.

{% if code == "python" %}

### Python

```python
from an5_client import An5Client
from an5_orm_types import (
    IntFilter,
    NumberFilter,
    OrderAggregateHavingInput,
    OrderGroupByArgs,
    StringFilter,
    UserFindManyArgs,
    UserOrderByInput,
    UserWhereInput,
)

db = An5Client()  # reads DATABASE_URL

users = db.user.find_many(
    UserFindManyArgs(
        where=UserWhereInput(
            email=StringFilter(contains="@example.com", mode="insensitive"),
            created_at={"gte": "2026-01-01"},
        ),
        order_by=UserOrderByInput(created_at="desc"),
        skip=0,
        take=10,
        select=["id", "email", "createdAt"],
    )
)
```

The calls are synchronous and rows come back as plain dicts (plain dict `where` /
`order_by` arguments work identically to the dataclasses).

```python
stats = db.order.aggregate(
    where={"total": {"gte": 10}},
    _count=True,
    _sum={"total": True},
    _avg={"total": True},
    _min={"total": True},
    _max={"total": True},
)

print(stats["_count"]["_all"], stats["_sum"]["total"], stats["_avg"]["total"])

by_user = db.order.group_by(
    OrderGroupByArgs(
        by=["userId"],
        where={"total": {"gte": 10}},
        having=OrderAggregateHavingInput(
            _count={"_all": IntFilter(gte=1)},
            _sum={"total": NumberFilter(gte=100)},
        ),
        order_by={"userId": "asc"},
        take=10,
        _count={"_all": True, "user_id": True},
        _sum={"total": True},
    )
)
# [{"userId": "...", "_count": {"_all": 3, "userId": 3}, "_sum": {"total": 120.0}}, ...]
```

A few Python-specific details are worth knowing:

- **Structured aggregates match TypeScript.** `aggregate()` returns nested dicts such
  as `stats["_count"]["_all"]` and `stats["_sum"]["total"]`, and `group_by()` returns
  nested `_sum`/`_avg`/`_min`/`_max` dicts alongside scalar `_count` (or a dict with
  `_all` plus per-field keys when `_count` is a list/dict). Aggregate selectors accept
  a field name string, a list of field names, or a boolean dict (`_count` uses
  `True`/`"_all"`, a list, or a boolean dict for per-field counts), with schema
  field names and `snake_case` aliases resolved through metadata.
- **`find_many` supports skip-only pagination.** `skip` applies with or without `take`
  (PostgreSQL `LIMIT ALL OFFSET`, MySQL `LIMIT 18446744073709551615 OFFSET`, SQLite
  `LIMIT -1 OFFSET`, and SQL Server `OFFSET ... ROWS`); `group_by` supports `skip` on
  its own as well as `skip` + `take`.
- **Both schema names and `snake_case` aliases work.** `createdAt`/`created_at`,
  `startsWith`/`starts_with`, and `notIn`/`not_in` (plus `mode="insensitive"`) are
  resolved through generated metadata. Compound `@@unique` keys (`tenantId_email` /
  `tenant_id_email` and generated `*CompoundUniqueInput` dataclasses on `*WhereInput`)
  and `snake_case` or `None` overlap mutations on `update()` automatically resolve
  canonical columns and re-fetch the updated record. Unknown field or operator keys
  raise `ValueError`.
- **Field exclusion with `omit` and generated `*Omit` dataclasses.** Pass `omit={"password_hash": True}` or `UserOmit(password_hash=True)` on `find_many`/`find_first`/`find_unique`/`create`/`update`/`upsert`/`delete` and nested `include` entries to strip sensitive scalar fields cleanly (mutually exclusive with `select`).
- **Strict single-row lookups (`find_first_or_throw`, `find_unique_or_throw`).** Raise `An5NotFoundError` (`code = "P2025"`, exported from `an5_adapter` and generated clients) instead of returning `None` when no record matches.
- **Returning batch writes (`create_many_and_return`, `update_many_and_return`).** Pass `CreateManyAndReturnArgs` / `UpdateManyAndReturnArgs` (or keyword arguments) with optional `skip_duplicates`, `select`, `omit`, and `include` to insert or update multiple rows and receive the resulting records directly (via native `RETURNING *` on PostgreSQL/SQLite, `OUTPUT INSERTED.*` with trigger fallback on SQL Server, and pre-update snapshot + re-fetch on MySQL). `create_many_and_return` handles nested relation writes through its per-row fallback; `update_many_and_return` rejects nested relation writes.
- **Cursor-based pagination (`cursor`, `skip`, positive or negative `take`).** Pass `cursor={"id": last_id}, skip=1, take=10` (or negative `take` to page backward while preserving `order_by` order) on `find_many` and `find_first`.

```python
rows = db.query_raw(
    "SELECT userId, SUM(total) AS revenue FROM orders GROUP BY userId",
)
```

`query_raw` and `execute_raw` translate portable positional placeholders before
binding values: on PostgreSQL and MySQL, `$1`, `$2`, ... (including reuse and
out-of-order references) and `?` become `%s`; on SQLite and SQL Server, `$N`
and `%s` become `?`. A query that already uses its dialect's native placeholder
(`%s` on PostgreSQL/MySQL or `?` on SQLite/SQL Server) is left unchanged.
Translation skips string literals, comments, quoted identifiers, and PostgreSQL
dollar-quoted blocks, and escapes literal `%` when rewriting to `%s`.

```python
rows = db.query_raw(
    "SELECT id, email FROM users WHERE email = $1",
    "alice@example.com",
)
```

{% endif %}

{% if code == "dotnet" %}

### .NET (C#)

The generated .NET client provides typed `*WhereInput`, `*OrderByInput`,
`*FindManyArgs`, `*AggregateHavingInput`, and `*GroupByArgs` classes alongside
relational `ListRelationFilter<T>` / `RelationFilter<T>` filters:

```csharp
using System;
using System.Collections.Generic;
using An5Orm;
using An5Orm.Entities;

var db = new An5DbContext();  // reads DATABASE_URL

var users = db.User.FindMany(new UserFindManyArgs
{
    Where = new UserWhereInput
    {
        Email = new StringFilter { Contains = "@example.com", Mode = "insensitive" },
        CreatedAt = new DateTimeFilter { Gte = new DateTime(2026, 1, 1) },
    },
    OrderBy = new UserOrderByInput { CreatedAt = "desc" },
    Skip = 0,
    Take = 10,
    Select = new List<string> { "id", "email", "createdAt" },
});

var activeCount = db.User.Count(new UserCountArgs
{
    Where = new UserWhereInput
    {
        Email = new StringFilter { Contains = "@example.com" },
    },
});
```

`Aggregate` and typed `GroupBy` (including `Having` and per-field `_count`) are
available directly on `TableClient<T>` and `ViewClient<T>`:

```csharp
var stats = db.Order.Aggregate(
    count: true,
    sum: new List<string> { "total" },
    avg: new List<string> { "total" });
// Flat keys on Aggregate: stats["_count"], stats["_sum_total"], stats["_avg_total"]

var byUser = db.Order.GroupBy(new OrderGroupByArgs
{
    By = new List<string> { "userId" },
    Having = new OrderAggregateHavingInput
    {
        _sum = new OrderNumericAggregateFilter { Total = new NumberFilter { Gte = 400 } },
    },
    Count = new Dictionary<string, bool> { { "_all", true }, { "userId", true } },
    Sum = new List<string> { "total" },
    OrderBy = new OrderOrderByInput { UserId = "asc" },
    Take = 10,
});
// Typed GroupBy shapes nested sections: byUser[0]["_count"], byUser[0]["_sum"]
```

A few .NET-specific details are worth knowing:

- **Eager relation loading uses `Include` on `*FindManyArgs`, `*FindFirstArgs`, and `*FindUniqueArgs`:**
  pass `<Model>Include` (or a dictionary) with `true`, nested `<Child>FindManyArgs`
  (`Where`, `OrderBy`, per-parent `Skip`/`Take`, `Select`, nested `Include`), and
  `_count` (`true` or `select` with optional per-relation `Where`):

```csharp
var usersWithOrders = db.User.FindMany(new UserFindManyArgs
{
    Include = new UserInclude
    {
        Orders = new OrderFindManyArgs
        {
            Where = new OrderWhereInput { Total = new IntFilter { Gte = 100 } },
            OrderBy = new OrderOrderByInput { Total = "desc" },
            Skip = 0,
            Take = 5,
            Select = new List<string> { "id", "total" },
        },
        _count = true,
    },
});
```

- **`Aggregate(...)` returns flat keys (`_sum_total`), while typed
  `GroupBy(OrderGroupByArgs)` returns nested dictionaries (`_sum["total"]`).**
- **The client is synchronous throughout** — there is no `FindManyAsync` — and
  parameterized SQL predicates remain available as overloads on `FindMany`, `Count`,
  and `QueryRaw`:

```csharp
var revenue = db.Order.QueryRaw(
    "SELECT * FROM orders WHERE total >= @min",
    new Dictionary<string, object> { ["min"] = 10 });
```

- **Hand-written pagination stays dialect-aware.** `OFFSET ... FETCH NEXT` is
  MSSQL's syntax and it rejects parameters, so the page numbers are inlined
  there; SQLite and PostgreSQL take `LIMIT ... OFFSET`:

```csharp
var page = db.User.FindMany(
    "email LIKE @email ORDER BY createdAt DESC {% if provider == 'sqlserver' %}OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY{% else %}LIMIT 10 OFFSET 20{% endif %}",
    new Dictionary<string, object> { ["email"] = "%@example.com%" });
```

{% endif %}

{% if code == "golang" %}

### Go

```go
connStr := an5.GetDefaultConnectionString()
conn, err := sql.Open("{% case provider %}{% when 'postgresql' %}postgres{% when 'sqlite' %}sqlite3{% else %}sqlserver{% endcase %}", connStr)  // register the selected database/sql driver first
if err != nil {
	log.Fatal(err)
}
defer conn.Close()

db := an5.NewAn5DbContextWithConnStr(conn, connStr)
ctx := context.Background()

since := time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)

users, err := db.User.FindMany(ctx, &an5.UserFindManyArgs{
	Where: &an5.UserWhereInput{
		Email:     &an5.StringFilter{Contains: an5.StringPtr("@example.com"), Mode: "insensitive"},
		CreatedAt: &an5.DateTimeFilter{Gte: &since},
	},
	OrderBy: &an5.UserOrderByInput{
		CreatedAt: an5.SortOrderPtr(an5.SortOrderDesc),
	},
	Take:   an5.IntPtr(10),
	Skip:   an5.IntPtr(0),
	Select: []string{"id", "email", "created_at"},
	Include: &an5.UserInclude{
		Orders: &an5.OrderFindManyArgs{
			OrderBy: &an5.OrderOrderByInput{Total: an5.SortOrderPtr(an5.SortOrderDesc)},
			Take:    an5.IntPtr(5),
		},
		Count: true,
	},
})
```

Every call takes a `context.Context` and returns `([]T, error)`. `Take` and `Skip`
are `*int` pointers, and `Skip` works either on its own or paired with `Take`.
`Include` accepts typed `*<Model>Include` structs (or `map[string]interface{}`) across
`FindMany`, `FindFirst`, and `FindUnique`, supporting nested `Where`, `OrderBy`,
per-parent `Skip`/`Take`, `Select`, recursive `Include`, and `_count`.

Counting, aggregations, typed `GroupBy` (with `Having`), and raw SQL are all
built into `TableClient[T]`:

```go
stats, err := db.Order.Aggregate(ctx, an5.AggregateArgs{
	Count: true,
	Sum:   []string{"total"},
	Avg:   []string{"total"},
})
// Flat keys: stats["_count"], stats["_sum_total"], stats["_avg_total"]

byUser, err := db.Order.GroupBy(ctx, an5.OrderGroupByArgs{
	By: []string{"user_id"},
	Having: &an5.OrderAggregateHavingInput{
		Count: &an5.OrderCountAggregateFilter{All: &an5.IntFilter{Gte: an5.IntPtr(1)}},
		Sum:   &an5.OrderNumericAggregateFilter{Total: &an5.NumberFilter{Gte: an5.Float64Ptr(500)}},
	},
	OrderBy: &an5.OrderOrderByInput{UserId: an5.SortOrderPtr(an5.SortOrderAsc)},
	Take:    an5.IntPtr(10),
	Count:   []string{"_all", "user_id"},
	Sum:     []string{"total"},
})

rows, err := db.Order.QueryRaw(ctx,
	"SELECT * FROM orders WHERE total >= $1", 10)
```

Two things to know about the Go client:

- It defaults column identifiers to `snake_case` (`created_at`), while generated
  metadata resolves schema field names across SQLite, PostgreSQL, and SQL Server.
- `Include` loads related entities and `_count` in batched `WHERE col IN (...)`
  queries while automatically injecting and stripping join keys when `Select` is
  present, and `ListRelationFilter[T]` / `RelationFilter[T]` in `Where` emit
  correlated `EXISTS` / `NOT EXISTS` subqueries alongside `In` / `NotIn` across
  string, numeric, integer, and datetime filters.

{% endif %}

{% if code == "rust" %}

### Rust

```rust
use an5_client::{
    An5Client, DateTimeFilter, SortOrder, StringFilter,
    UserFindManyArgs, UserOrderByInput, UserWhereInput,
};

let db = An5Client::connect(&conn_str).await?;

let users = db.user().find_many(&UserFindManyArgs {
    where_: Some(UserWhereInput {
        email: Some(StringFilter {
            contains: Some("@example.com".to_string()),
            mode: Some("insensitive".to_string()),
            ..Default::default()
        }),
        created_at: Some(DateTimeFilter {
            gte: Some(since),
            ..Default::default()
        }),
        ..Default::default()
    }),
    order_by: Some(UserOrderByInput {
        created_at: Some(SortOrder::Desc),
        ..Default::default()
    }),
    take: Some(10),
    skip: 0,
    select: Some(vec!["id".to_string(), "email".to_string()]),
    include: None,
}).await?;
```

Everything is `async`, and every call returns a `Result`. Typed `aggregate`,
`group_by` (with `OrderAggregateHavingInput` and per-field `_count`),
`include` eager loading (on `FindManyArgs` and `FindFirstArgs`), and batch writes
(`create_many`, `update_many`, `delete_many`, `upsert`) are available directly on
each model handle (`db.order()`, `db.user()`), while raw SQL goes through
`db.adapter()`:

```rust
use an5_client::{
    NumberFilter, OrderAggregateArgs, OrderAggregateHavingInput, OrderGroupByArgs,
    OrderNumericAggregateFilter, OrderOrderByInput, SortOrder,
};
use serde_json::json;

let by_user = db.order().group_by(&OrderGroupByArgs {
    by: vec!["user_id".to_string()],
    having: Some(OrderAggregateHavingInput {
        sum: Some(OrderNumericAggregateFilter {
            total: Some(NumberFilter { gte: Some(200.0), ..Default::default() }),
        }),
        ..Default::default()
    }),
    order_by: Some(OrderOrderByInput { user_id: Some(SortOrder::Asc), ..Default::default() }),
    count: Some(json!({ "_all": true, "user_id": true })),
    sum: Some(vec!["total".to_string()]),
    take: Some(10),
    ..Default::default()
}).await?;

println!("count={} sum={}", by_user[0]["_count_user_id"], by_user[0]["sum_total"]);

let agg = db.order().aggregate(&OrderAggregateArgs {
    sum: Some(vec!["total".to_string()]),
    ..Default::default()
}).await?;

println!("{}", agg["_count"]);       // COUNT(*) is always included
println!("{}", agg["_sum_total"]);

let users_with_orders = db.user().find_many(&UserFindManyArgs {
    include: Some(json!({ "orders": { "orderBy": { "total": "desc" }, "take": 5 } })),
    ..Default::default()
}).await?;

let rows = db.adapter()
    .query_raw("SELECT userId, SUM(total) AS revenue FROM orders GROUP BY userId", &[])
    .await?;
```

Two things to know about the Rust client:

- `aggregate()` returns flat keys like `agg["_sum_total"]`, while `group_by()`
  returns `_count`, `_count_<field>`, and unprefixed `<op>_<field>` keys such as
  `sum_total` / `avg_total`.
- Filter fields use Rust-safe names such as `in_list` and `not_in` (serialized
  with `#[serde(rename = "in")]` / `#[serde(rename = "notIn")]`, including on
  `DateTimeFilter`, alongside `BoolFilter.not`), and query args are passed by
  reference (`&UserFindManyArgs`).

{% endif %}

{% if code == "java" %}

### Java

```java
import an5.adapters.An5Aggregate;
import an5.adapters.An5Query;
import an5.client.An5DbContext;
import an5.client.An5OrmTypes.NumberFilter;
import an5.client.An5OrmTypes.OrderAggregateHaving;
import an5.client.An5OrmTypes.OrderGroupBy;
import an5.client.An5OrmTypes.OrderNumericAggregateFilter;
import an5.client.An5OrmTypes.StringFilter;
import an5.client.An5OrmTypes.UserWhere;
import an5.client.User;

import java.util.List;
import java.util.Map;

try (An5DbContext db = new An5DbContext(System.getenv("DATABASE_URL"))) {
  UserWhere where = new UserWhere();
  where.Email = StringFilter.has("@example.com").insensitive();

  List<User> users = db.getUser().findMany(new An5Query()
      .where(where.toMap())
      .orderBy("createdAt", "desc")
      .skip(0)
      .take(10)
      .select("id", "email", "createdAt"));
}
```

Every model and view client shares `An5Query` across `findMany`, `findFirst`, and `findUnique`:
`where` takes the map `UserWhere.toMap()` produces, `orderBy`, `skip`, `take`, `select` and
`include` chain onto it, and `_count` hydrates `user.getCount()` (`Map<String, Integer>`, `null` when omitted).
`StringFilter` also provides `.insensitive()` / `.mode("insensitive")` (or `Filters.insensitive(...)` on
raw maps). Calls are synchronous and throw `SQLException`.

Aggregates and typed `GroupBy` (including `Having` and per-field `count`) live on
the same client:

```java
Map<String, Object> stats = db.getOrder().aggregate(
    new An5Aggregate().count().sum("total").avg("total"));

OrderAggregateHaving having = new OrderAggregateHaving();
having._sum = new OrderNumericAggregateFilter();
having._sum.Total = NumberFilter.atLeast(400);

List<Map<String, Object>> byUser = db.getOrder().groupBy(
    new OrderGroupBy()
        .by("userId")
        .having(having)
        .count("_all", "userId")
        .sum("total")
        .orderBy("userId", "asc")
        .take(10));
```

`count()`, `sum()`, `avg()`, `min()` and `max()` all come back flat and as `Number`
values: `stats.get("_count")`, `stats.get("_sum_total")`. Per-field counts in
`groupBy` appear as `_count_<field>` (and `_count` for `*`).

Raw SQL goes through the context, or through `db.adapter()` for anything the typed
clients miss:

```java
List<Map<String, Object>> rows = db.queryRaw(
    "SELECT userId, SUM(total) AS revenue FROM orders GROUP BY userId");
```

{% endif %}

{% if code == "kotlin" %}

### Kotlin

```kotlin
import an5.adapters.Sort
import an5.client.An5Config
import an5.client.An5Db
import an5.client.An5Orm

An5Db(An5Config.connectionString()).use { db ->
    val users = db.user.findMany {
        where(
            An5Orm.UserWhere(
                email = An5Orm.StringFilter.has("@example.com").insensitive()
            ).build()
        )
        orderBy("createdAt", Sort.DESC)
        skip(0)
        take(10)
        select("id", "email", "createdAt")
    }

    val stats = db.order.aggregate {
        count()
        sum("total")
        avg("total")
    }

    val byUser = db.order.groupBy(
        An5Orm.OrderGroupBy()
            .by("userId")
            .having(
                An5Orm.OrderAggregateHaving(
                    _sum = An5Orm.OrderNumericAggregateFilter(
                        total = An5Orm.NumberFilter.atLeast(400)
                    )
                )
            )
            .count("_all", "userId")
            .sum("total")
            .orderBy("userId", Sort.ASC)
            .take(10)
    )

    val rows = db.query(
        "SELECT userId, SUM(total) AS revenue FROM orders GROUP BY userId")
}
```

`findMany { ... }`, `findFirst { ... }`, and `findUnique { ... }` use a `QueryBuilder`
block across both `ModelClient` and `ViewClient` (`include` `_count` hydrates `user.count`,
or `null` when omitted), while typed `*GroupBy` / `*AggregateHaving` builders compile
checked `HAVING` clauses and per-field `count("_all", "userId")`. Aggregate keys are flat
— `stats["_count"]`, `stats["_sum_total"]` — and `db.query` is the raw-SQL escape hatch.

{% endif %}

{% if code == "swift" %}

### Swift

```swift
import An5Adapters
import An5Client

let db = try An5Db(connectionString: try An5Config.connectionString())

var byEmail = An5Orm.UserWhere()
byEmail.email = An5Orm.StringFilter.has("@example.com").insensitive()

let users = try db.user.findMany(Query(
    filter: byEmail.build(),
    orderBy: [["createdAt": "desc"]],
    skip: 0,
    take: 10,
    select: ["id", "email", "createdAt"]
))

var orders = Aggregate()
orders.count = true
orders.sum = ["total"]
orders.average = ["total"]
let stats = try db.order.aggregate(orders)

var having = An5Orm.OrderAggregateHaving()
var sumFilter = An5Orm.OrderNumericAggregateFilter()
sumFilter.total = An5Orm.NumberFilter.atLeast(400)
having._sum = sumFilter

let byUser = try db.order.groupBy(
    An5Orm.OrderGroupBy()
        .by("userId")
        .having(having)
        .count("_all", "userId")
        .sum("total")
        .orderBy([["userId": "asc"]])
        .take(10)
)

let rows = try db.query(
    "SELECT userId, SUM(total) AS revenue FROM orders GROUP BY userId")
```

`Query` and `Aggregate` are value types across `ModelClient` and `ViewModelClient`
(`findMany`, `findFirst`, `findUnique`, and `update` with `Query`, hydrating `_count` into
`user.count` as `[String: Int]?`), and generated `*GroupBy` / `*AggregateHaving` builders
add type-safe `HAVING` filtering and per-field `count`. Aggregate keys are flat —
`stats["_count"]`, `stats["_sum_total"]` — and `db.query` is the raw-SQL escape hatch.

{% endif %}
{% endif %}

## Next Steps

- [Relations]({{ '/guides/relations/' | relative_url }}) - Model relationships & nested writes
- [Deployment]({{ '/guides/deployment/' | relative_url }}) - Production configuration
