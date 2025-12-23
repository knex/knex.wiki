# Next iteration of knex migrations

Meta-issue: https://github.com/knex/knex/issues/6293

## Consider not even having transactions be a thing

Currently, knex creates transactions at the migration-runner level. That's dubiously useful for a few reasons:
- Most databases don't support rolling back DDL statements
- Those that do are the exception and not the rule. Having an option to "run migrations in a transaction" can give a false sense of security where it is not warranted
- By putting the choice in the user's hands, we take away the "magic" and encourage users to know what their migrations are doing clearly; meanwhile, based postgres users can just write a single wrapping method around everything and be happy, which isn't too onerous
- At the knex-internals level, transactions in non-postgres non-sqlite databases _are_ useful, specifically for the purpose of making atomic _DML_ statements (not DDL statements) in service of emulating unsupported DDL statements. Since DDL statements on many databases auto-commit transactions, it makes sense to write these emulation functions to clearly model and represent the behavior they're actually performing, and keeps us honest with our code: we implement these functions using fine-grained transactions wrapping only the DML statements where they provide value

The runner gets simpler because it doesn't care about transactions at all, the dialect code is easier to reason about, and the users are safer because they don't produce migrations that run but can fail in unexpected ways.

Alternate approach: only support "automatically" wrapping migrations in a transaction on postgres-based databases where it's known to be correct?

# Code architecture cleanup

## Consider using generators

There's a lot of awkwardness around handling cases where we implement behavior that needs to execute multiple queries. There are various conditionals, array-or-not-array checks, differing methods and code paths, etc. It's likely that we can simplify a lot of that by just using generators, e.g.

```js
*somethingComplicated() {
  const columns = yield knex.columnInfo();
  const rows = yield doSomethingWith(columns);
  return rows.map(...);
}
```

Note that this is not an _async_ generator; the expectation here is that it yields a query builder (not a promise for the result of an executed query), and receives the result of the previously-executed query as its next argument.

Such generator functions also can be executed without needing to know about asynchronicity, so if the core query-running behavior operated in this way, it might help to support performing synchronous database operations on better-sqlite3.

