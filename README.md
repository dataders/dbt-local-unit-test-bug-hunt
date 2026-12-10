# dbt local unit test bug hunt

**Snowflake and BigQuery projects.** Run **your own dbt project** under dbt v2 local compute
(`--compute sidecar`, which executes on DuckDB on your machine). Find
where it disagrees with your warehouse, and write the disagreements up as a
short bug ledger for dbt Labs.

You can follow it by hand with the docs, or give `SKILL.md` to an agent
(Claude Code, Codex, …) and let it drive. Either way it **only discovers,
reproduces, and reports**: no Fusion patches, nothing filed on dbt Labs'
repos.

## What you need

* A dbt project on **Snowflake** or **BigQuery**. Other warehouses are not
  supported: the scripts generate Snowflake or BigQuery SQL and refuse other
  adapters.
* A dbt v2 (formerly Fusion) build with `--compute sidecar` (`dbt --version`).
  Note: the local DuckDB runner (`dbt-db-runner`) is auto-downloaded on first
  use and is supported on Linux and macOS (not Windows).
* A warehouse profile that can **read** your project's sources. On Snowflake,
  key-pair auth is best (browser SSO works for small projects); on BigQuery,
  make sure `gcloud` / ADC credentials are fresh.
* [`uv`](https://docs.astral.sh/uv/) for the kit's scripts (they declare
  their own dependencies).
* Room on the machine. A small project needs little, but a large one
  (1,000+ models) can use tens of GB of local state at `--sample 10000`, and
  tens of GB of RAM while it runs. Run one dbt process at a time.
* A scratch branch or `git worktree` of your project. The kit adds two
  selectors and a folder of generated tests, and none of it should be
  committed.

## What's public, and what's experimental

Local compute is **experimental**. It has two parts, and the kit uses both.

* **Documented:** running **unit tests** locally with DuckDB, via the
  `compute: local` config on a unit test (or `+compute: local` project-wide).
  You opt in with an environment variable:
  ```bash
  export DBT_ENGINE_EXPERIMENTAL_LOCAL_UNIT_TESTS=true
  ```
  See the [`compute` config reference](https://docs.getdbt.com/reference/resource-configs/compute) and
  [Run unit tests locally](https://docs.getdbt.com/docs/build/unit-tests#run-unit-tests-locally). The kit's paired tests use
  exactly this.
* **Beyond the public docs:** the `--compute sidecar` CLI flag (listed in
  `dbt run/test/pull --help` alongside `remote`, `inline`, and `service`),
  running whole projects locally (`dbt run --compute sidecar`), and
  `dbt pull`. Current Fusion builds accept them, but they are not documented.
  Treat everything the kit says about them as observed behavior on recent
  builds, not as a product contract.

The CLI flag is `--compute sidecar`, while the documented per-test YAML config
for unit tests is `compute: local` (Fusion also accepts `compute: sidecar` in
unit tests). Both run on the same local DuckDB sidecar runner.

## Quickstart

From your project directory (`KIT=path/to/kit`):

```bash
# 0. setup: opt in, selectors, ledger (see docs/frontiers-and-selectors.md)
export DBT_ENGINE_EXPERIMENTAL_LOCAL_UNIT_TESTS=true   # documented opt-in for local unit tests
cat $KIT/templates/selectors.lc-kit.yml       # paste under `selectors:` in selectors.yml
cp  $KIT/templates/BUG_LEDGER.md BUG_LEDGER.md
dbt compile && dbt ls --selector local_dag --resource-type model | wc -l
# Snowflake: note session TZ and `date +%Z`
dbt show --compute remote --inline "show parameters like 'TIMEZONE' in session"

# 1. pull a sample of the probe's inputs (experimental, undocumented: always --sample, --preview first)
dbt pull --selector local_dag --exclude resource_type:test --sample 1000 --preview
dbt pull --selector local_dag --exclude resource_type:test --sample 1000

# 2. run the probe locally (experimental, undocumented) and group the failures
dbt run --selector local_dag --compute sidecar    # repeat until the pass count stops growing
cp target/run_results.json lc-local-1.json
uv run $KIT/scripts/lc_compare.py --local lc-local-1.json \
  --pull-failures target/db/sessions/last/pull/failures/relations.json \
  --ledger BUG_LEDGER.md

# 3. paired unit tests on fixed inputs and a harvested warehouse expectation
uv run $KIT/scripts/lc_fixtures.py all --select 'models/staging/*'
cat target/lc-kit/paired-report.md

# 4-6. classify, minimize, write one ledger entry per root cause
uv run $KIT/scripts/lc_ledger.py lint BUG_LEDGER.md
```

Then add the new failures to `local_blockers` (or as cut points), widen
the probe, and repeat. When you're done, send `BUG_LEDGER.md` to your dbt
Labs contact.

The model-run comparison can find local candidates with a single artifact.
Supply `--remote` to compare against a warehouse `run_results.json` from the
same selection. The paired report counts nonempty value matches, empty
matches and unknown cases separately. Each `verify` attempt keeps its own
report and available dbt evidence under `target/lc-kit/runs/`. Keep those
directories and generated fixtures private.

## Read next

| If you want to… | Read |
|---|---|
| understand what `dbt pull` fetches, how sampling works, auth | [docs/pull.md](docs/pull.md) |
| know how names and types change locally | [docs/source-schemas.md](docs/source-schemas.md) |
| set up the probe and blocker selectors, use cut points | [docs/frontiers-and-selectors.md](docs/frontiers-and-selectors.md) |
| tell a real bug from sampling or setup noise | [docs/reading-results.md](docs/reading-results.md) |
| generate and read paired unit tests | [docs/paired-unit-tests.md](docs/paired-unit-tests.md) |
| write, de-duplicate, and hand over the ledger | [docs/bug-ledger.md](docs/bug-ledger.md) |
| see a finished example | [examples/jaffle-dryrun/](examples/jaffle-dryrun/) |
| see what changed in the kit | [CHANGELOG.md](CHANGELOG.md) |

## Ground rules

1. Never change your models, macros, configs, or packages to make local
   compute pass. A local failure is the finding.
2. The warehouse is only read (`dbt pull`, `dbt show --compute remote`).
3. Count a value match only when both sides pass the same **nonempty**
   harvested warehouse expectation. Report empty output agreement separately.
4. One entry per root cause, minimized, with made-up literals. No customer
   data in the ledger.
5. Nothing is filed on dbt Labs' repositories. Optionally,
   `lc_ledger.py open-issue` files an entry on a findings repo **you** name.

## License

[Apache-2.0](LICENSE)
