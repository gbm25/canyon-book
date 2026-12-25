# Limitations

What the migrations can't do today, and what to do instead. Most of them are explained in detail on another page, so this one is the short list with the links.

## One program migrates a database

We keep one snapshot per database, with the entities of the last run. When two programs with different entities migrate the same database, each one sees the other's tables as tables that lost their struct (see [Renames](./renames.md#tables-without-an-entity)).

Let one program run the migrations of a database, with every entity in it, and set `migrations = "disabled"` on that datasource in the others:

```toml
# canyon.toml of the second program
[canyon_sql.datasources.properties]
host = "db.example.com"
db_name = "app"
migrations = "disabled"
```

If two programs do share a database, keep `allow_inferred_renames` off. With it on, one program can take a table of the other that shares its columns, and the other takes it back on its next start.

## Only the entities of the crate with `main`

At startup we migrate the `#[canyon_entity]` structs of the crate that has `#[canyon_sql::main]`. Entities of other crates (a library of models, for example) aren't migrated, and we print a warning for each one:

```text
warning: `models::Invoice` has `#[canyon_entity]` but isn't migrated: only the entities of the crate with `#[canyon_sql::main]` are
```

Keep the entities of a database in the crate of the program that migrates it.

## One primary key field

An entity has at most one `#[primary_key]` field. Primary keys and foreign keys of more than one column aren't supported, and `#[canyon_column(unique)]` is on one column. A UNIQUE over several columns made by hand is kept, see [UNIQUE](./keys.md#unique). More in [Primary keys](../canyon_entities.md#primary-keys).

## The field types

Only `bool`, `i16`, `i32`, `i64`, `String`, `NaiveDate`, `NaiveTime`, `NaiveDateTime`, and `Option` of them. Unsigned integers, floats, decimals and times with a time zone aren't supported. See [Column types](./tables_and_columns.md#column-types).

## What Canyon doesn't create

Column defaults, indexes, `CHECK` constraints, triggers, comments and views. We leave the ones you made alone, but a SQL Server rebuild loses most of them. See [What Canyon leaves alone](./tables_and_columns.md#what-canyon-leaves-alone) and [SQL Server rebuilds](./sql_server.md#rebuilds).

## No undo

There's no "migrate down". A run that went through stays. To go back, change the entities back and run again, and the plan makes the database match them. Some of those changes can lose data, so they need [`allow_destructive`](./settings.md#allow_destructive) or a confirmation.

## MySQL can stop halfway

MySQL can't run schema changes in a transaction, so a failed run keeps what ran. See [It can stop halfway](./mysql.md#it-can-stop-halfway).

## Renames Canyon can't follow

Two structs that swap names, a struct moved and renamed in the same run, or a new struct on a name another one gives up. Each one stops and tells you what to do. See [Renames](./renames.md).

## Foreign keys the login can't see

On SQL Server and MySQL, we only see the foreign keys on tables our login has a right on. A key we can't see can make a run fail. Give the login `SELECT` on those tables. See [Keys Canyon doesn't manage](./keys.md#keys-canyon-doesnt-manage) and, for MySQL, [Foreign keys the login can't see](./mysql.md#foreign-keys-the-login-cant-see).

## Long constraint names

Names longer than 63 characters are cut, with a hash at the end. When such a name is taken, we only try nine numbered names. See [Long names](./keys.md#long-names).

## Generated columns

We never change a column the database computes, and some changes on its table stop. See [Generated columns](./tables_and_columns.md#generated-columns).
