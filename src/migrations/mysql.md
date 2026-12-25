# MySQL

The migrations work the same on every backend, but MySQL has a few things you should know before you point Canyon at it. Most of them come from one fact: MySQL can't run schema changes inside a transaction.

## It can stop halfway

On MySQL each schema change commits on its own, and there's no way to roll it back. This is how MySQL works, and Canyon can't change it. So a run that fails keeps every statement before the failure. We don't try to undo it or finish it, because that would mean more statements that can fail. The next run reads the database as it is and continues from there.

That's why we check so much before running anything (see [When they stop](./when_they_stop.md#the-rows-dont-allow-it)), and why we run as few statements as we can.

### The warnings come first

A failed or killed run keeps what ran, and its summary never shows up. So on MySQL we show the plan's warnings before the first statement, not only at the end. They go through `tracing` when your program sets a subscriber, or to stderr:

```text
Migrations for datasource `main` are about to run, and MySQL can't roll them back:
  warning: `player` becomes `players` and MySQL leaves its grants on `player`. Revoke them on `player` and grant them again on `players` after the run: any table named `player`, in this run or later, gets them.
```

The summary after the run doesn't repeat them. The error of a failed run lists them again.

### What the error tells you

When a statement fails, the error lists the steps that ran, and the foreign keys the run dropped to make a change and didn't get to add back, each with the SQL that adds it:

```text
Migrations for datasource `main` failed at "change type of league.id to bigint": ...
  Statement: ALTER TABLE `league` MODIFY COLUMN `id` bigint NOT NULL
  Statements before this one stay applied (MySQL can't roll back schema changes); the next run continues from here.
  What ran before it:
    - drop foreign key player_league_fkey of player
    - drop foreign key summary_league_fkey of reports.summary
  The run dropped these foreign keys and didn't get to add them back:
    - `player_league_fkey` of `player`: the next run adds it back. Its SQL: ALTER TABLE `player` ADD CONSTRAINT `player_league_fkey` FOREIGN KEY (`league`) REFERENCES `league` (`id`)
    - `summary_league_fkey` of `reports.summary`: its table has no entity, add it back by hand: ALTER TABLE `reports`.`summary` ADD CONSTRAINT `summary_league_fkey` FOREIGN KEY (`league`) REFERENCES `league` (`id`)
```

- A key on a table with an entity comes back with the next run.
- A key on a table without an entity (another schema, a table you made yourself) was only coming back because this run needed to drop it. The next run doesn't know about it, so add it by hand with the SQL from the error. MySQL may refuse it until the next run finishes the change it waits for, such as the other side of a type change.
- A key the plan drops for good isn't listed, because the next run drops it again anyway.

A step can be more than one statement. A table or column rename also renames the UNIQUE constraints named after it. When the run fails in the middle of one, the error says how many of its statements ran.

When the connection is lost, MySQL gives no error code, so we don't know if the last statement ran. The error says so:

```text
  MySQL gave no error code (the connection may have failed), so this statement may have run too: check it before the next run.
```

When the program is stopped or killed during a run, there's no error to read. `canyon_migration_history` shows how far it got, but the statement that was running when it stopped can be missing there. Compare the foreign keys of the tables without an entity with what you expect, and add back the missing ones by hand.

PostgreSQL and SQL Server don't have this problem, because the whole run is one transaction. If a half-applied run is something you can't afford, use one of them.

## Table copies for foreign keys

MySQL copies the whole table to add a foreign key, and it can't rename one. So:

- All the foreign keys we add to a table go in one statement, and the table is copied once. `--canyon-plan` shows the second key as part of the first one's statement:

  ```text
    phase 11 add foreign key players (team_id) to teams
             ALTER TABLE `players` ADD CONSTRAINT `players_team_id_fkey` FOREIGN KEY (`team_id`) REFERENCES `teams` (`id`), ADD CONSTRAINT `players_league_id_fkey` FOREIGN KEY (`league_id`) REFERENCES `leagues` (`id`)
    phase 11 add foreign key players (league_id) to leagues
             (in the statement above)
  ```

- Some changes need a foreign key dropped and added back: a table or column rename that changes the key's name, or a type change on a key column. On a table with more rows than [`rebuild_confirm_rows`](./settings.md#rebuild_confirm_rows), we ask first:

  ```text
    1. players: the plan drops foreign keys of the table and adds them back, and MySQL copies the table (about 250000 rows) to add them.
       Run the app with `--canyon-interactive` to confirm it, or raise `rebuild_confirm_rows`.
  ```

  A foreign key you add to an entity doesn't ask.

- To keep the copies and the statements down, keys keep their old name in some renames. See [Names follow renames](./keys.md#names-follow-renames).

### The `REFERENCES` privilege

Adding a key back needs the `REFERENCES` privilege on the table it points at. MySQL only shows the grants given straight to the login (on the table, on one of its columns, on its database or on every database), not the ones through a role. So when we see none, we warn and the run goes on:

```text
  warning: player: the plan drops the foreign key `player_league_fkey` and adds it back, which needs the REFERENCES privilege on `league`. MySQL shows no such grant for this login (grants through a role don't show): without it the add fails and the key stays dropped.
```

A grant on a column counts as a grant on the table. If it's on other columns than the key's, there's no warning, and the add still fails. If the add does fail, the error lists the key and its SQL ([What the error tells you](#what-the-error-tells-you)).

### A key on the left part of a longer key

MySQL 8.0 lets a foreign key point at the first columns of a longer key. It can't add it back like that, only on a whole key with its columns in the same order. So when the plan would have to drop and add back such a key, we stop:

```text
  1. summary: the plan has to drop the foreign key `summary_team_fkey` and add it back, but it points at `teams` (`id`), the left part of a key, and MySQL adds a foreign key back only on a whole key, its columns in the same order.
     Drop that foreign key by hand before the run and add it back on a whole key after, or keep what it uses as it is.
```

## Foreign keys the login can't see

MySQL only shows a login the foreign keys of tables it has a right on. A key we can't see can block a change, and the run fails halfway. To find those keys, we also read `information_schema.INNODB_FOREIGN`, which lists every foreign key on the server. Any login can read it on 8.0.16. Newer servers need the `PROCESS` privilege.

Some changes break such a key: dropping the table or the column it points at, changing that column's type, or dropping the key it uses. When the plan would break a key that's in that list but hidden from the login, the migrations stop before anything runs:

```text
  1. league: the plan changes (`id`), and the foreign key `summary_league_fkey` of `reports.summary` points at it. Canyon's login has no right on `reports.summary`, so MySQL hides that key from it, and the run would stop halfway.
     Drop that foreign key by hand before the run and add it back after, or grant the login `SELECT` and `ALTER` on `reports.summary` so Canyon can see the key and drop and add it back itself (when the change allows it).
```

Without `PROCESS` we can't do this check. When the plan changes a table in one of those ways, it shows a warning and the run goes on:

```text
  warning: Canyon couldn't check `league` for hidden foreign keys: it needs the `PROCESS` privilege. If one blocks a change, the run fails halfway. Grant this login `SELECT` on the tables that have those keys, or run the migrations with another login that has `PROCESS`.
```

`PROCESS` is a server-wide privilege, so don't give it to the login your application runs with. Use a separate login for the migrations, or give the application's login `SELECT` on the tables with those keys. On a server without `INNODB_FOREIGN`, the warning says that instead.

## Column defaults

Canyon doesn't manage column defaults, but on MySQL we have to write them again. Changing a column's type or its nullability is a `MODIFY`, which writes the whole column again, default included. Two cases stop the plan before anything runs.

The default doesn't fit the new type. A text default longer than the new `length`, a number out of the new integer type's range, or a value the new type can't read at all (`'N/A'` for a number, `'abc'` or `'2024-13-02'` for a date). MySQL would refuse the change halfway through the run:

```text
  1. player: the default of `nick` ("Unknown player") doesn't fit in text(10), and the type change writes it again.
     Change or drop the default by hand first, or keep the wider type.
```

MySQL 8.0.16 doesn't show an expression default on a `longtext` column, so we can't write it again, and the change would drop it:

```text
  1. player: `bio` has a default this MySQL version doesn't show, and "change type of player.bio to text(500)" would drop it.
     Upgrade MySQL, or make the change by hand and set the default again.
```

## Text columns

We don't write a character set. A new text column takes the default of its table, and a new table the default of its database (`utf8mb4` unless you changed it). When we change a column, it keeps its collation.

## Zero in a new autoincrement

When a key becomes autoincrement (you remove `autoincremental = false`), MySQL gives a new number to every row with `0` in it. If that number is taken, the run stops halfway. So we check first, unless the connection's `sql_mode` has `NO_AUTO_VALUE_ON_ZERO`:

```text
  1. players: some rows have 0 in `id`, and MySQL gives them a new number when the column becomes AUTO_INCREMENT (or stops halfway if that number is taken).
     Change those values by hand first.
```

## Grants

MySQL leaves the grants of a table on its old name when the table is renamed or moved to another schema. Any table with that name gets them, also one renamed to it in the same run. The plan shows a warning and the run goes on:

```text
  warning: `player` becomes `players` and MySQL leaves its grants on `player`. Revoke them on `player` and grant them again on `players` after the run: any table named `player`, in this run or later, gets them.
```

When a table is moved and renamed in the same run, the warning names the table before and after the run.

## Upper and lower case

How MySQL compares table names depends on `lower_case_table_names`, and we read it on each run. See [Upper and lower case](./tables_and_columns.md#upper-and-lower-case).
