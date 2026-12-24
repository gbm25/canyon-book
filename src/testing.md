# Test and contribute

There are two useful levels of tests when working on Canyon itself:

- **Unit and compile tests** check Rust behavior and generated APIs without starting a database.
- **Integration tests** send queries to PostgreSQL, MySQL, and SQL Server. They need the repository's database fixtures.

## What the tests cover

| Kind | Where | Needs a database |
| --- | --- | --- |
| Unit tests: the migrations' diff, plan, renames, and type mapping, the configuration, the query builder | `#[cfg(test)]` modules in each crate | no |
| Snapshot tests: the SQL each backend gets, and Canyon's messages | `canyon_migrations`, with [`insta`](https://insta.rs) (`canyon_migrations/tests/snapshots/`) | no |
| Property tests: random entity models and changes, planned and checked | `canyon_migrations/src/planning/proptests.rs`, with [`proptest`](https://proptest-rs.github.io/proptest/) | no |
| Compile tests: what the macros accept, and the error they give for what they refuse | `tests/compile_tests.rs`, over the fixture crate `tests/ui/` (one `bin` per case) | no |
| Integration tests: CRUD, the query builder, column types, and migrations | `tests/` | yes |

## Without a database

From a checkout of the [Canyon-SQL source repository](https://github.com/gbm25/Canyon-SQL), run the first level with:

```sh
cargo fmt --all -- --check
cargo test --workspace --all-features --lib
cargo test --workspace --all-features --doc
cargo test -p tests --test compile_tests --all-features
```

`--lib` and `--doc` are separate runs: Cargo doesn't take them together. The compile tests run `cargo check` on each case of `tests/ui/` with the features it needs, and compare the error text with the expected one.

At least one backend feature is required. A bare `cargo test --workspace` produces Canyon's intentional compile-time diagnostic about the missing backend.

### Snapshots

A snapshot test fails with a diff when the SQL or a message it covers changes. If the change is what you wanted, accept it with `cargo insta review` (from [`cargo-insta`](https://insta.rs/docs/cli/)), or rerun the test with `INSTA_UPDATE=always`. Commit the updated `.snap` files with the change. A new snapshot test calls `snapshot!` (in `canyon_migrations/src/lib.rs`), not `insta::assert_snapshot!`, so its file goes to `canyon_migrations/tests/snapshots/`.

### Property tests

When a property test fails, proptest shrinks the input to the smallest model that still fails, prints it, and saves its seed in `canyon_migrations/tests/proptest-regressions/planning.txt`. Commit that file: the case then runs first every time. A new `proptest!` block uses `config()` from `planning/proptests.rs`, so its seeds go to the same file.

### Why these tools

- proptest builds valid entity models from smaller generators and shrinks a failing one to a short case.
- insta keeps one file per snapshot, so a changed statement shows up as a normal diff in a review.
- The compile tests check the error text, not only that the code fails. A doc test with `compile_fail` passes on any error, including the wrong one.

All of them are dev-dependencies: they are not part of what an application builds.

## With the databases

Integration tests often put `#[canyon_sql::macros::canyon_tokio_test]` on a synchronous `fn`. The macro creates a test, starts Canyon's Tokio runtime, initializes datasources, and runs the body asynchronously. An initialization or body error fails the test; the databases still need to be running. It doesn't run migrations.

Start the Docker fixtures before running the integration suite. PostgreSQL and MySQL load their test data at startup. SQL Server needs its ignored initializer:

```sh
docker compose -f docker/docker-compose.yml up -d --wait
cargo test -p tests --test canyon_integration_tests --all-features \
  initialize_sql_server_docker_instance -- --ignored --test-threads=1
cargo test --workspace --all-features --no-fail-fast -- --test-threads=1
```

The integration suite changes database state, so `--test-threads=1` helps keep runs predictable. The relationship tests prepare an idempotent fixture of their own, even when a Docker volume already exists. To check that the integration binary compiles without running it:

```sh
cargo test -p tests --test canyon_integration_tests --all-features --no-run
```

### Migration tests

The migration tests change schemas, so they never touch the tables the CRUD tests use. Each one creates its own database on the server, named `canyon_test_<unix-secs>_<random>_<tag>`, and drops it at the end, also when the test fails. A run that was killed can leave one behind; a later run drops those once they are an hour old.

Each migration test runs on every backend, and its name ends with the backend: `migrations::uniques::<test>::postgres`, `…::mssql`, `…::mysql`. A test that only makes sense on one backend still ends with that backend's name. So `cargo test -p tests --all-features <test>` runs one test on the three servers, and `cargo test -p tests --all-features ::mysql` runs every MySQL test. The helpers they share are in `tests/support/`: `mod.rs` says how a test is registered, and `migrations/` has what the migration tests use to plan, run, and read a database back.

By default the fixtures use the latest image of each database. To run the suite against the oldest versions we test, PostgreSQL 14, SQL Server 2017, and MySQL 8.0.16, set the image tags:

```sh
CANYON_PG_TAG=14 CANYON_MSSQL_TAG=2017-latest CANYON_MYSQL_TAG=8.0.16 \
  docker compose -f docker/docker-compose.yml up -d --wait
```

### Names in upper and lower case

The tests in `tests/migrations/names.rs` read how the server compares names and check what Canyon does under that rule, so the same tests pass on every mode. The fixtures cover the default ones: SQL Server ignores case (its default collation), MySQL compares table names exactly (`lower_case_table_names = 0`). To run the other modes:

- SQL Server, names compared exactly: set `CANYON_TEST_MSSQL_COLLATION`, and every test database is created with that collation.

  ```sh
  CANYON_TEST_MSSQL_COLLATION=Latin1_General_CS_AS cargo test -p tests \
    --no-default-features --features mssql,migrations -- --test-threads=1
  ```

- MySQL as on Windows or macOS: point the MySQL datasource at a server started with `--lower-case-table-names=1` (or `2`), then run `cargo test -p tests --no-default-features --features mysql,migrations -- --test-threads=1`. The option only takes effect on a new data directory, and `2` needs one on a file system that ignores case.

## Contributing

When fixing a bug, test it where it failed. Put generated-Rust regressions in `tests/ui`; put SQL behavior in the backend integration suite. [CONTRIBUTING.md](https://github.com/gbm25/Canyon-SQL/blob/develop/CONTRIBUTING.md) covers the repository workflow.
