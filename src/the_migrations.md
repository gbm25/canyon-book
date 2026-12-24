# Migrations

With the `migrations` feature, Canyon keeps your database tables in line with your entities. You don't write migration files: Canyon compares the `#[canyon_entity]` structs with the database and applies the difference. That covers tables, columns, types, primary keys, foreign keys, `unique` columns and schemas. It also finds renamed tables and columns, without annotations.

By default this happens every time the program starts, for each datasource with migrations enabled. That's the `at_startup` setting, `true` by default. With `at_startup = false` the program starts without migrating, and you run them when you want with the [`--canyon-*` flags](./migrations/running.md#run-them-on-demand).

## Turn them on

You need three things:

1. The `migrations` Cargo feature, next to your backend: `features = ["postgres", "migrations"]`.
2. `migrations = "enabled"` in the datasource's properties.
3. `#[canyon_sql::main]` on `main`. The migrations run there, before the body.

This is the datasource from [Configure datasources](./getting_started/the_configuration_file.md), with migrations on:

```toml
[canyon_sql]

[[canyon_sql.datasources]]
name = "main"

[canyon_sql.datasources.auth]
postgresql = { basic = { username = "postgres", password = "postgres" } }

[canyon_sql.datasources.properties]
host = "localhost"
port = 5432
db_name = "app"
migrations = "enabled"
```

And these are the models from [Relationships](./crud_mapping/foreign_keys.md), with a `main`:

```rust
use canyon_sql::crud::Read;
use canyon_sql::macros::{canyon_entity, CanyonMapper, Crud, Fields};

#[derive(Debug, Fields, Crud, CanyonMapper)]
#[canyon_entity(table_name = "teams")]
pub struct Team {
    #[primary_key]
    pub id: i64,
    #[canyon_column(length = 100, unique)]
    pub name: String,
}

#[derive(Debug, Fields, Crud, CanyonMapper)]
#[canyon_entity(table_name = "players")]
pub struct Player {
    #[primary_key]
    pub id: i64,
    #[foreign_key(references = Team::id)]
    pub team_id: i64,
    pub name: String,
}

#[canyon_sql::main]
fn main() {
    let teams = Team::find_all().await.unwrap();
    println!("{} teams", teams.len());
}
```

The first time the program starts, Canyon creates `teams` and `players`, with the foreign key and the UNIQUE constraint on `teams.name`. On the next starts, it changes them if the structs changed. If nothing changed, it writes nothing.

> **Only `#[canyon_sql::main]` runs them.** A `#[tokio::main]` with `Canyon::init()` opens the pools but doesn't migrate. `#[canyon_tokio_test]` doesn't migrate either, so a test never changes the schema of the database it connects to.

When a start changed something, it prints one line per datasource to stderr:

```text
Migrations for datasource `main`: 8 statements applied in 41 ms (run 18f3a2c1-9b2e4d10).
```

When everything is up to date, it prints nothing. [Running them](./migrations/running.md) explains the summary, the warnings and the notes.

## Which entities and datasources

- Canyon migrates every datasource with migrations enabled and `at_startup` (the default), one after the other, to the same entities.
- The entities are the `#[canyon_entity]` structs of the crate that has `main`. A struct without `#[canyon_entity]` isn't migrated, and a [repository adapter](./repository_adapters.md) with `#[canyon_crud(maps_to = ...)]` isn't either.
- Entities of other crates (a library of models, for example) aren't migrated at startup. Canyon prints a warning for each one:

  ```text
  warning: `models::Invoice` has `#[canyon_entity]` but isn't migrated: only the entities of the crate with `#[canyon_sql::main]` are
  ```

- If the crate of `main` has no `#[canyon_entity]`, the migrations stop:

  ```text
  Migrations for datasource `main` stopped: no entities to migrate. Add `#[canyon_entity]` structs to the crate with `#[canyon_sql::main]` (entities of other crates aren't migrated), or set `migrations = 'disabled'` for this datasource. Nothing was read or written.
  ```

  If that program shouldn't migrate, set `migrations = "disabled"` on that datasource. With only `at_startup = false`, the `--canyon-*` flags still stop on it. See [Settings](./migrations/settings.md).

## When they stop

Some changes aren't applied on their own: a change that can lose data, a big table to copy, a rename Canyon can't decide, or rows that don't allow the change. When the plan has one, the migrations stop before any change, on every datasource. Canyon prints every reason at once, and the program exits with code 1 before the body of `main`:

```text
Migrations for datasource `main` stopped: 2 conflicts, nothing was applied.

  1. Drop column players.nick would lose data.
     Run the app with `--canyon-interactive` to confirm it, or set `allow_destructive = true` for this datasource.

  2. players: new column `rating` is NOT NULL and the table has rows.
     Make the field an `Option`, or add the column as nullable, fill the rows by hand, then make it NOT NULL.
```

Each message says what to do. [When they stop](./migrations/when_they_stop.md) lists every one of them.

## Run them on demand

You can run the migrations without starting your program, with a flag:

```sh
cargo run -- --canyon-plan          # see what would change
cargo run -- --canyon-run           # apply it
cargo run -- --canyon-interactive   # answer the open questions, then apply
```

[Running them](./migrations/running.md#run-them-on-demand) explains the flags, the questions and the exit codes.

## The first run

On the first run against a database, Canyon creates two tables of its own there: `canyon_schema_snapshot` and `canyon_migration_history`. It writes the snapshot even when your tables already match the entities, so the first run always writes something. [Safety](./migrations/safety.md#canyons-own-tables) explains both tables.

A database made by hand or by an older Canyon works too. Canyon compares what's there with the entities, like on any other run. Read [Upgrading from older versions](./migrations/upgrading.md) before you point a new version at it.

## In this chapter

- [Settings](./migrations/settings.md): every setting of a datasource, with an example.
- [Running them](./migrations/running.md): at startup, the flags, the questions, what a run prints.
- [When they stop](./migrations/when_they_stop.md): every reason, and what to do.
- [Tables and columns](./migrations/tables_and_columns.md): column types, columns that already fit, schemas, upper and lower case, limits.
- [Keys](./migrations/keys.md): primary keys, foreign keys, UNIQUE, constraint names, keys you made by hand.
- [Renames](./migrations/renames.md): how Canyon finds renamed tables and columns, and when it asks.
- [Safety](./migrations/safety.md): the plan, the lock, a failed statement, Canyon's own tables.
- [MySQL](./migrations/mysql.md) and [SQL Server](./migrations/sql_server.md): what's different on each.
- [Upgrading from older versions](./migrations/upgrading.md): what changes in your code, and the first run on an old database.
- [Limitations](./migrations/limitations.md): what Canyon can't do today.
