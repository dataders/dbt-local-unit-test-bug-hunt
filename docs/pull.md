# How `dbt pull` works

> **Experimental, beyond the public docs.** The public dbt docs cover local
> compute for **unit tests** only ([`compute` config](https://docs.getdbt.com/reference/resource-configs/compute),
> [running unit tests locally](https://docs.getdbt.com/docs/build/unit-tests#run-unit-tests-locally)).
> `dbt pull` is not covered there. What this page describes is what the kit's
> authors observed on one Fusion build. It can change without notice, so check
> it on yours.

`dbt pull` copies the data a selection needs from your warehouse to your
machine, so that `dbt run --compute sidecar` can build that selection on a
local DuckDB engine. It is the only step of the bug hunt that reads row data
from the warehouse (the fixture generator in
[paired-unit-tests.md](paired-unit-tests.md) is the other, and it is
optional).

Facts below were first observed on `dbt 2.1.0.dev20261019`, refined across
production-sized Snowflake and BigQuery projects (1,000+ models) in November
and December 2026, and checked against `dbt 2.1.0.dev20261208`. Pull is moving
fast, so **preview before you pull** (`--preview`, below) and trust what it
prints over this page.

## What gets pulled: the frontier

`dbt pull --select S` does not pull `S`. It pulls the **frontier** of `S`:
every relation `S` reads that `S` does not build itself.

```text
selection S (models you will run locally)
   ├─ sources it reads                    → pulled
   ├─ upstream models outside S           → pulled (their built table/view, from the warehouse)
   ├─ seeds                               → loaded from the CSV in your project, not pulled
   ├─ incremental models in S: {{ this }} → pulled, unless --full-refresh
   └─ snapshots in S: existing state      → pulled
```

So `dbt pull --select stg_orders` pulls the source `raw_orders`. And
`dbt pull --select orders` (a mart) pulls the *built* `stg_orders` and
`order_items` tables. The staging models are not rebuilt locally because
they are not in the selection.

Modifiers:

| Flag | Effect |
|---|---|
| `--select / --exclude / --selector` | the selection whose frontier is pulled |
| `--exact` | pull the selected nodes' own built outputs instead of their inputs. Used to bridge over a model that fails locally (see [frontiers-and-selectors.md](frontiers-and-selectors.md#cut-points)) |
| `--full-refresh` | skip `{{ this }}` for incremental models; they rebuild from upstream only |
| `--sample SPEC` | limit what is pulled (next section) |
| `--preview` | print the SQL pull would run and stop. No data moves |

**Tests are part of the selection.** `--select stg_orders` also selects the
data tests attached to it. That includes a `relationships` test whose *other*
side is `stg_order_items`, and pull then fetches `stg_order_items` too. In the
dry run `--indirect-selection cautious` did **not** stop this for pull, even
though it does for `dbt ls`. Add `--exclude resource_type:test` to pull only
what the models need.

## Pull reads your target, not production

Pull reads each frontier relation from the database and schema **the target
you pass** would build it in. Current builds expose `--defer` and `--state` on
`dbt pull --help`, though behavior can still vary with aliases and custom
schemas — always check `--preview` to see which relation each input actually
resolves to. On a dev target without deferral, that means:

* an upstream model that was **never built in your dev schema** fails to pull
  (`Object ... does not exist or not authorized`), and every child then fails
  locally with `Local relation ... is unavailable. Its previous dbt pull
  failed: ...`. Build it on the warehouse first (`dbt run --select
  <upstream>`, without `--compute`) or make it a cut point;
* a dev relation built **before a column was added** pulls fine but is stale:
  its children fail with `No column X found` (`dbt0227`). In the campaign, 7
  of 10 such failures were stale dev tables, and they failed the same way on
  the warehouse. That is setup, not a bug. Check the relation's
  `last_altered` before recording it, and rebuild it.

Package models from other projects can resolve to production names. Look at
the `--preview` output to see which relation each input actually comes from.

## Sampling

```bash
dbt pull --selector local_dag --sample 1000         # row cap per relation
dbt pull --selector local_dag --sample "30 days"    # time window
dbt pull --selector local_dag --sample '{"start": "2024-07-01", "end": "2024-07-08", "max_rows": 1000}'
```

* **Without `--sample`, pull copies whole tables.** On a real project that
  can mean hundreds of GB and a long warehouse bill. Always pass `--sample`.
* **A row cap is a plain `LIMIT`**: `SELECT * FROM <relation> LIMIT 1000`,
  one query per relation, no `ORDER BY`. You get whichever rows the warehouse
  returns first.
* **Samples are independent per relation.** A sampled `orders` and a
  sampled `customers` mostly do not share keys, so joins come out sparse and
  `relationships` tests fail locally. That is a property of the sample, not a
  local-compute bug (see [reading-results.md](reading-results.md)).
* **Time windows need an event time.** In the dry run, `"30 days"` and the
  JSON form pulled the *whole table* (no filter, and `max_rows` was not
  applied either) for relations with no `event_time` configured. Check with
  `--preview` before relying on a window.
* Pulled data replaces the previous pull for the same relation. Change the
  sample size, re-pull.
* **Macros that read data see the sample.** `dbt_utils.get_column_values`,
  `run_query`-driven pivots and similar macros run against the *sampled*
  local table. Their column lists come out short or empty, and the model then
  fails or builds with fewer columns. `distinct` without `order by` can also
  reorder generated columns. Pull the lookup tables those macros read whole,
  or with a much larger sample, before you call it a bug.
* Named `--selector` exclusions on `dbt pull` now have regression coverage on
  December 2026 builds; still check `--preview` for `--indirect-selection` and
  time-window `max_rows` on your build.

**Choosing a sample size.** 1000 rows is a good default: big enough to hit
most `CASE` branches, small enough to pull a large project in minutes. Raise
it only when you suspect sampling is hiding something, for example a model that
filters to a rare value and comes out empty. Lower it for very wide tables.

## Where the data lands

Pulled data lives under the **target path**:

```text
target/db/state/<database>.db                                          # DuckDB tables the local run reads
target/db/sessions/last/pull/<database>/<schema>/<table>/output.parquet # staging, kept
target/db/sessions/last/pull/failures/relations.json                   # which relations failed to pull, and why
```

(Older October 2026 builds wrote directly to `target/data/...`.)

The local runner (`dbt-db-runner`, backed by dbt's `DuckDBExtended` driver) is
auto-downloaded on first use (60s download timeout; Linux and macOS only, not
Windows).

The Parquet staging is kept after the load, so plan for about **twice** the
downloaded size on disk.

The local engine reads that state, so **`pull` and the local `run` must use
the same `--target-path`** (and the same `--target` / profile, see
[source-schemas.md](source-schemas.md)). A run with a different target path
fails with `Table '...' does not exist in schema ...`. Every relation fails
with the same message, which is how you recognize it. Pass
`--pull-failures target/db/sessions/last/pull/failures/relations.json` to
`lc_compare.py` so failures caused by a failed pull are separated from
local-compute candidates.

Inspect a pulled relation's staged Parquet with DuckDB (use the
`target/data/...` path on older builds):

```bash
P=target/db/sessions/last/pull/<db>/<schema>/<table>/output.parquet
uv run --with duckdb python -c "import duckdb; print(duckdb.sql(\"select * from '$P' limit 5\"))"
```

`dbt clean` deletes `target/`, and with it every pulled file.

**Size, for planning.** A pull of about 1,100 relations at `--sample 10000`
downloaded 6.7 M rows (6.4 GB) in about 35 minutes and left 13 GB of local
state. At `--sample 1000` expect roughly a tenth of that. Check `df -h .`
first. An unscoped pull **without** `--sample` copies whole tables and can
fill the disk.

## Auth and warehouse load

* Pull uses the credentials of the profile target you pass (`--target`, or
  the profile's default). It runs only reads: metadata lookups plus one
  `SELECT ... LIMIT n` per relation. It does not write to the warehouse.
* Selecting from a **view** executes that view. Sampling a view over a
  billion-row table is not cheap even with `LIMIT`.
* **Browser SSO** (`authenticator: externalbrowser`) works, but tokens can
  expire in the middle of a long pull and the pull has to be restarted. For
  anything beyond a small project, use Snowflake key-pair auth.
* **An expired token looks like a total failure.** The pull summary reads
  `0 downloaded ... N failed` with `authentication timed out`, and every
  model then fails locally with `Pull could not start because no warehouse
  connection was available`. That is one setup problem, not N bugs. Run
  `dbt show --compute remote --inline "select 1"` right before a long pull:
  it proves access now, not that the token will last.
* **Run one dbt process at a time per machine.** Two concurrent dbt
  processes contend for the Snowflake driver's credential cache (`timed out
  trying to acquire lease ... credential_cache.lease`) and the second one's
  downloads all fail. Also never share one `--target-path` between two
  processes.
* **`--preview` is not free** on a large selection: it still resolves every
  relation, and took more than 15 minutes on one big project.
* **Expensive views can hang a pull.** `LIMIT` cannot short-circuit a view
  that, say, ranks all of history, and pull has no per-relation timeout.
  Killing dbt does not cancel the warehouse query: on Snowflake, cancel it
  (`select system$cancel_query('<id>')`) and set `STATEMENT_TIMEOUT_IN_SECONDS`
  and `ABORT_DETACHED_QUERY` on your test role/session so timed-out client
  calls do not leave orphan queries running. On BigQuery, cancel the job in
  Cloud Console or `bq cancel`. Cut or block such views.
* **BigQuery auth.** Reauthentication failures (`invalid_rapt` or expired ADC)
  require `gcloud auth application-default login` (or `gcloud auth login`)
  before retrying.
* A bare `dbt pull` (no selection) also tries sources that nothing selected
  uses, for example from disabled packages, and those can fail. Always pull
  with the same selection you run.
* Read access is enough. The role must be able to `SELECT` every source in
  the frontier. A source you cannot read fails the pull for that relation.
  Keep the models that read it in `local_blockers`.

## A safe first pull

```bash
dbt parse
dbt pull --selector local_dag --exclude resource_type:test --sample 1000 --preview   # look first
dbt pull --selector local_dag --exclude resource_type:test --sample 1000
du -sh target/db target/data 2>/dev/null   # whichever your build uses
```
