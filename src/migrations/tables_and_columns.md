# Tables and columns

The migrations change what your entities declare. Anything else in the database stays as you made it, except where these pages say otherwise.

## What Canyon creates and changes

| In the database | Comes from |
| --- | --- |
| A table | a `#[canyon_entity]` struct, with `table_name` and `schema` |
| Its columns: name, type, `NULL` or `NOT NULL` | the fields. An `Option<T>` field accepts `NULL` |
| The primary key, and its autoincrement (identity) | `#[primary_key]`, see [Keys](./keys.md#primary-keys) |
| A foreign key | `#[foreign_key(references = Team::id)]`, see [Keys](./keys.md#foreign-keys) |
| A UNIQUE constraint on one column | `#[canyon_column(unique)]`, see [Keys](./keys.md#unique) |
| A schema | `schema = "..."` on the entity, see [Schemas](#schemas) |

A new field is a new column. A field that disappears is a column to drop. That loses data, so it stops the migrations unless [`allow_destructive = true`](./settings.md#allow_destructive). A renamed field is a renamed column, see [Renames](./renames.md).

## Column types

Each field type has one column type per backend:

| Rust | PostgreSQL | SQL Server | MySQL |
| --- | --- | --- | --- |
| `bool` | `boolean` | `bit` | `tinyint(1)` |
| `i16` | `smallint` | `smallint` | `smallint` |
| `i32` | `integer` | `int` | `int` |
| `i64` | `bigint` | `bigint` | `bigint` |
| `String` | `text` | `nvarchar(max)` | `longtext` |
| `String` with `length = n` | `varchar(n)` | `nvarchar(n)` | `varchar(n)` |
| `NaiveDate` | `date` | `date` | `date` |
| `NaiveTime` | `time(p)` | `time(p)` | `time(p)` |
| `NaiveDateTime` | `timestamp(p)` | `datetime2(p)` | `datetime(p)` |

`Option<T>` gets the column of `T` that accepts `NULL`. Any other field type is a compile error with the `migrations` feature. There's no unsigned integer column, so use the next wider signed type for `u8`, `u16` and `u32`. `u64` has none.

`length` and `precision` go in `#[canyon_column(...)]`:

```rust
use canyon_sql::date_time::NaiveDateTime;
use canyon_sql::macros::{canyon_entity, CanyonMapper, Crud, Fields};

#[derive(Debug, Fields, Crud, CanyonMapper)]
#[canyon_entity(table_name = "matches")]
pub struct Match {
    #[primary_key]
    pub id: i64,
    #[canyon_column(length = 40)]
    pub venue: String,
    #[canyon_column(precision = 0)]
    pub starts_at: NaiveDateTime,
    pub notes: Option<String>,
}
```

On PostgreSQL this is `venue varchar(40) NOT NULL`, `starts_at timestamp(0) NOT NULL` and `notes text NULL`.

- `length = n` is the maximum length of a `String`. On PostgreSQL and MySQL it counts characters. SQL Server's `nvarchar(n)` counts UTF-16 units, so a character outside the Basic Multilingual Plane, like most emoji, takes two.
- `precision = p` is the number of fractional-second digits of a `NaiveTime` or `NaiveDateTime`. The default is 6, the most PostgreSQL and MySQL store, so a value reads back the same on every backend. SQL Server stores up to 7.

## When a column already fits

We don't change a column that already works for the field. This is the case on a database made by hand or by an older Canyon. It only applies while the field's type is the same as on the last run, or when there's no run of this version yet.

- **Integers must be the exact type.** The PostgreSQL driver can't write, and the SQL Server driver can't read, an integer of another width. An `i32` field on a `bigint` column fails at run time, so we change the column. MySQL could convert, but we use the same rule on every backend so the plan is the same too.
- **Text can be longer.** A `varchar(200)` column, or one without a limit, is kept for `length = 100`. A shorter column is widened.
- **Times can be more precise.** A column with more fractional digits than `precision` is kept. Fewer is changed, unless the field uses the default 6. Then the column is kept with a warning.

A column wider than the field is kept, and the summary has a note:

```text
  info: players.name is text(200), the field needs text(100). It works; run the app with `--canyon-interactive` to tighten it.
```

[`--canyon-interactive`](./running.md#the-questions-of---canyon-interactive) asks if you want to tighten it to the field's type:

```text
main / players.name is text(200), the field needs text(100). Tighten it? [y/N, a to abort]
```

With yes, we change the column, after checking that every value fits. With no, we remember it and don't ask again until you change the field.

A column smaller than the field is kept too, but with a warning. For example a field without `length` on a `varchar(50)` column:

```text
  warning: players.name is text(50), smaller than text for the field. Values that don't fit will fail on insert.
```

Give the field a `length` that matches, or change the field type so the plan widens the column.

When you change a field's type in the code (a smaller `length`, a lower `precision`), we apply the new type, even when the old column would fit. What you change in the code wins.

Any other column is changed to the field's type:

- A smaller integer or a shorter text is checked against the data first. If every value fits, we apply it. If one doesn't, the migrations stop, even with `allow_destructive = true`.
- Other changes that can't keep every value (another kind of type, a lower `precision`, a type Canyon doesn't know) stop unless `allow_destructive = true`.

## Generated columns

A generated (computed) column is one the database calculates from other columns, like `full_name GENERATED ALWAYS AS (first_name || ' ' || last_name)`. Canyon doesn't create them, but your table can have one you made by hand. We never change a generated column, and we don't know which columns it uses, so some changes on its table stop:

| The plan wants to | PostgreSQL | SQL Server | MySQL |
| --- | --- | --- | --- |
| change the type or the `NULL` of the generated column | applied | stops | stops |
| change the type of another column of that table | stops | stops | applied |
| drop another column of that table | stops | stops | stops |

On SQL Server, a [rebuild](./sql_server.md#rebuilds) of a table with a generated column stops too.

```text
  1. players: `full_name` is computed from other columns, and "change type of players.full_name to text(100)" would rewrite it.
     Canyon doesn't change generated columns: change it by hand, or make the field match the database.
```

To avoid the stop, make the field match the column as it is in the database, or make the change by hand.

## Schemas

With `schema`, the table goes in that schema:

```rust
#[derive(Debug, Fields, Crud, CanyonMapper)]
#[canyon_entity(table_name = "players", schema = "league")]
pub struct Player {
    #[primary_key]
    pub id: i64,
    pub name: String,
}
```

- We create the schema if it's missing. We never drop one.
- On MySQL a schema is a database, so we create it with `CREATE DATABASE IF NOT EXISTS`.
- Without `schema`, the table goes in the login's default schema. That's usually `public` on PostgreSQL and `dbo` on SQL Server, and the datasource's `db_name` on MySQL.

Changing `schema` moves the table to the new schema, with its rows. For example, from `schema = "league"` to `schema = "archive"`, `--canyon-plan` shows:

```text
Plan for datasource `main` (nothing is applied):

  phase 0  create schema archive
           CREATE SCHEMA IF NOT EXISTS "archive"
  phase 2  move table league.players to schema archive
           ALTER TABLE "league"."players" SET SCHEMA "archive"
```

SQL Server drops the permissions of a table it moves, see [SQL Server grants](./sql_server.md#grants). MySQL leaves them on the old name, see [MySQL grants](./mysql.md#grants).

## Upper and lower case

Some databases take `Player` and `player` as one name, others as two. We read the database's rule on each run and plan with it:

| Database | Table and schema names | Column names |
| --- | --- | --- |
| PostgreSQL | two names (Canyon quotes every name) | two names |
| SQL Server | the database's collation: `_CI_` (the default, `SQL_Latin1_General_CP1_CI_AS`) one name; `_CS_`, `_BIN` or `_BIN2` two names. A contained database always one name | same as tables |
| MySQL | `lower_case_table_names`: `0` (Linux) two names; `1` (Windows) one name, stored in lower case; `2` (macOS) one name, stored as written | always one name |

Where the database takes them as one name, a name that only changes case is the same table or column, and the plan has nothing to do. Say an entity had `table_name = "player"` and now has `table_name = "Player"`:

- PostgreSQL, SQL Server with a `_CS_` collation, MySQL with `0`: we rename the table to `Player`.
- SQL Server with a `_CI_` collation, MySQL with `1` or `2`: nothing changes, the table keeps the name it has in the database.

The same goes for a new entity named `Player` on MySQL with `1`. The table is created, MySQL stores it as `player`, and the next run finds it and plans nothing.

Two entities whose table names only differ in case, or two fields whose column names do, stop the migrations on every database, before any change. On PostgreSQL they would work, but the same entities would break on the other databases:

```text
  1. tables `Player` and `player` only differ in case.
     SQL Server and MySQL on Windows/macOS treat them as one table. Rename one of them.
  2. columns `name` and `Name` of `player` only differ in case.
     MySQL, and SQL Server with its default collation, treat them as one column. Rename one of them.
```

## What Canyon leaves alone

We never change or drop these, except in a SQL Server [rebuild](./sql_server.md#rebuilds) or when we drop a column they use:

- column defaults (MySQL has one exception, see [MySQL and column defaults](./mysql.md#column-defaults));
- indexes;
- UNIQUE constraints we didn't make, including those on more than one column (see [UNIQUE](./keys.md#unique));
- `CHECK` constraints, triggers, comments and views.

When we drop a column (`allow_destructive = true`), PostgreSQL and MySQL drop the indexes and `CHECK` constraints on it with the column. On SQL Server the drop fails while one exists, and the run is rolled back. Drop them by hand first.

Tables without an entity are left alone too, see [Tables without an entity](./renames.md#tables-without-an-entity).

## Limits

We check these when the crate compiles. We take the smallest limit among the backends you enabled, so a PostgreSQL-only project doesn't carry SQL Server's limits, and adding `mssql` brings them.

| Limit | PostgreSQL | SQL Server | MySQL |
| --- | ---: | ---: | ---: |
| `length` | 10485760 | 4000 | 16383 |
| `length` of a `String` primary key, foreign key, or `unique` field | no other limit | 450 | 768 |
| `precision` | 6 | 7 | 6 |

Where the numbers come from:

- `length`: PostgreSQL's `varchar` maximum. SQL Server's `nvarchar(n)` goes to 4000, above that it's `nvarchar(max)`. MySQL's row limit is 65535 bytes, and a `utf8mb4` character can take 4.
- Keys: an index entry holds 900 bytes on SQL Server (2 per character) and 3072 on MySQL (4 per character).
- `precision`: what each database stores.

With SQL Server or MySQL enabled, a `String` primary key, foreign key, or `unique` field needs `length`, because those databases can't index an unlimited text column. We use the same limit for every text key, `unique` included.

A whole row can be too big too. On MySQL the `length` of every text column of a table adds up, and the migrations stop when a row could go over 65535 bytes:

```text
  1. players: a row can take 70000 bytes, MySQL's limit is 65535.
     Lower some `length` values, or use `String` without `length` for long text.
```

A key of more than one column made in the database, such as a UNIQUE over two columns, can also be too long. The limit is 3072 bytes on MySQL. On SQL Server it's 900 for a primary key and 1700 for a UNIQUE. We find it when we plan, and the migrations stop before anything runs.
