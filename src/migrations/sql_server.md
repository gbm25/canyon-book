# SQL Server

On SQL Server the plan of a datasource runs in one transaction, so a failed run is rolled back. What you should know is about rebuilds, permissions and collations.

## Rebuilds

SQL Server can't turn autoincrement (identity) on or off on an existing column. So when a key's autoincrement changes, we rebuild the table: we create a new one from what Canyon manages, copy the rows, drop the old table and give the new one its name.

```text
  phase 9  rebuild table players
```

The rebuild runs inside the transaction like everything else. If it fails, the old table is still there.

What the new table has:

| On the old table | After the rebuild |
| --- | --- |
| columns, defaults, rows | kept |
| primary key, UNIQUE constraints, foreign keys | kept. A UNIQUE made by hand with options such as `DESC` comes back without them |
| indexes made by hand | lost |
| triggers | lost |
| `CHECK` constraints | lost |
| column masks (`MASKED WITH`) | lost, with a warning (see [Masked columns](#masked-columns)) |
| comments (extended properties) | lost |
| `GRANT` and `DENY` on the table | lost, with a warning |

Add them back after the run. Permissions on the schema or the database don't belong to the table, so they stay. Since every `DENY` on the table goes, a login it kept out can read the table again through a role or a schema grant. So the plan shows a warning, and the run goes on:

```text
  warning: `player` is rebuilt (a new table takes its rows and its name) and the database drops every permission on it, DENY too. Grant and deny them again on `player` after the run.
```

When the same run also renames or moves the table, you get the warning of [Grants](#grants) instead, with the name after the run.

A table with more rows than [`rebuild_confirm_rows`](./settings.md#rebuild_confirm_rows) stops the migrations, and you confirm it with `--canyon-interactive`:

```text
  1. players: SQL Server has to rebuild the table (about 250000 rows) to change its identity column.
     Run the app with `--canyon-interactive` to confirm it, or raise `rebuild_confirm_rows`.
```

### A foreign key on a unique index

A foreign key from another table can point at a unique index, not only at a primary key or a UNIQUE constraint. The rebuild doesn't keep indexes, so that foreign key would have nothing to point at. We stop:

```text
  1. players: SQL Server has to rebuild the table, and a foreign key of `reports.summary` references (`code`), which is neither its primary key nor a UNIQUE constraint (a unique index?). The rebuild would lose it.
     Make it a UNIQUE constraint, or drop that foreign key by hand first.
```

A table with a [generated column](./tables_and_columns.md#generated-columns) can't be rebuilt either.

### Masked columns

The rebuild copies the rows as the migrations login reads them. A login without the `UNMASK` permission reads a masked column as its mask. So the new table would keep the masked values (`xxxx` for a text column with `default()`) instead of the real ones, for good. We check it before the run, and stop when the login can't read the real values of a masked column of the table:

```text
  1. player: SQL Server has to rebuild the table, and Canyon's login can't read the real values of its masked column `name`: it has no `UNMASK`, so the new table would keep the masked values for good.
     Run the migrations with a login that has `UNMASK` (db_owner has it), or drop the masks by hand before the run. Either way the rebuild loses the masks: add them back after the run.
```

On SQL Server 2022 and later, `UNMASK` on the column, the table or the schema is enough, and a `DENY UNMASK` on the column stops the run even with `UNMASK` on the database. Before 2022 only `UNMASK` on the database exists.

When the login can read the real values, the run goes on, but the new table has no masks. Every login that can read the table sees the real values until you add the masks back, so the plan says so:

```text
  warning: `player` is rebuilt and the new table has no masks on `name`: every login that can read it sees the real values. Add the masks back after the run.
```

## Grants

SQL Server keeps the grants of a renamed table. But when a table moves to another schema, it drops every permission on it, `DENY` included. A login a `DENY` kept out can read the table again through a role or a schema grant. The plan shows a warning and the run goes on:

```text
  warning: `player` becomes `league.player` and the database drops every permission on it, DENY too. Grant and deny them again on `league.player` after the run.
```

When a table is moved and renamed in the same run, the warning names the table before and after the run. A rename keeps the grants, but a rebuild in the same run doesn't, so the plan shows this warning for it too.

| | Rename | Move to another schema | Rebuild |
| --- | --- | --- | --- |
| PostgreSQL | kept | kept | no rebuilds |
| SQL Server | kept | dropped | dropped |
| MySQL | left on the old name | left on the old name | no rebuilds |

## Collations

Whether `Player` and `player` are one name or two depends on the database's collation. `_CI_` (the default) takes them as one, `_CS_`, `_BIN` and `_BIN2` as two, and a contained database always as one. We read it on each run. See [Upper and lower case](./tables_and_columns.md#upper-and-lower-case).

## Dropping a column with an index

When we drop a column (`allow_destructive = true`), SQL Server refuses the drop while an index or a `CHECK` constraint uses it, and the run is rolled back. PostgreSQL and MySQL drop them with the column. Drop them by hand first.

## Text length

`nvarchar(n)` counts UTF-16 units, not characters. A character outside the Basic Multilingual Plane, like most emoji, takes two. So a `length = 10` field holds 10 letters, but only 5 emoji. Text up to 4000 is `nvarchar(n)`, longer text is a `String` without `length` (`nvarchar(max)`). See [Limits](./tables_and_columns.md#limits).
