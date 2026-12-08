# Database Tools

Database verification for Postgres, MySQL, and SQLite. **Readonly by default**; writable transactions are opt-in per connection.

**Drivers.** Postgres (`pg`) and MySQL/MariaDB (`mysql2`) are optional peer dependencies, loaded only when actually used — a missing one surfaces as an agent-readable error naming the `npm install` command. **SQLite needs no driver at all**: it runs on Node's built-in `node:sqlite`, which is why the package declares `engines.node >= 22.16.0`. On an older Node the connection refuses to open (that release added the `StatementSync.columns()` / `setReturnArrays()` the engine depends on; without them a `SELECT` would silently return an empty result set).

**Boolean flag convention.** Fields typed `z.boolean().optional()` upstream (e.g. `allowWrites`, `writable`, `allowAutoCommit`, `drain`) are exposed as a single CLI switch — passing it sends `true`; omitting it sends `undefined` and the server applies its documented default. **`--no-<flag>` is NOT registered.** To force `false`, call via MCP / `run execute`.

**Bind values (`--params`).** Pass values as bind parameters, never interpolated into the SQL. Placeholders follow the dialect: `$1`, `$2` on Postgres, `?` on MySQL and SQLite. `--params` is a **variadic** flag: repeated tokens (`--params cust-1 42`), each bound as a string, with no JSON parsing (`--params '["cust-1"]'` binds the literal text `["cust-1"]`). For typed values (numbers, `null`, booleans) call the tool through MCP or `run execute`. In a shell, single-quote SQL that contains `$1` so the shell does not expand it.

**Readonly enforcement (`query`, `snapshot`):**
- Parser layer: only `SELECT` / `WITH` / `EXPLAIN` / `SHOW` / `DESCRIBE` / `PRAGMA` / `VALUES` / `TABLE` leading keywords accepted; multi-statement rejected; `WITH` / `EXPLAIN` are scanned for embedded `INSERT` / `UPDATE` / `DELETE`.
- Server-side guard (the actual safety): Postgres `default_transaction_read_only=on`, MySQL `SESSION TRANSACTION READ ONLY`, SQLite OS-level readonly file open. The parser is a clean-error layer; the server is the guarantee. `BACKEND_DB_READONLY_ENFORCE=false` relaxes only the parser.

**Column-name redaction** (`BACKEND_DB_QUERY_REDACT_KEYS`, default includes `password`, `token`, `api_key`, `password_hash`, …) replaces matching values with `[REDACTED]` on every result path; nested JSON/JSONB column values are walked too.

---

## connect

Open a named database connection. Prefer `--connection-string-env` so the credential stays in `process.env` and never enters the agent's context. Re-connecting under an existing name closes and replaces that connection (`replaced: true`), and drops its snapshots and watchers.

```bash
ironbee-backend-devtools-cli db connect --name <name> --type <enum> (--connection-string <url> | --connection-string-env <var>) [--allow-writes]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Session-unique connection name used by every other `db` tool. |
| `--type` | enum | Yes | - | `postgres` (needs `pg`) / `mysql` (needs `mysql2`) / `sqlite` (built-in `node:sqlite`, no install). |
| `--connection-string` | string | Conditional | - | Postgres / MySQL: an absolute URI, `postgres://user:pw@host:port/db` / `mysql://user:pw@host:port/db`. SQLite: `sqlite:/path/to/db.sqlite`, `:memory:`, or a bare file path. One of `--connection-string` or `--connection-string-env` is required. |
| `--connection-string-env` | string | Conditional | - | Name of the env var holding the connection string (preferred). |
| `--allow-writes` | boolean | No | server `false` | Switch — pass to open the connection in writable mode. Required for writable transactions, `seed` and `run-script`. |

**Output:** `name`, `type`, `allowWrites`, `replaced`, `serverVersion`, `serverExtra?`.

**Connection-string shape (Postgres / MySQL).** On MySQL the host comes from the URI's authority alone: any `host` parameter is refused. On Postgres a `?host=` parameter that is not a path replaces the authority's host (the last non-empty one wins, as `pg` reads it), and that host is the one checked against the allowlist and dialled. No form that names a Unix socket opens: a leading-`/` socket directory, a `socket:` scheme, a host that is a path once decoded (`%2F…`, or a `host=/…` parameter), a `socketPath` parameter, a URI with no host, a host with characters outside letters, digits, `.`, `-`, `_`, `:` and brackets, and any string that is not an absolute URI (a libpq `key=value` string included). Each is refused with a tool error that names the shape. SQLite is a local file and is exempt.

**Network.** When `BACKEND_ALLOWED_DOMAINS` is set, the connection-string host must match it or `connect` throws (see the allowlist table in [request.md](./request.md#network-rules)). `BACKEND_PROXY_SERVER` does not apply: `pg` and `mysql2` dial the database over a direct TCP connection.

**Secret references.** Accepted in `--connection-string` on a run seeded with secrets (see [secrets](./secrets.md)): write the reference in place of the credential, e.g. `postgres://app:{{secret:orders-db.password}}@db.example.com:5432/orders`. The secret must be a `generic` one bound to the URI's host. A reference that is unknown, misspelled or not bound to that host makes `connect` throw, and nothing connects.

---

## disconnect

Close a connection. Auto-stops any watchers attached to it and drops the snapshots taken against it. Safe to call when the name is not open (`disconnected: false`).

```bash
ironbee-backend-devtools-cli db disconnect --connection <name>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Connection to close. |

---

## list-connections

List all open connections with their transaction state, active watcher ids and snapshot counts.

```bash
ironbee-backend-devtools-cli db list-connections
```

No arguments.

---

## list-tables

List all tables and views visible on a connection (`kind: table | view`). Postgres: every schema except `pg_catalog` / `information_schema`. MySQL: the connection's current database. SQLite: every non-`sqlite_*` table/view.

```bash
ironbee-backend-devtools-cli db list-tables --connection <name>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection. |

---

## describe-table

Full schema for a table or view: columns (name, dataType, nullable, defaultValue, isPrimaryKey), primary key, indexes, foreign keys, and a row count estimate (statistics-based on Postgres/MySQL, exact `COUNT(*)` on SQLite, absent for views).

```bash
ironbee-backend-devtools-cli db describe-table --connection <name> --table <table> [--schema <schema>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection. |
| `--table` | string | Yes | - | Table or view name. |
| `--schema` | string | No | (engine default) | Schema (Postgres) or database (MySQL); required when the name is ambiguous. |

---

## query

Run one parameterized SQL statement. Readonly-enforced (see top of file) unless a writable transaction is open on the connection, in which case `INSERT` / `UPDATE` / `DELETE` are accepted too.

```bash
ironbee-backend-devtools-cli db query --connection <name> --sql <sql> [--params <value...>] [--row-limit <n>] [--timeout-ms <n>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection. |
| `--sql` | string | Yes | - | One statement with placeholders (`$1` / `?` per dialect). |
| `--params` | array | No | - | Variadic bind values, one token per placeholder (`--params cust-1 shipped`). |
| `--row-limit` | number | No | `1000` | Cap on returned rows (max 50000). `truncated: true` means more rows exist. |
| `--timeout-ms` | number | No | `30000` | Per-query timeout. Ignored by SQLite. |

**Output:** `connection`, `columns`, `rows`, `rowCount`, `rowsAffected?`, `truncated`, `inTransaction`.

```bash
ironbee-backend-devtools-cli --json db query --connection main \
  --sql 'SELECT id, status FROM orders WHERE customer_id = $1' --params cust-1
```

---

## snapshot

Capture a point-in-time set of rows from a table, keyed by primary key. Used with `diff` for before-vs-after assertions ("did exactly the right row change?"). A table with no primary key falls back to a row-content key (`primaryKey: []`), so a changed row shows up as one removed plus one added.

```bash
ironbee-backend-devtools-cli db snapshot --connection <name> --table <table> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection. |
| `--table` | string | Yes | - | Table to snapshot. |
| `--schema` | string | No | (engine default) | Schema / database qualifier. |
| `--where` | string | No | - | WHERE clause body (without `WHERE`), with placeholders. Validated by the readonly parser. |
| `--params` | array | No | - | Variadic bind values for `--where`. |
| `--order-by` | string | No | - | ORDER BY body, for deterministic truncation. |
| `--row-limit` | number | No | `5000` | Cap on captured rows (max 100000). A diff against a `truncated` snapshot is advisory. |
| `--timeout-ms` | number | No | `30000` | Per-query timeout. |

Returns a `snapshotId` used by `diff`, plus `primaryKey`, `columns`, `rowCount`, `truncated`, `capturedAt` and a `sample` of rows.

---

## diff

Compute added / removed / changed rows between two snapshots. Each changed row enumerates the columns that differ (`changedColumns`) with `before` and `after`.

```bash
ironbee-backend-devtools-cli db diff --from <snapshotId> --to <snapshotId>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--from` | string | Yes | - | Snapshot id (typically the "before"). |
| `--to` | string | Yes | - | Snapshot id (typically the "after"). |

**Output:** `added[]`, `removed[]`, `changed[]` (each with `kind`, `key`, `before?`, `after?`, `changedColumns?`), their counts, `primaryKey`, and `truncated` (either snapshot was truncated, so the diff is advisory).

---

## watch-changes

Start a polling change feed on a table. Each poll cycle's diff is pushed into a ring buffer; drain with `get-changes`. Watchers stop on `disconnect` or session close.

```bash
ironbee-backend-devtools-cli db watch-changes --connection <name> --table <table> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection. |
| `--table` | string | Yes | - | Table to watch. |
| `--schema` | string | No | (engine default) | Schema / database qualifier. |
| `--where` | string | No | - | WHERE clause body scoping the rows polled per cycle. |
| `--params` | array | No | - | Variadic bind values for `--where`. |
| `--poll-interval-ms` | number | No | `1000` | Poll cadence (minimum 50). |
| `--max-buffer-events` | number | No | `1000` | Ring buffer event cap (max 10000). Oldest events drop first. |
| `--row-limit` | number | No | `5000` | Per-cycle row cap (max 100000). |
| `--timeout-ms` | number | No | `10000` | Per-cycle query timeout. |

Returns a `watchId` used by `get-changes`.

---

## get-changes

Drain (or peek at) buffered change events from a watcher. Each event is one poll cycle's diff (added / removed / changed). Default behavior is **drain** — events are returned and the buffer is cleared.

```bash
ironbee-backend-devtools-cli db get-changes --watch-id <id> [--drain]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--watch-id` | string | Yes | - | Id returned by `watch-changes`. |
| `--drain` | boolean | No | server `true` | Switch — passing it (or omitting it) drains the buffer after returning. **There is no `--no-drain`**; to peek without clearing, call via MCP / `run execute` with `drain: false`. |

**Output:** `events[]`, `eventCount`, `droppedCount` (non-zero means you fell behind), `pollCount` (rises even with no diffs: a liveness check), `lastError?` (the latest failed cycle; the watcher keeps running), `stopped`.

---

## transaction-begin

Open a transaction on a connection. Two modes: readonly (default) or writable. Writable mode requires the connection to have been opened with `--allow-writes`. One active transaction per connection; open transactions roll back on session close.

```bash
ironbee-backend-devtools-cli db transaction-begin --connection <name> [--writable]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection. |
| `--writable` | boolean | No | server `false` | Switch — pass to open a writable transaction (requires `--allow-writes` on `connect`). |

---

## transaction-commit

Commit the active transaction on a connection.

```bash
ironbee-backend-devtools-cli db transaction-commit --connection <name>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection with an active transaction. |

---

## transaction-rollback

Roll back the active transaction. The canonical "test fixture cleanup" verb.

```bash
ironbee-backend-devtools-cli db transaction-rollback --connection <name>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection with an active transaction. |

---

## seed

Insert structured rows into a table. Each row is a column-keyed object; the tool generates a parameterized `INSERT` per row (rows may carry different column subsets). Requires `--allow-writes` on the connection AND either an active writable transaction OR `allowAutoCommit`. Capped at 10000 rows per call.

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection (must allow writes). |
| `--table` | string | Yes | - | Target table. |
| `--schema` | string | No | (engine default) | Schema / database qualifier. |
| `--rows` | array | Yes | - | Array of `{column: value, ...}` row objects (1 to 10000). An array of objects: not settable from the CLI, see below. |
| `--allow-auto-commit` | boolean | No | server `false` | Switch — pass to permit inserts outside an explicit transaction (permanent). Default is to require an active writable transaction. |
| `--timeout-ms` | number | No | `30000` | Per-row insert timeout. |

`--rows` is an **array of objects**, which the CLI's variadic flag cannot carry (each token arrives as a string). Call `seed` through MCP or `run execute`, with the camelCase field names:

```bash
ironbee-backend-devtools-cli run execute --code "return await callTool('db_seed', { connection: 'main', table: 'users', rows: [{ id: 'u1', email: 'a@example.com' }, { id: 'u2', email: 'b@example.com' }] }, true);"
```

**Output:** `rowsAttempted`, `rowsAffected`, `inTransaction`.

---

## run-script

Execute a raw multi-statement SQL script. Bypasses the readonly parser. Required for DDL (`CREATE TABLE`, `ALTER`, `DROP`), `TRUNCATE` and cross-table setup. Requires `--allow-writes` on the connection.

```bash
ironbee-backend-devtools-cli db run-script --connection <name> --sql <sql> [--timeout-ms <n>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection` | string | Yes | - | Open connection (must allow writes). |
| `--sql` | string | Yes | - | Multi-statement SQL body, separated by `;`. |
| `--timeout-ms` | number | No | `60000` | Whole-script timeout. The CLI stops waiting after its global `--timeout` (default `30000`): raise that above `--timeout-ms` for a long script (`ironbee-backend-devtools-cli --timeout 70000 db run-script …`). |

**Output:** `statementCount` (a best-effort split on `;`), `inTransaction`. Assert on the effect with `query`, not on the count.
