# Settings

Each datasource in `canyon.toml` has its own migration settings. One datasource can migrate and another one not, or two datasources can migrate with different rules.

## The short form

If the defaults are fine for you, add one line to the datasource's properties, `migrations = "enabled"`:

```toml
[canyon_sql.datasources.properties]
host = "localhost"
db_name = "app"
migrations = "enabled"
```

`migrations = "disabled"` turns them off. A datasource without `migrations` doesn't migrate either.

## The table form

To change a setting, write `migrations` as a table. Only `enabled` is required, the rest take their default when they're missing. This is the same as the short form, with every key written out:

```toml
[canyon_sql.datasources.properties.migrations]
enabled = true
at_startup = true
allow_destructive = false
allow_inferred_renames = false
inferred_rename_threshold = 50
rebuild_confirm_rows = 100000
lock_timeout_secs = 60
```

| Key | Default | Short version |
| --- | --- | --- |
| [`enabled`](#enabled) | required | Migrate this datasource or not. |
| [`at_startup`](#at_startup) | `true` | Migrate when the program starts. |
| [`allow_destructive`](#allow_destructive) | `false` | Apply changes that can lose data. |
| [`allow_inferred_renames`](#allow_inferred_renames) | `false` | Apply a table rename Canyon guessed. |
| [`inferred_rename_threshold`](#inferred_rename_threshold) | `50` | How many columns a guess needs, in percent. |
| [`rebuild_confirm_rows`](#rebuild_confirm_rows) | `100000` | Ask before copying a table bigger than this. |
| [`lock_timeout_secs`](#lock_timeout_secs) | `60` | How long to wait for another migration. |

### `enabled`

`true` migrates this datasource, `false` doesn't. It's the only key you have to write.

```toml
[canyon_sql.datasources.properties.migrations]
enabled = false
allow_destructive = true
```

Here nothing migrates. The other keys are read, but they don't do anything until `enabled = true`.

### `at_startup`

With `true`, `#[canyon_sql::main]` migrates this datasource every time the program starts, before the body of `main`.

With `false`, the program starts without migrating it. You run the migrations yourself with the [`--canyon-*` flags](../the_migrations.md#run-them-on-demand), which migrate every enabled datasource, with `at_startup` or not:

```toml
[canyon_sql.datasources.properties.migrations]
enabled = true
at_startup = false
```

```sh
cargo run -- --canyon-plan   # see what would change
cargo run -- --canyon-run    # apply it
```

This is useful when you want to decide when the schema changes, or test the migrations on demand. For example in preproduction or production, where you run the migrations as a step of the deploy and not on every start.

The datasource is still checked at startup. We check its name, and that it doesn't share the database with another datasource ([Rules for the datasource](#rules-for-the-datasource)). A mistake there stops the program even with `at_startup = false`. If a program should never migrate a datasource, use `enabled = false`.

### `allow_destructive`

Some changes can lose data. With `false` they stop the migrations before anything is applied:

- dropping a column, because a field was removed;
- dropping a primary key, because the `#[primary_key]` was removed;
- changing a column to another kind of type, like `text` to `integer`;
- a lower precision on a `time` or `timestamp` column;
- changing a column whose type Canyon doesn't know, because we can't tell if the values fit.

For example, removing the `nick` field from `Player`:

```text
Migrations for datasource `main` stopped: 1 conflict, nothing was applied.

  1. Drop column players.nick would lose data.
     Run the app with `--canyon-interactive` to confirm it, or set `allow_destructive = true` for this datasource.
```

With `true` these changes are applied without asking:

```toml
[canyon_sql.datasources.properties.migrations]
enabled = true
allow_destructive = true
```

If you don't want to turn it on for everything, keep it `false` and confirm each change with `--canyon-interactive`.

A smaller integer or a shorter `length` is not on that list. Those changes are checked against the rows instead: if every value fits, we apply them, and if some value doesn't fit, they stop. `allow_destructive = true` doesn't change that, because we would be cutting your data, not just dropping something you removed:

```text
  1. players: some values of `name` are longer than 20 characters.
     Raise `length`, or shorten those rows first.
```

The other checks on the rows work the same way (a new required field on a table with rows, a UNIQUE on repeated values, ...). `allow_destructive` never skips them.

### `allow_inferred_renames`

When a table disappears and a new one shows up, Canyon tries to find out if it's the same table renamed. If the old struct is gone, the only hint left is the columns the two tables share. That's a guess, and it can be wrong, so by default a guess stops the migrations:

```text
Migrations for datasource `main` stopped: 1 conflict, nothing was applied.

  1. table `team` may have been renamed: `league` could be its new name.
     Run the app with `--canyon-interactive` to choose, or do it in two runs.
```

With `true` we apply the guess without asking, and the summary tells you:

```toml
[canyon_sql.datasources.properties.migrations]
enabled = true
allow_inferred_renames = true
```

```text
Migrations for datasource `main`: 2 statements applied in 12 ms (run 18f3a2c1-9b2e4d10).
  info: rename `team` → `league` (inferred: 1 of 1 non-key columns match; `allow_inferred_renames` is enabled for this datasource).
```

When more than one table could be the new name, or one new table fits more than one old table, Canyon still asks, even with `true`.

It's useful while you develop, when you rename things all the time and don't want to answer every time. Leave it off where you need to know what each run does before it runs. [Guessed renames](./renames.md#guessed-renames) explains how the guess works.

### `inferred_rename_threshold`

How many of the old table's columns the new table must have to be a guess, in percent. We only count the columns besides the primary key (`id` when the table has no primary key). A column counts when it has the same name and a type the old values fit in.

The number of columns is rounded up, and it's always at least one. For an old table with 4 columns besides the key:

| `inferred_rename_threshold` | Columns the new table needs |
| --- | --- |
| 1 to 25 | 1 |
| 26 to 50 (the default) | 2 |
| 51 to 75 | 3 |
| 76 to 100 | 4 |

A higher number means fewer guesses. With `100` the new table needs every column of the old one.

```toml
[canyon_sql.datasources.properties.migrations]
enabled = true
inferred_rename_threshold = 75
```

It has to be a whole number from 1 to 100. Anything else stops the program before it starts:

```text
Canyon couldn't start: failed to deserialize Canyon configuration: TOML parse error at line 15, column 29: inferred_rename_threshold is a percent from 1 to 100, not 0.
```

### `rebuild_confirm_rows`

Some changes copy the whole table:

- SQL Server can't turn autoincrement (identity) on or off on a column, so we rebuild the table: we create a new one, copy the rows, drop the old table and give the new one its name.
- MySQL copies the whole table to add a foreign key. When a plan drops foreign keys of a table and adds them back (for example after a rename), we add them in one statement, so MySQL copies that table once.

On a big table that copy takes a while. When the table has more rows than `rebuild_confirm_rows`, the migrations stop and ask first:

```text
  1. players: SQL Server has to rebuild the table (about 250000 rows) to change its identity column.
     Run the app with `--canyon-interactive` to confirm it, or raise `rebuild_confirm_rows`.
```

```text
  1. players: the plan drops foreign keys of the table and adds them back, and MySQL copies the table (about 250000 rows) to add them.
     Run the app with `--canyon-interactive` to confirm it, or raise `rebuild_confirm_rows`.
```

A foreign key you add to an entity doesn't ask, only the keys a plan adds back. The number of rows is the database's estimate, not an exact count, since counting a big table is slow. To let those copies run without asking, raise the limit:

```toml
[canyon_sql.datasources.properties.migrations]
enabled = true
rebuild_confirm_rows = 1000000
```

More about both copies in [SQL Server rebuilds](./sql_server.md#rebuilds) and [MySQL table copies](./mysql.md#table-copies-for-foreign-keys).

### `lock_timeout_secs`

Only one program migrates a database at a time. Before applying anything, Canyon takes a lock on the database. If you start three copies of your app at once, one migrates and the others wait.

`lock_timeout_secs` is how many seconds they wait. After that, the migrations fail and the program exits with code 1:

```text
Another migration is running on `main`, waited 60 s. Try again later or raise `lock_timeout_secs`.
```

```toml
[canyon_sql.datasources.properties.migrations]
enabled = true
lock_timeout_secs = 300
```

With `0` we try once and fail right away if someone else has the lock. [One program at a time](./safety.md#one-program-at-a-time) explains the lock.

## Mistakes in the settings

A key we don't know is an error, so a typo doesn't go unnoticed. The program stops before it starts, and the message names the key and the line:

```text
Canyon couldn't start: failed to deserialize Canyon configuration: TOML parse error at line 15, column 1: unknown field `alow_destructive`, expected one of `enabled`, `at_startup`, `allow_destructive`, `allow_inferred_renames`, `inferred_rename_threshold`, `rebuild_confirm_rows`, `lock_timeout_secs`.
```

The table without `enabled`:

```text
Canyon couldn't start: failed to deserialize Canyon configuration: TOML parse error at line 13, column 1: missing field `enabled`.
```

A short form that isn't `enabled` or `disabled`:

```text
Canyon couldn't start: failed to deserialize Canyon configuration: TOML parse error at line 12, column 14: unknown variant, expected one of `Enabled`, `enabled`, `Disabled`, `disabled`.
```

## Rules for the datasource

These two rules apply to every datasource with migrations enabled, with `at_startup` or not.

**The name is 100 characters at most.** We store it in the migration history, in a column of that size:

```text
Migrations for datasource `...` can't start: the datasource name is longer than 100 characters, the migration history can't store it. Check the datasource in `canyon.toml`.
```

**Two datasources can't point at the same database.** Each one would wait for the other's lock. We compare the backend, the `host`, the port and the `db_name`:

```toml
[[canyon_sql.datasources]]
name = "app"
# ...
[canyon_sql.datasources.properties]
host = "db.example.com"
db_name = "app"
migrations = "enabled"

[[canyon_sql.datasources]]
name = "reports"
# ...
[canyon_sql.datasources.properties]
host = "db.example.com"
port = 5432
db_name = "app"
migrations = "enabled"
```

```text
Migrations for datasource `reports` can't start: points at the same database as `app`. Check the datasource in `canyon.toml`.
```

A missing `port` counts as the backend's default port, so `app` and `reports` above are the same database. Upper and lower case in the host don't matter. We compare the host as written and don't resolve it. So `localhost` and `127.0.0.1` count as two databases, and then the two datasources wait for each other's lock until `lock_timeout_secs`. Write the same host in both, or turn migrations off on one of them.

Two datasources on the same database are fine when only one of them has migrations enabled.
