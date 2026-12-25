# Upgrading from older versions

Up to 0.5, Canyon's migrations ran when the crate was built. Now they're a different engine that runs when the program starts. This page lists what you have to change in your code, and what the first run does on a database an older Canyon created.

## What changes in your code

The full list is in the [CHANGELOG](https://github.com/gbm25/Canyon-SQL/blob/develop/CHANGELOG.md). These are the ones you'll most likely hit.

Always, with or without `migrations`:

- An entity has at most one `#[primary_key]`. Two of them used to compile, and CRUD used the first. Now it's a compile error.
- When a field has `#[primary_key]`, `#[foreign_key]` or `#[canyon_column]`, write `#[derive(...)]` above `#[canyon_entity]`. The other order is an error.
- `table_name` or `schema` written twice in `#[canyon_entity]` is an error.
- `#[canyon_sql::main]` no longer panics. When Canyon can't start, it prints the error and exits with code 1.
- `ColumnType` is now the field-type trait (`canyon_sql::core::ColumnType`). The driver's type of a result column was `canyon_core::column::ColumnType`, and now it's `canyon_core::column::NativeColumnType`. The old name still works but is deprecated, and `use ...::ColumnType::*` needs the new name.

With the `migrations` feature:

- Building no longer needs a database. The migrations run against the real database when the program starts, through `#[canyon_sql::main]`.
- Every field needs a supported type: `bool`, `i16`, `i32`, `i64`, `String`, `NaiveDate`, `NaiveTime`, `NaiveDateTime`, and `Option` of them. Use `i64` instead of an unsigned integer.
- An autoincrement primary key is an integer. A `String` key needs `#[primary_key(autoincremental = false)]`. A primary key can't be an `Option`.
- A `String` primary key, foreign key or `unique` field needs `#[canyon_column(length = n)]` when SQL Server or MySQL is enabled.
- A foreign key's `references` must point at the other entity's primary key, at a field with `#[canyon_column(unique)]`, or at a column with a UNIQUE constraint in the database. The other struct must be a `#[canyon_entity]`.
- `table_name` and `schema` must be valid names. A generic struct can't be an entity unless it has `#[canyon_crud(maps_to = ...)]`.
- More than one `#[canyon_entity]` per file is fine now. Two entities can't share a table.

`migrations = "enabled"` in `canyon.toml` keeps working. The new settings are in [Settings](./settings.md).

## The first run on an older database

We read the database as it is and compare it with your entities, like on any other run. Most columns an older Canyon created already fit (see [When a column already fits](./tables_and_columns.md#when-a-column-already-fits)), so the first run only changes what doesn't:

- **`i16` columns.** Older versions created `integer` on PostgreSQL and `INT` on SQL Server for an `i16` field. The drivers can't read or write an `i16` from those, so we change them to `smallint`. If a stored value doesn't fit a `smallint`, the migrations stop before any change. Fix the value or the field type first.
- **PostgreSQL `serial` keys.** A key with a `nextval(...)` default becomes a real identity. See [PostgreSQL `serial` columns](./keys.md#postgresql-serial-columns).
- **SQL Server keys.** The old engine didn't create primary keys, autoincrement or foreign keys on SQL Server. The first run adds them. Adding autoincrement [rebuilds the table](./sql_server.md#rebuilds), so a table with more rows than `rebuild_confirm_rows` stops the migrations. Confirm it with [`--canyon-interactive`](./running.md#the-questions-of---canyon-interactive), or raise the setting for that run.
- **SQL Server times.** The old `time` and `datetime2` columns have precision 7. They hold every value of the default precision 6, so we keep them. New columns get 6.
- **SQL Server text defaults.** The old engine gave text columns a `DEFAULT ''`. Canyon leaves defaults alone, so they stay.
- **`canyon_memory`.** We read the old engine's table on the first run, and leave it as it is. After that, Canyon uses `canyon_schema_snapshot`.

The old engine never migrated MySQL (it had a `todo!()` there), so there's nothing from it on MySQL.

### Renames on the first run

There's no snapshot yet, so we only know the struct of the tables `canyon_memory` lists. Only those tables can be renamed on the first run. If you changed a `table_name` since the last build with the old engine, and that table isn't in `canyon_memory`, the first run creates a new, empty table and leaves the old one as it is. More in [The first run on an older database](./renames.md#the-first-run-on-an-older-database).

So the safe way is: make the first run with the same `table_name`s the old engine had, then rename in the next runs.

> **Try it on a copy first.** Run the new version once against a copy of the production database, then read `canyon_migration_history` to see what it did. A conflict on the first run stops before any change, so the copy also tells you what to fix in the entities. `--canyon-plan` shows the plan without changing anything, also on the real database.
