# Topic 01 drill: handoff context (for another assistant, e.g. Gemini / Antigravity)

Written 4 Dec 2026. Paste this file as the first message in the new tool. Rozie chats in casual Indonesian-English (gue/lu); files are in English.

## Who and what
- Rozie is preparing for the **dbt Analytics Engineering Certification (dbt Core 1.11)**. The cert is a forcing function toward a Senior Analytics Engineer (remote) role.
- Exam facts (official study guide v1.11): 7 topics, no published weights, 65 questions, 2 hours, pass 65%, $200. Question formats: multiple-choice, multi-select, fill-in-the-blank, matching, hotspot, build list, DOMC. Unscored questions are mixed in.
- Personal gate: two practice tests at >= 75% (49/65) before paying/booking. Plan: practice test Mon 7 Dec, then pay and book Thu 10 Dec.
- Full tracking: `docs-and-reference/notes/cert_sprint_plan.md` (topic scoreboard, drill log).

## Tutor style Rozie wants
- Concept-first: problem, where it fits, analogy, example, when to use / not use.
- When Rozie explains something, evaluate it directly: what is right, slightly wrong, missing, then the corrected model.
- Use Fact / Hypothesis / Unknown labels. Do not claim what you cannot verify. AI-written practice questions can be wrong, so check the docs when a question looks odd.
- Gentle but direct. Rozie is tired today and has a job interview on Fri 4 Dec. Do not push extra study at night. Sunday is off.

## Drill format (Topic 01 only)
- Official-style questions, randomized order, one question at a time. Rozie answers with the choice and a confidence of 1-3 (3 = sure, 1 = guess).
- Include a few fill-in-the-blank, matching and multi-select questions.
- **Part A, 15 questions, 3 per sub-topic:**
  1. raw object dependencies: `source()` vs `ref()`
  2. configs in `dbt_project.yml`
  3. packages (`packages.yml`, `dbt deps`)
  4. Python models
  5. commands and node selection (`build`, `run`, `test`, `docs`, `show`, `snapshot`, `seed`; `+x`, `x+`, `1+x`, space = union, comma = intersection)
- **Part B, about 13 questions, 1-2 each:** core materializations, modularity/DRY, clean DAGs, `grants`, snapshots in YAML, choosing an incremental strategy, `--empty`, `--sample`, microbatch.
- Start only when Rozie says "mulai". Score at the end, list misses, then discuss each miss one at a time (example case + analogy). Log results in `cert_sprint_plan.md` (Drill log + scoreboard).

## Scores so far (Topic 01)
Baseline 1 Dec: 1.5/7. Drill 2 (2 Dec): 14.5/17. Drill 3 (3 Dec): 5.75/6. Overall Drill 2: 16.5/20, Drill 3: 16.75/19.

## Facts Rozie verified hands-on (DuckDB, dbt-duckdb 1.10)
- `merge` without `unique_key` behaves like append: 132,292 duplicate rows out of 10M. Fixed by restoring `unique_key='order_id'` and `--full-refresh`.
- `is_incremental()` is true only if: incremental config, target table exists, it is a table, and no `--full-refresh`.
- `{{ this }}` = the model's own existing relation; used inside `is_incremental()` to find the max timestamp.
- `dbt run` does not run tests. A test is an alarm, not a fence. `dbt build` skips downstream nodes of a failed test.
- Three outputs: `target/compiled/` (select only), `target/run/` (the actual DDL/DML), `run_results.json` (status, timing, adapter_response; read by `dbt retry`).
- Jinja phases: parse, compile, execute. `execute` is True from compile onward (not only in the execute phase). Guard `run_query` with `{% if execute %}`.
- `--sample`: `dbt run` / `dbt build` accept it; `dbt compile` rejects it in 1.10.22. Needs `event_time`. It filters refs to nodes that have `event_time`, inside downstream models. A view reading a non-event_time upstream is not sampled. **Not proven in the repo yet** (Unknown).
- `--empty`: builds zero-row relations; a `unique` test passes on empty tables (official sample question).
- `dbt clone` skips existing relations, so run it before `--empty`.

## Known weak spots (focus extra questions here)
- Source freshness syntax: `freshness: {warn_after: {count: 12, period: hour}, error_after: {...}}` plus `loaded_at_field`, command `dbt source freshness`. Not `warn_if` / `error_if` (those are test thresholds).
- Custom generic tests need no package (a `{% test %}` block in `tests/generic/` or `macros/`).
- `incremental_predicates` must cover the lookback window.
- Microbatch: requires `event_time`; no `is_incremental()`.
- `on_schema_change` has 4 values: `ignore`, `fail`, `append_new_columns`, `sync_all_columns`. Changing model logic does not rewrite old rows.
- Debugging has no single notes file.

## Where notes live (repo)
- `docs-and-reference/M2 - Materialization/dbt-materialization-reading.md` (start at "My notes")
- `docs-and-reference/notes/cert_sprint_plan.md`
- `STATE.md`
