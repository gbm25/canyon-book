# Renames

You rename a struct's `table_name`, or a field, and Canyon renames the table or the column in the database. The rows stay. You don't write any annotation for it: we compare the entities with the ones of the last run, stored in [`canyon_schema_snapshot`](./safety.md#canyon_schema_snapshot).

When we can't tell if it's a rename, we never guess and drop data. Either we ask, or we leave the old table where it is.

## How Canyon finds a renamed table

For each table of the last run we look, in this order, for:

1. **The same struct.** Same module path and name. A struct that keeps its path but gets a new `table_name` is a rename.
2. **The same table name.** A struct moved to another module that keeps its `table_name` is the same table.
3. **Shared columns.** A new table that has enough of the old table's columns. This one is a guess, see [Guessed renames](#guessed-renames).

The first rule that matches wins. For example, this struct had `table_name = "player"` on the last run:

```rust
#[derive(Debug, Fields, Crud, CanyonMapper)]
#[canyon_entity(table_name = "players")]
pub struct Player {
    #[primary_key]
    pub id: i64,
    pub name: String,
}
```

It's the same struct, so rule 1 finds it, and the plan renames the table:

```text
  phase 2  rename table player to players
           ALTER TABLE "player" RENAME TO "players"
```

A table rename also renames the keys named after the table, see [Names follow renames](./keys.md#names-follow-renames).

Tables that had no entity on the last run, such as tables you made by hand, are never renamed.

## Renamed columns

Inside a table we matched, a column with the same name is the same column. For the rest, we pair one removed column with one added column when the type of the old values fits the new field:

```rust
pub struct Player {
    #[primary_key]
    pub id: i64,
    pub nickname: String, // it was `nick: String`
}
```

```text
  phase 2  rename column players.nick to nickname
           ALTER TABLE "players" RENAME COLUMN "nick" TO "nickname"
```

When we can't pair them one to one, the migrations stop. That happens when more than one added column could be the removed one, or when the types don't fit:

```text
  1. players: column `age` (integer) was removed and `birth_date` (date) was added.
     Is it a rename? Run the app with `--canyon-interactive` to choose, or do it in two steps.
```

Answer it with [`--canyon-interactive`](./running.md#the-questions-of---canyon-interactive). Or rename the column in one run, and make the other changes in the next.

> **Be careful with one removed and one added field of the same type.** We take it as a rename. If you remove `nick: String` and add `title: String` in the same run, `title` keeps the values of `nick`. If that's not what you want, remove the old field in one run and add the new one in the next.

## Guessed renames

Rule 3 is for a struct that's gone, for example because you renamed it, and its table with it. Then only the columns are left to compare. It can be wrong: remove `Team (id, name)` and add `League (id, name)` in the same release, and the two look like one table renamed.

We only guess when all of these are true:

- the old table is still in the database;
- the new table isn't there yet;
- the new table has enough of the old one's columns besides the primary key (same name, a type the values fit). How many is [`inferred_rename_threshold`](./settings.md#inferred_rename_threshold), half of them by default;
- no other old table fits that new table, and no other new table fits that old table.

The primary key doesn't count, because every table has an `id`. A table with nothing besides its key is never guessed.

By default a guess stops the migrations before any change:

```text
  1. table `team` may have been renamed: `league` could be its new name.
     Run the app with `--canyon-interactive` to choose, or do it in two runs.
```

[`--canyon-plan`](./running.md#run-them-on-demand) shows it, and `--canyon-interactive` asks and applies what you choose. At startup we never ask, because we don't know if someone is at the terminal. The program stops with that message instead, and so does `--canyon-run`.

While developing you don't want to be asked all the time if a table is a rename or not. With [`allow_inferred_renames = true`](./settings.md#allow_inferred_renames) we apply the guess, and the summary says so:

```text
  info: rename `team` → `league` (inferred: 1 of 1 non-key columns match; `allow_inferred_renames` is enabled for this datasource).
```

When more than one new table fits, or one new table fits more than one old table, we ask even with `allow_inferred_renames = true`.

## Moving a struct and renaming its table in one run

Moving a struct to another module (or renaming its crate) changes its path, so rule 1 doesn't find it. A new `table_name` too, and rule 2 doesn't find it either. Only the guess is left.

When a table loses its struct, the migrations stop before any change if all of these are true:

- the old table is still in the database;
- a new entity table isn't in the database yet;
- the two share a column besides the primary key, with the same name and a type the values fit, such as `name`.

```text
  1. table `player` may have been renamed: `gamer` could be its new name.
     Run the app with `--canyon-interactive` to choose, or do it in two runs.
```

Answer it with `--canyon-interactive`:

```text
main: was table `player` renamed?
  [1] rename player → gamer (keeps the data)
  [2] not a rename: `player` keeps its name (an entity on that name takes it)
  [a] abort
> 1
```

Without an answer, Canyon would create `gamer` empty and leave the rows in `player`.

Or do it in two runs. Move the struct first and start the program once, then change `table_name` (or the other way round). Each run then finds the table by rule 1 or rule 2.

If it isn't a rename (you removed one entity and added one that happens to share a column name with it), do that in two runs too. Remove the old entity in one run and add the new one in the other, in either order.

## Two structs that swap their table names

When `A` takes `B`'s `table_name` and `B` takes `A`'s, we follow the structs, so both tables are renamed, each to the other's name. That can't be done in one run, so the migrations stop:

```text
  1. tables `a`, `b` swap names. Canyon can't do that in one run.
     Rename one of them to a temporary name first.
```

The same goes for longer cycles (`a` to `b`, `b` to `c`, `c` to `a`). Rename one of them to a temporary name, run once, then give it the final name.

## A new struct on a name another struct gives up

A struct with no history takes a `table_name` that a known struct no longer uses. We can't tell if the table moved to the new struct, or if the new struct wants a new table on the old name. The migrations stop before any change.

Say which it is with `--canyon-interactive`. Or do it in two runs, for example rename the old table first, then add the new struct.

## The new name is taken

The rename is clear, but a table or a column with the new name is already in the database. For example a `players` table you made by hand, while `Player` goes from `player` to `players`:

```text
  1. table `player` should be renamed to `players`, but `players` already exists in the database.
     Drop or rename `players` by hand first.
```

```text
  1. players: column `nick` should be renamed to `alias`, but `alias` already exists in the database.
     Drop or rename `alias` by hand first.
```

## Tables without an entity

When you remove a struct, and no new table could be it, we leave its table and its rows as they are, and the summary has a note:

```text
  info: table `old_scores` has no entity anymore. Canyon left it as it is; drop it by hand if it's not needed.
```

After that run the table isn't managed anymore. Tables you made yourself are left alone too, unless an entity uses the same name.

## The first run on an older database

On the first run of this version there's no snapshot yet, so we don't know the entities of the last run. We take the database as it is, and the old engine's `canyon_memory` table, when it's there, gives the struct name of each table it lists.

So on the first run:

- A table listed in `canyon_memory` (in the default schema) can be renamed, by rule 1 or by a guess.
- Any other table can only match an entity with the same name. A struct whose `table_name` changed gets a new, empty table, and the old one stays as it is.

If you renamed tables since the last build with the old engine, make the first run with the old names, and rename them after. More in [Upgrading from older versions](./upgrading.md).

## Two programs on one database

We keep one snapshot per database, with the entities of the last run. When two programs with different entities migrate the same database, each one sees the other's tables as tables that lost their struct. See [One program migrates a database](./limitations.md#one-program-migrates-a-database).
