# When they stop

Some changes aren't applied on their own. Canyon makes the plan of every datasource first, and when one of them has a problem, the migrations stop before any change, on every datasource. We print every problem at once, so you can fix them all before the next run. At startup the program exits with code 1 and the body of `main` doesn't run.

```text
Migrations for datasource `main` stopped: 2 conflicts, nothing was applied.

  1. Drop column players.nick would lose data.
     Run the app with `--canyon-interactive` to confirm it, or set `allow_destructive = true` for this datasource.

  2. players: new column `rating` is NOT NULL and the table has rows.
     Make the field an `Option`, or add the column as nullable, fill the rows by hand, then make it NOT NULL.
```

Each message says what to do on its second line. This page lists them all, grouped by what you have to change:

- [Changes you confirm](#changes-you-confirm): you only have to say yes.
- [The rows don't allow it](#the-rows-dont-allow-it): fix the data or the field.
- [The entities are wrong](#the-entities-are-wrong): fix the code.
- [Something in the database is in the way](#something-in-the-database-is-in-the-way): change the database by hand, or the code.
- [Errors that aren't a plan problem](#errors-that-arent-a-plan-problem): the configuration, the connection, a failed statement.

`--canyon-plan` shows the same problems without stopping anything, so it's the easy way to see them before a deploy.

## Changes you confirm

These changes are fine if you want them. Canyon only wants you to say so. Confirm them with [`--canyon-interactive`](./running.md#the-questions-of---canyon-interactive), or with a setting.

### A change that can lose data

Dropping a column, dropping a primary key, changing a column to another kind of type, and so on. The full list is in [`allow_destructive`](./settings.md#allow_destructive).

```text
  1. Drop column players.nick would lose data.
     Run the app with `--canyon-interactive` to confirm it, or set `allow_destructive = true` for this datasource.
```

### A big table that has to be copied

SQL Server rebuilds a table to turn autoincrement on or off, and MySQL copies a table to add back its foreign keys. Over [`rebuild_confirm_rows`](./settings.md#rebuild_confirm_rows) rows we ask first.

```text
  1. players: SQL Server has to rebuild the table (about 250000 rows) to change its identity column.
     Run the app with `--canyon-interactive` to confirm it, or raise `rebuild_confirm_rows`.
```

```text
  1. players: the plan drops foreign keys of the table and adds them back, and MySQL copies the table (about 250000 rows) to add them.
     Run the app with `--canyon-interactive` to confirm it, or raise `rebuild_confirm_rows`.
```

### A rename Canyon can't decide

A table that may have been renamed, or columns removed and added that could be renames. [Renames](./renames.md) explains when we can tell and when we ask.

```text
  1. table `player` may have been renamed: `gamer` could be its new name.
     Run the app with `--canyon-interactive` to choose, or do it in two runs.
```

```text
  1. players: column `age` (integer) was removed and `birth_date` (date) was added.
     Is it a rename? Run the app with `--canyon-interactive` to choose, or do it in two steps.
```

## The rows don't allow it

Before running anything, we check the rows the change touches. A failure in the middle of a run is worse than a stop before it, mainly on MySQL, where a failed run can't be rolled back. `allow_destructive` doesn't skip these checks, and `--canyon-interactive` can't answer them: fix the rows or the field.

### A new field that isn't an `Option`, on a table with rows

The new column is `NOT NULL`, and the rows that are already there have no value for it.

```text
  1. players: new column `rating` is NOT NULL and the table has rows.
     Make the field an `Option`, or add the column as nullable, fill the rows by hand, then make it NOT NULL.
```

For example, in two runs: first `rating: Option<i32>`, then fill the rows with an `UPDATE`, then `rating: i32`.

**An `Option` field that becomes required, while some rows have `NULL`.**

```text
  1. players: `nick` can't become NOT NULL, some rows have no value.
     Fill those rows by hand first, or keep the field an `Option`.
```

When the column has a type Canyon doesn't know, the message says Canyon can't write a value of that type:

```text
  1. players: `location` can't become NOT NULL, some rows have no value, and Canyon can't write a value of its type, point.
     Fill those rows by hand first.
```

### Values that don't fit a smaller type

A smaller integer (`i64` to `i32`) or a shorter `length`.

```text
  1. players: some values of `score` don't fit in integer.
     Keep the wider type, or fix those rows first.
```

```text
  1. players: some values of `name` are longer than 20 characters.
     Raise `length`, or shorten those rows first.
```

### A primary key or a UNIQUE on repeated values

For example a new `#[canyon_column(unique)]` on a column where two rows have the same value.

```text
  1. players: the new primary key (`code`) has repeated values.
     Fix those rows first.
```

```text
  1. teams: can't add UNIQUE (`name`): some rows share a value.
     Fix those rows first.
```

### A foreign key with rows that point nowhere

Some rows have a value that doesn't exist in the table the key points at.

```text
  1. players: some rows of (`team_id`) point to rows that don't exist in `teams`.
     Fix or delete those rows first.
```

### MySQL: a `0` in a key that becomes autoincrement

MySQL would give those rows a new number, unless the connection's `sql_mode` has `NO_AUTO_VALUE_ON_ZERO`.

```text
  1. players: some rows have 0 in `id`, and MySQL gives them a new number when the column becomes AUTO_INCREMENT (or stops halfway if that number is taken).
     Change those values by hand first.
```

### MySQL: a column default the new type can't hold

See [MySQL and column defaults](./mysql.md#column-defaults).

## The entities are wrong

These come from the code, so the fix is in the code. Most of them are checked when the crate compiles, and these are the ones we can only find when we see the database, or all the entities together.

### Two entities on the same table, or a bad name

Nothing is read from the database when the entities themselves don't make sense:

```text
The entities have 1 problem, nothing was applied:
  1. table `players` is declared by more than one entity: app::Player, app::legacy::Player. Give each its own `table_name`.
```

### Two names that only differ in case

Some databases take them as the same name, so we stop on every database, to keep the entities portable. More in [Upper and lower case](./tables_and_columns.md#upper-and-lower-case).

```text
  1. tables `Player` and `player` only differ in case.
     SQL Server and MySQL on Windows/macOS treat them as one table. Rename one of them.
```

A `schema` that only differs in case from the default schema stops too:

```text
  1. schema `DBO` only differs in case from the default schema `dbo`.
     Write it as `dbo`, or leave `schema` out.
```

### A foreign key that points at the wrong thing

It has to point at a primary key or a UNIQUE column, and the field must have the same type as the column it points at. See [Foreign keys](./keys.md#foreign-keys).

```text
  1. players: `team_id` is `integer` (Rust `i32`), but the column it references, `teams.id`, is `bigint` (Rust `i64`).
     Change `team_id` to `i64`.
```

```text
  1. players: the foreign key (`team_name`) must reference the primary key of `teams`, a column marked `#[canyon_column(unique)]`, or columns with a UNIQUE constraint in the database.
     Point it at the key column(s), or mark the target field `#[canyon_column(unique)]`.
```

### Two keys that get the same name

Canyon names the keys after the table and the columns, and two of them can end up with the same name in one schema. See [Constraint names](./keys.md#constraint-names).

```text
  1. foreign keys on `match_team` and `match` both get the name `match_team_id_fkey`.
     SQL Server and MySQL need it unique in the schema. Rename one of the tables or columns.
```

### A row or a key too big for the database

The limits of the backends you enabled. See [Limits](./tables_and_columns.md#limits).

```text
  1. players: a row can take 70000 bytes, MySQL's limit is 65535.
     Lower some `length` values, or use `String` without `length` for long text.
```

## Something in the database is in the way

The database has something the plan can't go through: a table on the name we want, a key from a table Canyon doesn't manage, a generated column. Change it by hand, or change the code so the plan doesn't need it.

### Tables that swap names

Two structs take each other's `table_name`. See [Two structs that swap their table names](./renames.md#two-structs-that-swap-their-table-names).

```text
  1. tables `a`, `b` swap names. Canyon can't do that in one run.
     Rename one of them to a temporary name first.
```

### The new name of a rename is taken

A table (or a column) with the new name is already in the database, for example one you made by hand.

```text
  1. table `player` should be renamed to `players`, but `players` already exists in the database.
     Drop or rename `players` by hand first.
```

```text
  1. players: column `nick` should be renamed to `alias`, but `alias` already exists in the database.
     Drop or rename `alias` by hand first.
```

### A key that another table still needs

The plan drops a primary key or a UNIQUE, but a foreign key of a table Canyon doesn't manage points at it. See [Keys another table still needs](./keys.md#keys-another-table-still-needs).

```text
  1. teams: the primary key on (`id`) would be dropped or moved, but a foreign key of `reports.summary` references it.
     Drop that foreign key by hand first, or keep a key on those columns.
```

```text
  1. teams: the UNIQUE constraint on (`name`) would be dropped, but a foreign key of `reports.summary` references it.
     Drop that foreign key by hand first, or keep the UNIQUE.
```

### A foreign key Canyon can't add back

To change a table, the plan sometimes drops a foreign key and adds it back after. When the key has options Canyon doesn't write (like `ON DELETE CASCADE`), when Canyon has no right to alter its table, or when its column would no longer match, we stop. See [Keys Canyon doesn't manage](./keys.md#keys-canyon-doesnt-manage).

```text
  1. summary: the plan has to drop the foreign key `summary_team_fkey` and add it back, but it has options Canyon doesn't write back (ON DELETE CASCADE).
     Drop that foreign key by hand before the run and add it back after, or keep what it uses as it is.
```

### A key name that's taken, with every number after it

See [Constraint names](./keys.md#constraint-names).

### Generated (computed) columns

Canyon never changes a column the database computes from other columns. If the field doesn't match it, or the plan changes or drops a column a generated column may use, we stop. See [Generated columns](./tables_and_columns.md#generated-columns).

```text
  1. players: `full_name` is computed from other columns, and "change type of players.full_name to text(100)" would rewrite it.
     Canyon doesn't change generated columns: change it by hand, or make the field match the database.
```

```text
  1. players: `first_name` changes type, and the table has generated columns (`full_name`) that may use it.
     The database refuses that change: drop or change those columns by hand first.
```

```text
  1. players: `first_name` would be dropped, and the table has generated columns (`full_name`) that may use it.
     Drop or change those columns by hand first.
```

### On MySQL

A foreign key the login can't see, a key on the left part of a longer key, and a default MySQL 8.0.16 doesn't show. See the [MySQL page](./mysql.md).

### On SQL Server

A rebuild that would lose a key or the real values of a masked column. See [SQL Server rebuilds](./sql_server.md#rebuilds).

## Errors that aren't a plan problem

These aren't conflicts of the plan. The program prints the error and exits with code 1.

### Canyon can't start

A bad `canyon.toml`, or a database it can't reach. [Settings](./settings.md#mistakes-in-the-settings) has the messages for the migration settings.

```text
Canyon couldn't start: failed to deserialize Canyon configuration: TOML parse error at line 15, column 1: unknown field `alow_destructive`, expected one of `enabled`, `at_startup`, `allow_destructive`, `allow_inferred_renames`, `inferred_rename_threshold`, `rebuild_confirm_rows`, `lock_timeout_secs`.
```

### A datasource Canyon can't use

A name that's too long, or two datasources on the same database. See [Rules for the datasource](./settings.md#rules-for-the-datasource).

### No entities

The crate with `#[canyon_sql::main]` has no `#[canyon_entity]`:

```text
Migrations for datasource `main` stopped: no entities to migrate. Add `#[canyon_entity]` structs to the crate with `#[canyon_sql::main]` (entities of other crates aren't migrated), or set `migrations = 'disabled'` for this datasource. Nothing was read or written.
```

### Another migration holds the lock

See [`lock_timeout_secs`](./settings.md#lock_timeout_secs).

```text
Another migration is running on `main`, waited 60 s. Try again later or raise `lock_timeout_secs`.
```

### The database can't be read

The login can't read the schema, or the connection dropped. Nothing was applied.

### A snapshot from another Canyon version

Canyon keeps the entities of the last run in [`canyon_schema_snapshot`](./safety.md#canyon_schema_snapshot). When a newer Canyon wrote it, in a layout this version doesn't know, we stop instead of guessing:

```text
Migrations for datasource `main` failed: the stored schema snapshot has format version 2, this Canyon reads version 1. It was written by another Canyon version. Run that version, or update Canyon. Nothing was applied.
```

This happens when you go back to an older version of your program after a newer one migrated the database.

### A statement fails while applying

What's left in the database depends on the backend. See [When a statement fails](./safety.md#when-a-statement-fails).

### The COMMIT fails

Every statement ran, but the database didn't confirm the commit, so we don't know if it kept them. See [When the COMMIT fails](./safety.md#when-the-commit-fails).

### A bug in Canyon

If you see this one, please report it with the message:

```text
  1. Canyon couldn't plan this change, this is a bug: ....
     Please report it with this message.
```
