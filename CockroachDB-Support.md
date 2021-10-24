## Checklist

### Tables
- [ ] default PK auto create column [`rowid`](https://www.cockroachlabs.com/docs/stable/serial.html#use-serial-to-auto-generate-primary-keys)
- [ ] support [`INTERLEAVE IN PARENT`](https://www.cockroachlabs.com/docs/stable/interleave-in-parent)
- [ ] support [`PARTITION BY`](https://www.cockroachlabs.com/docs/stable/partitioning) differs from postgresql

### Indexes
- [ ] change PK / PK to second index - [alter table](https://www.cockroachlabs.com/docs/stable/alter-primary-key.html)
- [ ] drop PK or second index - [drop constraint](https://www.cockroachlabs.com/docs/stable/drop-constraint)
- [ ] [INVERTED](https://www.cockroachlabs.com/docs/stable/inverted-indexes) index for `jsonb`/`array`/ spatial
- [ ] `COVERING` and `INCLUDE` are aliases for [`STORING`](https://www.cockroachlabs.com/docs/stable/indexes.html#storing-columns) index
- [ ] [Hash-sharded index](https://www.cockroachlabs.com/docs/stable/create-index.html#create-a-hash-sharded-secondary-index)
- [ ] (**v20.2+**) [partial Indexes](https://www.cockroachlabs.com/docs/v20.2/partial-indexes.html)
- [ ] (**v20.2+**) [spatial indexes](https://www.cockroachlabs.com/docs/v20.2/spatial-indexes)

### Columns
- [ ] default value by `unique_rowid()` for type `int`
- [ ] default value by `gen_random_uuid()` for type `uuid`
- [x] [`CHECK`](https://www.cockroachlabs.com/docs/stable/check) constraint
- [ ] (**v20.2+**) type [`enum`](https://www.cockroachlabs.com/docs/v20.2/enum.html)

### Queries / Transactions
- [x] support [`UPSERT`](https://www.cockroachlabs.com/docs/stable/upsert) [PR#4767](https://github.com/knex/knex/pull/4767)
- [ ] support select and transaction with [`AS OF SYSTEM TIME <time>`](https://www.cockroachlabs.com/docs/stable/as-of-system-time.html)
- [ ] support [`WINDOW`](https://www.cockroachlabs.com/docs/v20.2/window-functions.html) function
- [ ] `where` with time using [cost-based optimizer](https://www.cockroachlabs.com/docs/stable/known-limitations.html#filtering-by-now-results-in-a-full-table-scan) without full table scan
- [ ] column name from an outer column inside a subquery as [`?column?`](https://www.cockroachlabs.com/docs/stable/known-limitations.html#column-name-from-an-outer-column-inside-a-subquery-differs-from-postgresql)
- [ ] Limitation of [schema changes within transactions](https://www.cockroachlabs.com/docs/stable/known-limitations.html#schema-changes-within-transactions)

### Dialect
- [x] [version](https://www.cockroachlabs.com/docs/stable/cockroach-version.html) check
- [ ] support BigInt
- [ ] [cancel query](https://www.cockroachlabs.com/docs/stable/manage-long-running-queries)
- [ ] unsupported stream
- [ ] add [functions](https://www.cockroachlabs.com/docs/stable/functions-and-operators.html) in `FunctionHelper` and refactoring for difference dialect
- [x] **(v20.2+)** `for share` / `nowait`
- [x] **(dev)** `skip locked` https://github.com/cockroachdb/cockroach/issues/40476
- [ ] Postgres schemas
- [ ] Materialized views
