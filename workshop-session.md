---
layout: default
title: PostgreSQL Internals Hands-on Session
permalink: /workshop-session
---

# PostgreSQL Internals Hands-on Session

This hands-on session walks through PostgreSQL internals from the ground up: the source tree, build/test cycle, memory contexts, and query lifecycle (parse -> plan -> execute), inspected live with a debugger.

## Top-level PostgreSQL folders

| Folder | What it contains |
|---|---|
| `config/` | Autoconf support files and platform checks; for example, `config.guess` detects the build system and `c-compiler.m4` checks compiler capabilities. |
| `contrib/` | Optional extensions, utilities, and examples distributed with PostgreSQL. |
| `doc/` | PostgreSQL documentation sources and documentation build files. |
| `src/` | Core PostgreSQL source code, including the backend, frontend tools, interfaces, tests, and shared code. |

## Hacking Postgres

### Postgres messaging and logging

PostgreSQL uses `ereport()` to report messages with a severity. Example -

```c
ereport(NOTICE,
        (errmsg("pg_backend_pid() was called")));
```

| Severity | Effect |
|---|---|
| `INFO` | Reports information to the client without interrupting the command. |
| `NOTICE` | Sends useful information from the server to the connected client. |
| `ERROR` | Aborts the current command/transaction. |
| `FATAL` | Terminates only the current PostgreSQL process. |
| `PANIC` | take down the other backends with me. |

[ ] **Task:** Modify `pg_backend_pid()` to emit a notice every time it is called.

To reflect your changes, once edits are done -

```bash
make && make install
pg_ctl \
  -D "$PG_WORKSHOP_ROOT/pg-workshop-data" \
  -l "$PG_WORKSHOP_ROOT/pg-workshop.log" \
  -o "-p 55432" \
  restart

psql -p 55432 postgres
```

### SQL life cycle - parse, plan and execute

Create a small table with no index so PostgreSQL chooses a predictable
sequential-scan plan:

```sql
CREATE TABLE workshop_users (
    id integer,
    name text
);

INSERT INTO workshop_users VALUES
    (1, 'Ada'),
    (2, 'Linus');

SELECT id, name
FROM workshop_users
WHERE id = 2;
```

#### Parse

Set a breakpoint on `pg_parse_query`, then run the `SELECT` in `psql`:

```gdb
break pg_parse_query
continue
```

`pg_parse_query()` parses the SQL string and returns a `List` containing one
`RawStmt` for each semicolon-separated SQL statement.
`parsetree_list` is PostgreSQL's **raw parse-tree representation** produced after applying PostgreSQL's SQL lexer and grammar rules.

After `pg_parse_query()` returns to `exec_simple_query()`, pretty-print
`parsetree_list`:

[ ] **Task:** `call pprint(parsetree_list)` and observe output for table name, column names and overall structure.

#### Analyze and rewrite

`pg_analyze_and_rewrite_fixedparams()` - It takes one
`RawStmt` and returns a `List` of analyzed and rewritten `Query` trees.

During analysis, PostgreSQL resolves table and column names, functions,
operators, and data types. Rewriting then
applies rules such as view expansion.

This stage consults system catalogs such as `pg_class`, `pg_attribute`,
`pg_type`, `pg_proc`, `pg_operator`, `pg_namespace`, and `pg_rewrite`.
PostgreSQL normally accesses this metadata through its syscache and relcache
rather than scanning the catalog tables every time.

[ ] **Task:** print querytree_list and try to look OPEXPR.opfuncid in pg_proc, opresulttype in pg_type, opno in pg_operator, table workshop_users in pg_class.

#### Plan

`pg_plan_queries()` takes the analyzed and rewritten `querytree_list` and
returns a `List` of `PlannedStmt` nodes containing executable plan trees.

For each `Query`, the planner chooses access paths: alternative
ways to retrieve rows from a relation, such as a sequential scan, index scan,
or bitmap heap scan. It compares their estimated costs and builds the selected
plan.

[ ] **Task:** print plantree_list and try to understand output.

#### Execute a sequential scan

`ExecSeqScan()` executes a `SeqScan` plan node. It repeatedly reads the next
visible table row through the table access method, evaluates the `WHERE` condition, and returns matching rows to its parent
executor node. The scan continues until the table is exhausted.

### Hooks

Hooks are function pointers exposed by PostgreSQL at selected stages of
processing. Extensions can assign their own functions to these pointers to
extend core behavior without modifying the PostgreSQL source.
Well-behaved extensions save and call the previous hook so multiple extensions
can participate in a hook chain.

Let's look at the `contrib/auto_explain` extension. It installs executor hooks,
and uses them to log execution plans.
`auto_explain` automatically writes the plans of queries that exceed a
configured duration to the PostgreSQL server log.

Build and install the extension:

```bash
make -C contrib/auto_explain
make -C contrib/auto_explain install
```

Load it in the current session and run a query; no server restart or
`CREATE EXTENSION` is required:

```sql
LOAD 'auto_explain';
SET auto_explain.log_min_duration = 0;
SELECT id, name FROM workshop_users WHERE id = 2;
```

Attach GDB to that `psql` session's backend and verify that execution enters the
extension hook:

```gdb
break explain_ExecutorStart - checks eligibility
break explain_ExecutorRun - track nesting
break explain_ExecutorEnd - get explain plan and print
```

[ ] **Task:** search these hooks in code and observe their usage.

### Memory contexts

A memory context is PostgreSQL's hierarchical memory-management system.
This gives objects an explicit lifetime and ensures that memory
is reclaimed reliably when a query finishes or an error interrupts execution.

| Context | Typical lifetime and purpose |
|---|---|
| `TopMemoryContext` | Root context that lives for the lifetime of a backend process. |
| `CacheMemoryContext` | Long-lived catalog, relation, and other backend caches. |
| `MessageContext` | Input and temporary data for the current frontend protocol message; reset for the next message. |
| `ExprContext` | Temporary expression-evaluation memory, typically reset once for every input tuple. |

## Sample extension

We will review and improve
[`pg_ddl_guard`](https://github.com/cooltodinesh/pg_ddl_guard), a sample
PostgreSQL extension that blocks guarded DDL outside a maintenance window.

Workshop tasks include reading code, understanding its
GUCs and regression tests, and implementing an
improvement through a fork and pull request.

## More topics to explore

- **Add a new GUC:** define a setting, choose its scope and default, and explore
  check, assign, and show hooks.
- **Add a simple SQL-callable C function:** wire a C function into SQL and learn
  `Datum`, `PG_FUNCTION_ARGS`, null handling, type conversion, and catalog
  registration.
- **Add a regression test and intentionally break it:** add SQL and expected
  output, run the regression suite, inspect `regression.diffs`, and fix the
  failure.
- **Add a field to `EXPLAIN` output:** follow plan and executor data into the
  explain machinery and expose one new diagnostic value.
- **Understand and use `perf`:** record a PostgreSQL workload, inspect hot
  functions and call stacks, and connect profiling output back to the source.
- **Implement a foreign data wrapper:** expose a simple external resource as a
  PostgreSQL foreign table and learn the FDW planning and execution callbacks.
