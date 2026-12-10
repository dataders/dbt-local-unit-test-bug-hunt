# Source schemas: names and types, warehouse → local

> **Experimental, beyond the public docs.** The public dbt docs cover local
> compute for **unit tests** only ([`compute` config](https://docs.getdbt.com/reference/resource-configs/compute),
> [running unit tests locally](https://docs.getdbt.com/docs/build/unit-tests#run-unit-tests-locally)).
> Pulled data and whole-project local runs are not covered there. What this page describes is what the kit's
> authors observed on one Fusion build. It can change without notice, so check
> it on yours.

Local compute keeps your project's relation names. A model that reads
`{{ source('ecom', 'raw_orders') }}` on the warehouse
reads the same three-part name locally. What changes is where the bytes come
from and which engine types hold them.

## Names

1. `source()` / `ref()` render to `database.schema.identifier` with the
   **target you run with**. A `schema: "{{ target.schema }}"` source, or a
   custom `generate_schema_name`, renders differently per target.
2. `dbt pull` reads that relation from the warehouse and stores it under the
   target path (`target/db/...` on current builds, see
   [pull.md](pull.md#where-the-data-lands)). It reads the relation your
   *target* names, even with `--defer`: a dev schema missing the model, or
   holding a stale copy, is a setup problem
   ([pull.md](pull.md#pull-reads-your-target-not-production)).
3. `dbt run --compute sidecar` renders the names again and looks for those
   files.

So **pull and run must agree on target, vars, and target path**. If you
pull with `--target prod` and run with `--target dev`, every staging model
fails with `Table '...' does not exist in schema ...`. That is a setup
mismatch, not a bug.

Things that do differ locally and are worth knowing:

* **Case.** Snowflake stores unquoted names upper-case. Locally the same
  upper-case names are used. A model that quotes a lower-case identifier
  (`"my_col"`) on Snowflake refers to a different column than `my_col`, both
  remotely and locally. If it works remotely and not locally, that is a
  candidate.
* **Reserved names.** DuckDB reserves some schema names that warehouses
  allow, most notably `information_schema`. A source living in a schema of
  that name cannot be pulled. Put the models that read it in
  `local_blockers` (or cut them, see
  [frontiers-and-selectors.md](frontiers-and-selectors.md)) and record it
  once.
* **Introspection.** Macros that ask the warehouse about relations at
  compile time (`dbt_utils.get_column_values`, `run_query`,
  `adapter.get_columns_in_relation`, `get_relations_by_pattern`) answer from
  the *local* catalog when running locally. A model whose columns are
  generated from such a query can compile with fewer columns locally
  (`No column ... found`). One entry covers every model hit this way, so
  check the ledger before adding it. Data-reading macros
  (`get_column_values`, `run_query` pivots) see the *sampled* table, so a
  short column list may only mean the sample lacked a value
  ([pull.md](pull.md#sampling)).
* **Relation discovery** (`dbt_utils.get_relations_by_pattern` and similar)
  answers from a cache that pull fills. A cache miss names the pull command
  to run; check `--preview` if a selector-based pull misses expected relations.
* **Hard-coded relation names.** A model that reads `my_db.my_schema.t`
  directly, with no `ref()` or `source()`, has no edge in the DAG, so pull
  never fetches `t` and the model fails locally. That is a product boundary,
  not a dialect bug: list such models separately
  ([reading-results.md](reading-results.md#the-buckets)).

## Types

Pulled data is converted to DuckDB types (backed by dbt's `DuckDBExtended`
driver with native Snowflake/BigQuery helpers).

### Snowflake

| Snowflake | Local (DuckDB / native helpers) | Watch for |
|---|---|---|
| `TEXT`, `VARCHAR(n)` | `VARCHAR` | December 2026 builds enforce `VARCHAR(n)` length on `CAST`/`TRY_CAST`; older builds did not |
| `NUMBER(38,0)` | `BIGINT` / wide decimal | values beyond ±9.2e18 need wide decimal handling |
| `NUMBER(p,s)`, s > 0 | `DECIMAL(p,s)` | arithmetic / `AVG` result scale (much improved in Dec 2026) |
| `FLOAT` | `DOUBLE` | last-digit differences after aggregation (within a few ULPs) |
| `TIMESTAMP_NTZ` | `TIMESTAMP` | December 2026 builds preserve full fractional digits; older builds truncated below microseconds or mis-read years outside 1677–2262 |
| `TIMESTAMP_TZ` | `TIMESTAMP WITH TIME ZONE` | December 2026 builds are host-TZ-independent; per-value offsets may still normalize to instants |
| `TIMESTAMP_LTZ` | `TIMESTAMP WITH TIME ZONE` | hydrated as timestamps in Dec 2026; rendered in the session time zone, see [reading-results.md](reading-results.md#time-zones) |
| `VARIANT`, `OBJECT`, `ARRAY` | native `VARIANT` (Dec 2026) or `JSON` | native Snowflake `VARIANT` and semi-structured hydration landed in late Nov / Dec 2026; check path access, `PARSE_JSON` strictness, and `::type` casts on older builds |
| `BOOLEAN`, `DATE`, `TIME` | same | `TIME` fractional digits preserved on Dec 2026 builds |

### BigQuery

| BigQuery | Local (DuckDB / native helpers) | Watch for |
|---|---|---|
| `STRING` | `VARCHAR` | collation (`COLLATE`) and regex dialect differences |
| `INT64` | `BIGINT` | |
| `FLOAT64` | `DOUBLE` | last-digit differences after aggregation (within a few ULPs) |
| `NUMERIC` | `DECIMAL(38,9)` | division precision and `CAST(... AS STRING)` formatting |
| `BIGNUMERIC` | wide decimal / limited | scale-9 rounding gaps (not `FLOAT64` noise); some builds gate scale-9 rounding behind `DBT_ENGINE_EXPERIMENTAL_BIGNUMERIC_ROUND_SCALE_9` |
| `DATE`, `DATETIME`, `TIME`, `TIMESTAMP` | DuckDB temporal types | `TIMESTAMP` is UTC instant (host-TZ-independent on Dec 2026 builds); `FORMAT_DATE`/`LAST_DAY` specifiers |
| `JSON` | `JSON` | `JSON_VALUE` / `JSON_QUERY` / `JSON_VALUE_ARRAY` edge cases |
| `ARRAY<T>`, `STRUCT<...>` | DuckDB `LIST` / `STRUCT` | `UNNEST ... WITH OFFSET`, correlated `JOIN UNNEST`, empty structs; nulled in `lc_fixtures.py` fixtures (schema preserved via typed `NULL`) |
| `BYTES`, `GEOGRAPHY` | `BLOB` / limited | nulled in `lc_fixtures.py` fixtures |

BigQuery uses backtick-quoted identifiers (`` `my-project.dataset.table` ``).
Project IDs with hyphens or reserved keywords in generated DDL/macros are
worth watching if they fail only locally.

To see the local schema of a pulled relation:

```bash
P=target/db/sessions/last/pull/<db>/<schema>/<table>/output.parquet   # target/data/... on older builds
uv run --with duckdb python -c "import duckdb; print(duckdb.sql(\"describe select * from '$P'\"))"
```

and the warehouse's exact schema:

```bash
dbt show --compute remote --limit 1 --inline \
  "{% set cols = adapter.get_columns_in_relation(source('ecom', 'raw_orders')) %}select '{% for c in cols %}{{ c.name }} {{ c.data_type }}; {% endfor %}' as cols"
```

A type difference by itself is not a bug. It is a bug when it changes a
model's **values**, and paired unit tests are how you show that
([paired-unit-tests.md](paired-unit-tests.md)).

> `catalog.json` (`dbt compile --write-catalog`) also lists columns, but on
> Snowflake it reports `NUMBER` without precision and scale. Do not use it to
> type fixtures: `cast('7.42' as NUMBER)` is `7`.
