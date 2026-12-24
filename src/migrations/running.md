# Running them

There are two ways to run the migrations: when the program starts, or on demand with a flag. Both use the same engine and the same [settings](./settings.md).

## At startup

With `at_startup = true` (the default), `#[canyon_sql::main]` migrates every datasource with migrations enabled, one after the other, before the body of `main`:

```rust
#[canyon_sql::main]
fn main() {
    // When we get here, the tables already match the entities
    let teams = Team::find_all().await.unwrap();
    println!("{} teams", teams.len());
}
```

If a datasource stops (see [When they stop](./when_they_stop.md)), the program prints why and exits with code 1. The body of `main` never runs, so your code never works with tables that don't match the entities.

At startup Canyon never asks anything. We don't know if someone is at the terminal, so a question that needs an answer stops the program instead, and you answer it with [`--canyon-interactive`](#the-questions-of---canyon-interactive).

> **Only `#[canyon_sql::main]` runs them.** A `#[tokio::main]` with `Canyon::init()` opens the pools but doesn't migrate. `#[canyon_tokio_test]` doesn't migrate either, so a test never changes the schema of the database it connects to.

## What a start prints

When a start changed something, it prints a summary to stderr, one line per datasource:

```text
Migrations for datasource `main`: 8 statements applied in 41 ms (run 18f3a2c1-9b2e4d10).
```

When every datasource is up to date and there's no warning, it prints nothing. An app starts often, so we keep it quiet.

The summary goes to stderr because `#[canyon_sql::main]` migrates before the body of `main`, so a `tracing` subscriber you set in `main` comes too late. If a subscriber is already set when the migrations run, the summary goes to it instead, as an `info` event, or a `warn` event when the plan has a warning.

### Warnings and notes

Under each datasource the summary lists the warnings and notes of the plan. A warning (`warning:`) is something you should check or do by hand after the run. A note (`info:`) is only to let you know. The run goes on in both cases.

These are the notes:

```text
  info: players.name is text(200), the field needs text(100). It works; run the app with `--canyon-interactive` to tighten it.
```

A column is wider than the field needs. It works, so we leave it. See [When a column already fits](./tables_and_columns.md#when-a-column-already-fits).

```text
  info: table `old_scores` has no entity anymore. Canyon left it as it is; drop it by hand if it's not needed.
```

A struct was removed. We never drop its table, see [Tables without an entity](./renames.md#tables-without-an-entity).

```text
  info: rename `team` → `league` (inferred: 1 of 1 non-key columns match; `allow_inferred_renames` is enabled for this datasource).
```

A table rename we guessed and applied, because of [`allow_inferred_renames`](./settings.md#allow_inferred_renames).

The warnings belong to a backend or to a column that doesn't fit, so each one is explained on its page:

| Warning about | Page |
| --- | --- |
| a column smaller than the field | [When a column already fits](./tables_and_columns.md#when-a-column-already-fits) |
| a key name that's taken | [Constraint names](./keys.md#constraint-names) |
| grants after a rename or a move | [MySQL](./mysql.md#grants) and [SQL Server](./sql_server.md#grants) |
| SQL Server rebuilds (grants, masks) | [SQL Server rebuilds](./sql_server.md#rebuilds) |
| hidden foreign keys, the `REFERENCES` privilege | [MySQL](./mysql.md#foreign-keys-the-login-cant-see) |

## Run them on demand

You can run the migrations without starting your program. Start it with one of these flags. Canyon does that step on every datasource with migrations enabled, with `at_startup` or not, prints what it did and exits before the body of `main`. Your own argument parsing never sees the flag.

| Flag | What it does |
| --- | --- |
| `--canyon-plan` | Prints what would change. Changes nothing. |
| `--canyon-run` | Applies the changes, like a start does. |
| `--canyon-interactive` | Asks the open questions on the terminal, then applies. |

```sh
cargo run -- --canyon-plan
./my_app --canyon-interactive
```

A flag prints its result to stdout, and errors to stderr. When no datasource has migrations enabled, it prints `No datasource has migrations enabled: nothing to do.` and exits with code 0.

`--canyon-plan` with work to do shows each step with its phase and its SQL:

```text
Plan for datasource `main` (nothing is applied):

  phase 3  create table teams
           CREATE TABLE "teams" (...)
  phase 3  create table players
           CREATE TABLE "players" (...)
  phase 11 add foreign key players (team_id) to teams
           ALTER TABLE "players" ADD CONSTRAINT "players_team_id_fkey" ...
```

The phase is the order we run the steps in. [Plan first, then apply](./safety.md#plan-first-then-apply) explains it.

`--canyon-plan` with a conflict:

```text
Plan for datasource `main`: 1 conflict to solve before running.

  1. table `player` may have been renamed: `gamer` could be its new name.
     Run the app with `--canyon-interactive` to choose, or do it in two runs.
```

`--canyon-run` when everything is up to date:

```text
Migrations for datasource `main`: nothing to change.
```

### Exit codes

| Code | When |
| --- | --- |
| 0 | The step is done. For `--canyon-plan` also when the plan has conflicts, because it only shows them. |
| 1 | Canyon can't start (a bad `canyon.toml`, a database it can't reach), the entities are wrong, the migrations stop, a statement fails, or you abort `--canyon-interactive`. |
| 2 | A wrong `--canyon-*` flag, before Canyon starts (see [Typos and other arguments](#typos-and-other-arguments)). |

So in a deploy script, `./my_app --canyon-run` fails the step when the migrations don't go through:

```sh
./my_app --canyon-run || exit 1
./my_app
```

### The questions of `--canyon-interactive`

`--canyon-interactive` asks one question for each conflict you can answer, then plans again with your answers. If someone else migrated the database while you were answering, it asks about the new conflicts too.

A table that may have been renamed:

```text
main: was table `player` renamed?
  [1] rename player → gamer (keeps the data)
  [2] not a rename: `player` keeps its name (an entity on that name takes it)
  [a] abort
>
```

A column that may have been renamed, when more than one added column could be it ([Renamed columns](./renames.md#renamed-columns)):

```text
main / players: column `nick` (text(20)) was removed and `alias` (text(20)), `title` (text(20)) added.
  [1] rename nick → alias (converts the data)
  [2] rename nick → title (converts the data)
  [3] drop nick (its data is lost), the added columns start empty
  [a] abort
>
```

A change that loses data, or a big table to copy:

```text
main: drop column players.nick. Go ahead? [y/N, a to abort]
main: rebuild table players (about 250000 rows). Go ahead? [y/N, a to abort]
main: copy table players to add back its foreign keys (about 250000 rows). Go ahead? [y/N, a to abort]
```

A column that's wider than the field needs ([When a column already fits](./tables_and_columns.md#when-a-column-already-fits)):

```text
main / players.name is text(200), the field needs text(100). Tighten it? [y/N, a to abort]
```

Canyon remembers a "no" to that last one, and doesn't ask again until you change the field.

Some conflicts have no answer you can give on the terminal: values that don't fit, a key another table needs, a name that's taken, and so on. They need a change in the code or in the rows. When the plan has one of those, `--canyon-interactive` asks nothing. It lists them and exits with code 1, so you don't answer questions for a run that can't go through anyway.

If you press `a`, it prints `Aborted: nothing was applied.` and exits with code 1. If you answer no to a change that loses data, it stops with code 1 and lists the conflict that's left.

The answers come from stdin, so they can come from a pipe too. When the input is closed (`< /dev/null`, a CI job without a terminal), it stops at the first question with `no answer: the input is closed, stopping.` and exit code 1, and nothing is applied.

### Typos and other arguments

An unknown argument that starts with `--canyon-`, or two different flags, exits with code 2 before Canyon starts. For a typo, the message names the flag you probably meant:

```text
Unknown flag `--canyon-paln`. Did you mean `--canyon-plan`?
```

Otherwise it lists the three flags. Arguments after `--` are left to your program. The flags come with the `migrations` feature, and without a flag the program starts like always.

> **Tip:** use a cargo alias for short commands. In your project's `.cargo/config.toml`:
>
> ```toml
> [alias]
> plan = "run -- --canyon-plan"
> migrate = "run -- --canyon-interactive"
> ```
>
> Then `cargo plan` shows the plan, and `cargo migrate` asks the questions and applies.
