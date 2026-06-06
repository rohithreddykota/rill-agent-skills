---
name: rill-init
description: Use when bootstrapping a new Rill project from scratch given a single source data path (S3, GCS, Azure, HTTPS) or warehouse table reference, and no project files exist yet (no rill.yaml or only a stub).
---

# Rill Init Workflow

End-to-end bootstrap for a new Rill project starting from a single piece of source information (a path/URI or a warehouse table reference). Produces:

1. A minimal `rill.yaml` with the correct `olap_connector`.
2. A connector resource for the source (S3/GCS/Azure/HTTPS/warehouse) and, when ClickHouse is the OLAP, a `clickhouse` connector resource.
3. An incremental, daily-partitioned model whose **output columns mirror the raw source schema** and that carries the ClickHouse SKIP-index / projection patterns required by `clickhouse-best-practices`.

This skill orchestrates other skills — it does not duplicate their rule content.

## Skill Orchestration

- `rilldata` — runtime workflow and project-file references (rule-cited).
- `rill-connector` — connector resource authoring (source connector + `clickhouse` connector).
- `rill-model` — model resource authoring.
- `rill-clickhouse` — ClickHouse-targeted model conventions, diagnostics, and approval gate.
- `clickhouse-best-practices` — REQUIRED for SKIP-index sizing, PK/order, partitioning, data types, projections.

## 1. Prerequisite Check (Hard Gate)

1. Confirm `clickhouse-best-practices` is installed when the target OLAP is ClickHouse (default). If missing, stop and instruct the user:

```bash
npx skills add clickhouse/agent-skills
```

2. Confirm `rill` CLI is on PATH. If missing, stop and instruct the user to install Rill before continuing.
3. Do not write any files until the prerequisite gate is satisfied.

## 2. Parameter Checklist (Required Before Any File Write)

Fill in known values from the user request, then ask ONE consolidated follow-up only for fields that materially affect correctness. Use the defaults column when the answer is non-critical.

| Field | Description | Default |
|---|---|---|
| `source_uri` | Path/URI or warehouse table | (required, user supplied) |
| `source_format` | `parquet` \| `csv` \| `json` \| warehouse table | infer from extension |
| `source_connector` | `s3` \| `gcs` \| `azure` \| `https` \| `bigquery` \| `snowflake` \| `postgres` \| `mysql` \| ... | infer from URI scheme |
| `olap_connector` | `clickhouse` \| `duckdb` | `clickhouse` |
| `model_name` | snake_case model identifier | derived from URI leaf |
| `event_time_column` | Column to use as the time grain | required for time-partitioned data; ask if not inferable |
| `partition_grain` | `day` \| `hour` | `day` |
| `dev_partition_scope` | How to narrow partitions in dev (`recent_N_days` or a `dev:` glob override) | most recent 2 daily partitions |
| `refresh_cron` | Refresh cadence | `"0 */3 * * *"` |
| `prod_ttl_policy` | Hot/cold TTL for prod | `INTERVAL 1 HOUR TO VOLUME 's3_cached'` |
| `dev_ttl_policy` | TTL for dev | `INTERVAL 30 DAY` |

Always print the filled checklist in `## Findings` before writing files.

## 3. Connector Resolution / Creation (Before Schema Discovery)

Connectors must exist before any `rill query` runs against the source or the OLAP target.

1. Read `rill.yaml`. If missing, write it (see §4).
2. Inspect existing `connectors/*.yaml`.
3. If a connector matching `source_connector` (and `clickhouse` when needed) exists, reuse it.
4. Otherwise hand off to `rill-connector` to author the missing connector resource(s):
   - Source connector with credentials sourced from `.env` (never inline secrets).
   - `clickhouse` connector when `olap_connector: clickhouse`. Skip this when `olap_connector: duckdb` (Rill provides a managed DuckDB automatically).

Document every connector touched in `## Applied Changes`.

## 4. `rill.yaml` Defaults

Write or update `rill.yaml`. The only required line is `olap_connector`; `compiler` is deprecated and should be omitted on new projects (see `runtime-rillyaml.md`).

```yaml
olap_connector: clickhouse   # or `duckdb` when explicitly requested
# Optional: display_name, description, env defaults, mock_users
```

The string `clickhouse` here must match the `name` of the connector YAML created in §3.

## 5. Source Schema Discovery (Required Before Output Columns)

The output schema must mirror the raw schema. Run discovery against **managed DuckDB** (always available, no credentials required beyond what the source connector defines) rather than ClickHouse, so this step works regardless of OLAP target.

- **Object storage Parquet** (`s3://`, `gs://`, `azure://`, `https://`):
  ```bash
  rill query --local --path . --connector duckdb --sql \
    "DESCRIBE SELECT * FROM read_parquet('<source_uri>') LIMIT 0"
  ```
  Substitute `read_csv_auto(...)` / `read_json_auto(...)` for CSV/JSON.
- **Warehouse table** (`bigquery`, `snowflake`, `postgres`, `mysql`):
  Use the connector's `information_schema` query or `SELECT * FROM <table> LIMIT 0` via `rill query --connector <warehouse>`.

Record the inferred raw schema verbatim — Rill needs the **exact column list and types** to populate the structure argument of `s3(...)` and the `output.columns` DDL. Type rules for the output mapping live in §6.

## 6. Model Generation Defaults

The model file lives at `models/<model_name>.yaml` and follows this canonical shape. Treat this as the **golden template**; deviate only when checklist evidence requires it.

See `templates/clickhouse_incremental_model.yaml` for the full annotated reference.

Required defaults:

- `type: model`
- `materialize: true`
- `incremental: true`
- `change_mode: patch`
- `refresh.cron` from checklist
- `partitions_concurrency: 4`
- `timeout: 24h`
- `retry` block with `attempts: 5`, `delay: 3m`, `exponential_backoff: true`, and the standard transient-error allowlist (see template).
- `partitions.glob` pointing at the source layout, using `partition: directory` for day-directory layouts (Hive-style `year=/month=/day=` or date-named dirs). Avoid `transform_sql` unless the path genuinely requires regex extraction.
- A `dev:` override that narrows `partitions.glob.path` to a recent slice (idiomatic Rill — see `runtime-model.md` "Dev partitions"). Prefer narrowing by time range over `LIMIT`. Default scope: the most recent 2 daily partitions.
- Add `partitions_watermark` only when the source path itself does not encode a usable time and you must derive one (see `runtime-model.md` "Partitions").
- Use `{{ .partition.uri }}` (or `{{ .partition.path }}`) inside `sql:` — these are Rill-provided per-partition variables.

Output block (`output:`) requirements:

- `connector: clickhouse`
- `incremental_strategy: partition_overwrite`
- `partition_by: toYYYYMMDD(<event_time_column>)`
- `primary_key`: subset of `order_by`, sized for filter alignment.
- `order_by`: required for materialized ClickHouse tables; include time first, then highest-selectivity dimensions.
- `ttl`: dev/prod split using `{{ if dev }} ... {{ else }} ... {{ end }}`.
- `table_settings: deduplicate_merge_projection_mode = 'rebuild'`.
- `columns`: full DDL listing, mirroring the raw schema with these type rules:
  - String dimensions used as dashboard filters → `LowCardinality(String)`.
  - High-cardinality identifiers (`*_id`, URLs, names with >10k uniques) → `String` / `Int32` / `Int64`.
  - `Array(String)` filters → `Array(LowCardinality(String))`.
  - Pre-decimal numeric measures → narrowest safe `UInt32`/`UInt64`/`Float32`/`Float64` `CAST` in the inner `SELECT`.
- `MATERIALIZED` columns for any expression repeatedly computed at query time (rollup flags, derived revenue, derived RPM).

### 6.1 SKIP Index Sizing (Cite `clickhouse-best-practices`)

Run a 100k-row cardinality sample against the source (or against the materialized table once an initial load exists) and emit one `INDEX` per metrics-view dimension. Apply this matrix exactly:

| Position | Observed cardinality | Index type |
|---|---|---|
| In `order_by` | ≤ 200 | `set(5× observed)` |
| In `order_by` | 200–1000 | `minmax` |
| In `order_by` | > 1000 | `bloom_filter(0.01)` |
| Not in `order_by` | ≤ ~5000 | `set(5× observed)` |
| Not in `order_by` | > ~5000 | `bloom_filter(0.01)` |
| `Array(...)` column | any | `set(5× observed)` |

`GRANULARITY 1` for `set`/`minmax`; `GRANULARITY 4` for `bloom_filter`. Skip expression-only dimensions.

Always include the cardinality-sample provenance as a comment block above the `INDEX` lines, e.g.:

```sql
-- Indexes sized from 100k-row cardinality sample (run YYYY-MM-DD):
--   ...
```

### 6.2 Projections

Add projections only when supported by likely dashboard queries:

- `max___load_time_projection` for cache-key probes and dashboard time-range probes.
- One time-series projection grouped by `(<event_time>, deal_id)` (or your equivalent rollup key).
- One default-dimension projection grouped by `order_by` time + dimension set.
- Additional projections per common filter cluster.

### 6.3 Inner `SELECT` (`sql:` Block)

- Read the source via `s3(...)`, `gcs(...)`, `azureBlobStorage(...)`, `url(...)`, or warehouse table function.
- Pass the **explicit raw schema** as the structure argument (verbatim from §5).
- Cast each numeric to its narrowest safe ClickHouse type.
- Apply `SETTINGS input_format_parquet_allow_missing_columns = 1` when reading Parquet.
- Use `{{ .env.<key> }}` for credentials (never hard-code).
- For schema drift across partitions (e.g. column added on a known date), add a `transform_sql` to `partitions.glob` that emits a `schema_version` column, then branch in `sql:` with `{{ if eq .partition.schema_version "..." }} ... {{ end }}`. Avoid this unless drift is real and unavoidable.

## 7. DuckDB Variant

When `olap_connector: duckdb`:

- Drop the ClickHouse-specific `table_settings`, `MATERIALIZED` ClickHouse columns, SKIP `INDEX` lines, projections, and `output.columns` DDL from the `output:` block (DuckDB infers the schema).
- Keep `incremental: true`, `partitions.glob`, daily partitioning, and the dev `partitions` override.
- Use `read_parquet(...)` / `read_csv_auto(...)` instead of `s3(...)`.
- `output.connector: duckdb`; `incremental_strategy: partition_overwrite` (default for partitioned models) — fall back to `merge` only when partition_overwrite is not applicable; avoid `append` unless reruns are guaranteed not to happen.
- Lower `partitions_concurrency` (1–2) for local dev to avoid saturating a developer laptop.

## 8. Verification Loop

After approved file writes:

```bash
rill start . --no-ui --no-open --verbose --log-format json 2>&1 | tee /tmp/rill-no-ui.log
```

Then run, in order. The ClickHouse table name may differ from the model name when `output.table` is set or when Rill stages tables — read the actual table from the model YAML (or `SHOW TABLES`) before substituting `<ch_table>`.

1. `rill query --local --path . --connector <olap> --sql "SHOW TABLES"` — confirm materialization and capture the actual `<ch_table>` name.
2. `rill query --local --path . --connector clickhouse --sql "SELECT partition, count() AS parts, sum(rows) AS rows FROM system.parts WHERE active AND table='<ch_table>' GROUP BY partition ORDER BY partition DESC LIMIT 20"` — confirm partition shape (ClickHouse only).
3. `rill query --local --path . --connector <olap> --sql "SELECT count() FROM <ch_table>"` — confirm row counts match the dev partition scope.
4. `rill query --local --path . --connector clickhouse --sql "SELECT name, type FROM system.data_skipping_indices WHERE table='<ch_table>'"` — confirm SKIP indexes present (ClickHouse only).

Re-run with raised `--limit` only when `dev` partition data is insufficient to validate evidence (see `rill-clickhouse` §6).

## 9. Approval Gate

1. Print the parameter checklist and the proposed file list **before** writing.
2. Print the proposed model YAML (collapsed) and connector YAML.
3. Pause for explicit user approval. Do not write any file until approved.
4. After approval, apply the minimal set of changes and run §8 verification.

## 10. Required Output Sections

Use exactly these section headings in the response:

- `## Parameter Checklist`
- `## Rules Checked`
- `## Findings`
- `## Proposed Plan`
- `## User Approval Status`
- `## Applied Changes`
- `## Verification Results`

## 11. Citation Requirements

- Cite each Rill rule by filename and source URL (from `rilldata/rules/*`).
- Cite each ClickHouse best-practice rule by rule name (e.g. `schema-pk-plan-before-creation`, `skipping-indexes`).
- Cite the cardinality-sample date and row count used to size SKIP indexes.

## 12. Red Flags — STOP and Re-check

- Writing model YAML before §5 schema discovery → STOP, run discovery first.
- Running `rill query` against the source before §3 connector creation → STOP, create connectors first.
- Output `columns` block missing any raw column → STOP, mirror the full raw schema.
- No dev partition narrowing (`dev:` override on `partitions.glob.path`, or equivalent) → STOP, add it.
- Using `transform_sql` with regex when a plain `partitions.glob` would work → STOP, simplify.
- SKIP indexes added without a cardinality sample comment → STOP, sample first.
- Credentials inlined in `sql:` → STOP, move to `.env` and reference via `{{ .env.<key> }}`.
- `output.order_by` missing on a materialized ClickHouse model → STOP, fix.
- Skipped approval gate → STOP, revert and request approval.
