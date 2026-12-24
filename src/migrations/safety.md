# Safety

A migration changes the schema of a live database. So we plan everything before writing anything, only one program migrates a database at a time, and we keep a record of every statement we ran.

## Plan first, then apply

Each run goes through the same steps for every datasource:

1. Read the database: tables, columns, keys, constraints.
2. Compare it with the entities and make a plan.
3. Check the rows the plan touches (`NULL`s, repeated values, rows that point nowhere, values that don't fit).
4. If any datasource has something that stops the plan (see [When they stop](./when_they_stop.md)), stop. Up to this point nothing was written, on any datasource.
5. Apply the plan of each datasource, one after the other.

The plan puts the statements in an order the database accepts. Each step has a phase, the number `--canyon-plan` shows:

| Phase | What |
| ---: | --- |
| 0 | create schemas |
| 1 | drop the foreign keys that are in the way |
| 2 | rename and move tables, rename columns |
| 3 | create tables |
| 4 | add columns |
| 5 | stop generating keys (autoincrement off) |
| 6 | drop primary keys and UNIQUE constraints |
| 7 | change types and nullability |
| 8 | add primary keys and UNIQUE constraints |
| 9 | autoincrement on, SQL Server rebuilds |
| 10 | drop columns |
| 11 | add foreign keys |

## One program at a time

When several copies of a program start at once, only one migrates a given database. Before applying, Canyon takes a lock on the database: an advisory lock on PostgreSQL, `sp_getapplock` on SQL Server, `GET_LOCK` on MySQL. The other copies wait. When they get the lock, they read the database again, find it up to date, and write nothing.

They wait [`lock_timeout_secs`](./settings.md#lock_timeout_secs) seconds, 60 by default. After that, the migrations fail and the program exits with code 1:

```text
Another migration is running on `main`, waited 60 s. Try again later or raise `lock_timeout_secs`.
```

When every datasource is already up to date, we take no lock, so copies that start together don't wait for each other. An app starts much more often than its entities change. If one datasource isn't up to date, we lock them all and plan again. Before the lock we only read the schema. The checks on your rows run once, under the lock.

Two datasources with migrations enabled can't point at the same database, because each one would wait for the other's lock. See [Rules for the datasource](./settings.md#rules-for-the-datasource).

## When a statement fails

A statement can still fail while applying, for example on a lock timeout inside the database, or on data that changed after the checks. What's left depends on the backend.

**PostgreSQL and SQL Server** run the plan of a datasource in one transaction. A failure rolls the whole plan back, and the database is as it was before the run:

```text
Migrations for datasource `main` failed at "add unique constraint to teams (name)": ....
  Statement: ALTER TABLE "teams" ADD CONSTRAINT "teams_name_ukey" UNIQUE ("name")
  `main` was rolled back.
```

If the rollback fails too, the last line says `The rollback failed too: check the database before the next run.`

**MySQL** can't run schema changes in a transaction, so each statement is committed on its own. The statements before the failing one stay applied, and the next run continues from there. The error lists what ran and what you may have to add back by hand. See [MySQL can stop halfway](./mysql.md#it-can-stop-halfway).

### When the COMMIT fails

On PostgreSQL and SQL Server, every statement can run and then the `COMMIT` fails, for example when the connection drops at that moment. Then we don't know if the database kept the changes or not:

```text
Migrations for datasource `main` ran, but committing them failed: .... The outcome is unknown: check the database and `canyon_migration_history` before the next run.
```

Look at the tables, or at the last rows of the history. Either way the next run reads the database as it is, and plans what's left.

### Several datasources

There's no transaction across databases. When a datasource fails, the ones applied before it keep their changes, and the ones after it aren't tried:

```text
Migrations for datasource `reports` failed at ...
  Already applied and kept (each database commits on its own): `main` (3 statements).
  `archive` was not attempted.
  The next run continues with the rest.
```

In all cases the program prints the error and exits with code 1.

## Canyon's own tables

Canyon keeps two tables in each database it migrates. Don't change them by hand.

### `canyon_schema_snapshot`

One row per run that wrote something. `model` has the entities as they were applied, as JSON. The next run uses the newest row to find [renames](./renames.md). The other columns are `id`, when (`created_at`), which run (`run_id`), which Canyon version wrote it (`canyon_version`), and the layout of `model` (`format_version`).

The first run always writes a row, even when the tables already match. After that, a run with nothing to change writes nothing.

When `format_version` is newer than the one this Canyon reads, the run stops. That happens when you go back to an older version of your program after a newer one migrated the database:

```text
Migrations for datasource `main` failed: the stored schema snapshot has format version 2, this Canyon reads version 1. It was written by another Canyon version. Run that version, or update Canyon. Nothing was applied.
```

### `canyon_migration_history`

One row per statement a run executed:

| Column | What it has |
| --- | --- |
| `id` | the row's number, in the order the statements ran |
| `run_id` | the run, the same for every statement of one start |
| `datasource` | the datasource's `name` from `canyon.toml` |
| `canyon_version` | the Canyon version that ran it |
| `started_at`, `duration_ms` | when it ran and how long it took |
| `op` | what the statement does, in words, such as `create table players` |
| `statement` | the SQL |
| `status` | `ok` or `failed` |
| `error` | for a failed statement, Canyon's message and the database's error code |

The error code is the SQLSTATE on PostgreSQL, and the error number on SQL Server and MySQL. We don't store the database's own error text, because it can quote values of your rows. It's in the error the program prints.

After a rollback on PostgreSQL or SQL Server, the history keeps only the row of the failed statement, and only if the history table existed before that run.

To see the last statements on PostgreSQL:

```sql
SELECT started_at, op, status, error
FROM canyon_migration_history
ORDER BY id DESC
LIMIT 20;
```
