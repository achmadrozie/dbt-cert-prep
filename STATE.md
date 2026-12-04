# STATE

Last updated: 2026-12-04

## Update 3-4 Dec
- Read the official study guide: 7 topics, no published weights. Topic scoreboard and drill log are in `docs-and-reference/notes/cert_sprint_plan.md`.
- Drill 3 (3 Dec): 16.75/19. Reproduced the merge-without-`unique_key` duplicates and fixed it (`dev.fact_order` rebuilt, n=d=10M).
- Exam date decision (supersedes the "Next action" below): Mon 7 Dec practice test; if >= 75%, pay and book Thu 10 Dec (Fri 11 fallback). Policy conflict on reschedule/refund noted in the plan.
- Fri 4 Dec: final-round interview. Sat light, Sun off.
- Next drill: Topic 01 (Part A then Part B), to be run in another tool. Context: `docs-and-reference/notes/topic01_drill_handoff.md`.
- Parked: `--sample` unproven in repo (`event_time` was added to `int_order_base.yml` for the test; revert if unused); `run_query` at compile; freshness on a real source; custom generic test; the Daily plan table in the cert plan is stale.

## Where I am
- **M4 Governance closed** (PR #2 merged 1 Dec, CI green): contracts + constraints, versions + deprecation, `--state` breaking-change demo (local), group + private model, one practice exposure. M3 closed (PR #1 merged 27 Nov). Next: M6 cert sprint.
- M1 Testing depth: **done** per Rozie (19 Nov): unit tests, custom generic tests, singular test, where, warn_if/error_if, store_failures, freshness, quiz 12 Nov, testing strategy draft `m1_testing_strategy.md`, commit "m1 submission". The "still to verify" list in `m1_action_items.md` is an old note, not a current gap. Only open item: confirm the testing strategy file location if a PR is wanted.
- M0 baseline: done on 3 Nov 2026. Rough score ~3.5/16 (governance, state, and testing weakest). Details in the Project doc `m0-baseline-scorecard`.
- Unknown: whether PR #0 (README + `profiles.yml.example`) is done.

## Schedule (revised 2026-11-07)
- M1 Testing: 9-13 Nov | M2 Incremental + snapshots: 16-19 Nov | M3 CI/CD + state (DuckDB): 20-26 Nov | M4 Governance: 27 Nov - 1 Dec
- 3-5 Dec: baseline re-take + practice tests. Gate: consistently >=75% before the exam.
- **Exam: Mon 7 Dec 2026.** Sat 5 Dec light review only, Sunday off.
- M5 Airflow parked until after the cert (optional). Case study README + Medium after the exam.

## Cert sprint (planned 1 Dec)
- Daily plan, gate, drill format, and the growing drill log (one file): `docs-and-reference/notes/cert_sprint_plan.md`.
- Proposed, not yet confirmed: exam Tue 8 Dec instead of Mon 7. Gate decision Fri 4 Dec (both practice tests >=75%, else shift one week).

## Next action (just one)
- [ ] Read the official study guide (domain weights, question formats) and book the exam. Still open from Wed morning; the next drill depends on the weights.
- Then Thu 3 Dec: Practice test 1 (plan in `docs-and-reference/notes/cert_sprint_plan.md`). Gate decision Fri 4 Dec.
- Review list from Drill 2 (misses Q1, Q14, Q18, Q19 plus shaky hooks, grants, doc blocks, microbatch): in the Drill log.
- Practice questions written by an AI can be wrong: reproduce or check the docs when one looks odd.
- Sat light/off, Sun off.

## Tonight's plan (Tue 1 Dec, expectation, not a debt if unfinished)
- [ ] Gather A3 pages on Jinja and macros.
- [ ] Gather A3 pages on materializations.
- [ ] Align the materialization pages with the latest notes.
- [ ] Gather notes on incremental.
- [ ] Crystallize clone vs defer: my personal notes vs what actually happened in the implementation.
- [ ] Ngaji.

## Decisions
- 2026-11-21: CI data = small consistent sample, not clone/defer. Reason: "prod" is a DuckDB file on my laptop, so a CI runner cannot reach it (clone = view of `main.X` in the same file). `scripts/make_ci_sample.sql` (run in-memory, never locks `dbt.duckdb`) picks 1000 orders by `hash(order_id)` and filters children by parent keys; output `ci/seeds/*.csv` (~750 KB, 0 orphans). Rehearsal in a clean copy (profile in scratch, sample copied into `seeds/`): `dbt build` PASS=147 ERROR=0 in ~5s. Not covered: edge cases, values at full scale.
- 2026-11-21: Lint = `.sqlfluff` (duckdb, jinja, leading commas, max line 120, excluded ST06/ST07/AL01/AL09/RF04 as style or would change output) + `.sqlfluffignore` (target, dbt_packages, logs, analyses). CI command should be explicit: `sqlfluff lint models tests`. `analyses/` skipped because jinja templater cannot render `audit_helper`.
- 2026-11-19: `core` default materialization changed from `incremental` to `table` in `dbt_project.yml`. Reason: dim_* and fact_order_item inherited `incremental` without `unique_key` or `is_incremental()`, so each run appended all rows again (dim_restaurant doubled to 297,082 rows). Only `fact_order_v2` opts in to incremental in its own `config()`. Rule: dimensions without a reliable change timestamp = table; big append-only facts = incremental; history = snapshot.
- 2026-11-19: The 31 failing relationship tests came from a stale `dim_restaurant` (id `567335` was edited to `567335696969` in an M1 experiment). Fixed by rebuilding; relationship tests pass.
- 2026-11-19: `fact_order_v2` full-refresh + EXCEPT vs v1 = 0/0, 10M rows, 10M distinct order_id (recorded in `incremental_proof.md` section 5).
- Practical: `dbt seed` on 45MB-1.2GB CSVs is very slow (Python/agate), and a Ctrl+Z-suspended dbt keeps the DuckDB lock; the VS Code `dbt lsp` also holds it briefly. CI in M3 must use a small data subset.
- 2026-11-07: One local folder is the source of truth. VS Code, Claude Code, and the Claude app are just windows into it. Medium is a published copy.
- 2026-11-08: Use `dbt-cert-prep` as the new repo root and `dbt-project/` as its dbt project. Copy models and local seeds from `dbt-zomato-explore`; use DuckDB. CSV seeds stay local and are ignored by Git because of their size.
- 2026-11-07: No separate `practice/` folder; practice work = PRs in `dbt-project/`.
- 2026-11-07: Repo files are written in English.

- 2026-11-14: Incremental `fact_order_v2` (merge, 3-day lookback, `on_schema_change = 'append_new_columns'`) proven equal to the full table (EXCEPT 0 vs 0, 10M rows). Details: `docs-and-reference/M2 - Materialization/incremental_proof.md`.
- 2026-11-14: Snapshot `dim_restaurant_scd2` uses `strategy: check` on `restaurant_name, city, rating`. Why `check`: I only care about changes in those 3 columns. Why not `timestamp`: the source file is not updated regularly and has no `updated_at` column.
- 2026-11-14 (open): Model versions (`fact_order` v1/v2) were tried early: `fact_order.yml` has `latest_version: 2`, v2 = `fact_order_v2.sql` (incremental), v1 = `fact_order_v1.sql`. Versions are M4 scope, and M4 expects a real breaking change (column rename, v1 deprecated), while my v2 only changes materialization (no consumer-visible change, so it is not a real use of versions). Options: (a) keep versions config in the M2 PR, (b) move it to M4 and keep M2 to plain incremental. Recommended: (b). Decide when ready; the reading guide stays as a note either way.
- 2026-11-07: Scope tightened. Cert exam moved to 7 Dec 2026; M1-M4 before it; Airflow (M5) parked since the cert does not test it. Exam only goes ahead if practice tests are >=75%, otherwise shift one week.

## Blockers / open questions
- Resolve before M1 Loop A: finish seed/staging/downstream validation and establish the new GitHub remote.
- Check dbt Labs reschedule and retake-wait rules before booking the exam (Unknown).
- dbt repo: GitHub remote exists (`origin` = achmadrozie/dbt-cert-prep); only `main` branch so far. Start using one branch + PR per module from M3.
- Warehouse for this practice project: DuckDB. Only one process can hold `dbt.duckdb` at a time; kill stuck `dbt` processes if a lock error appears.
- Hours: decided 2026-11-07 to run 5 days x 6h (4h morning core + 2h afternoon flex, stop by ~15:00). Saturday off/light, Sunday off. Module dates stay fixed; extra hours = buffer, not extra scope. Tripwire (check every Friday): <7h sleep two days in a row, studying from panic/self-anger, or flex block skipped from exhaustion two days in a row -> drop to 4 days x 4-5h. First checkpoint: Fri 13 Nov.
- OMSA Spring 2027 (class starts 11 Jan 2027): finish the cert before that.

## Short log
- 2026-12-02: Drill 2 done, 16.5/20 (20 questions, mixed formats; gap finder, not gate). Wrong at confidence 3: `merge` without `unique_key` (Q1), `execute` true at compile (Q14). Misses and review list in the Drill log. Also: A3 CI/CD restructured (5 pages) and A3 materialization/snapshots/Jinja extended (Jinja p3 in progress); M2 notes tidied (my notes now at the top of `dbt-materialization-reading.md`, `incremental_proof.md` = proof only, versions stub deleted). Exam formats: 6 listed in the official guide (seen via search summary). Pending local tests: `--empty` with `--defer`, clone on DuckDB (view?), exit code of `dbt clone` with empty selection, data tests on empty tables, `run_query` at compile. Booking and study guide still open.
- 2026-12-01 (late): Clone/defer check 3/5. Correct: clone source and destination, skip vs `--full-refresh`, old rows keep old logic. Missed: a parent already in `dev` is not deferred (unless `--favor-state`); defer never creates parent tables. Recheck both before Drill 2.
- 2026-12-01 (evening): Reviewed clone vs defer. Clarified: clone creates objects under the same name in the target schema; `--defer` only redirects unselected parent refs; incremental runs do not recompute old rows after a logic change; `on_schema_change` has four values. Exercise questions 2 and 3 not done. Stopped to sleep. Other items in tonight's plan can move; next action unchanged.
- 2026-12-01: M4 closed. Exposure added (`depends_on` without `ref()` parses but links nothing). Wrote my own M4 notes; mixed up contract and constraint at first, correct on the retest. Tested a model replacement with `state:modified+ --defer`: builds fine (a practice question said otherwise and was wrong).
- 2026-11-30 (about 04:45-06:00): Loop A and B closed. `fact_order_item` contract green 28/28, forced NULL rejected by the constraint. `--state` showed "breaking change to an enforced contract" (`amount_delta` decimal -> double) while `build` stayed green. Learned: shared column list applies to every version. Still shaky: contract alone (warning) vs contract + versions (error), and the transition steps for a breaking change. Started before 05:00 (watch sleep).
- 2026-11-28: Versions section studied and practised on `fact_order_item` (v1/v2, `latest_version`, alias, mart migrated).
- 2026-11-27 (late afternoon): Loop C done. Hit and fixed: `groups:` typo (silently ignored, gave "private to the '' group"), owner must be an object, `private` on `fact_order` blocked the marts. Versions notes moved into section 2 of the governance guide. Studied past the ~15:00 limit (stopped about 16:35).
- 2026-11-27 (afternoon): M4 started. Reading guide section 1 refined with my questions. Contract on `fact_order` (data types partly typed by me, rest filled by Claude) plus 3 `not_null` constraints. Seen myself: missing `data_type` error, green build 23/23, `city` type mismatch rejected. Open: contract vs constraint placement in YAML was still confusing; recheck on Monday.
- 2026-11-27: Loops C and D done. `ci.yml` + `ci/profiles.yml` live on PR #1 (first PR in the repo; workflow file drafted by Claude, walked through block by block). Runs: green, red at lint, red at build (1 error, 27 skipped), green 147/147; screenshots saved. `dbt retry` tested locally (reran only the failed test). Learned Ctrl+Z suspends and keeps the DuckDB lock (`fg`); the editor's `dbt lsp` also takes the lock. `--empty` not tested. Wanted to give up mid-morning; slowed down to one block at a time and finished.
- 2026-11-25: Back from interview prep. Quiz after the break: MCQ 6/7 (missed `ci.yml` location: `.github/workflows/` at repo root), fill-ins showed the gap: Git carries code, not the manifest (baseline lifecycle), and the order of the five Slim CI stages. Added My notes to both guides (manifest, clone vs build, defer vs clone, baseline lifecycle, five stages, CI maturity ladder, core question of M3). Terminal practice 1 done (manifests are git-ignored); 2 and 3 not done. Tired after the gym; stopped on purpose, no files created for Loop C yet.
- 2026-11-21: Loop B done. Lint passes (commit `cfa7f9a` pushed). Built the CI sample and proved it in a clean simulated runner. Clarified: `target/` is the last run on that machine, a baseline is a frozen copy of prod's manifest; path `/x` vs `./x`; clone idea for CI does not fit DuckDB. Not committed yet: `scripts/`, `ci/`, `dbt-ci-cd-reading.md`.
- 2026-11-20 (later): Loop A closed. Drill 1 done (baseline refreshed with stash, parse, cp, pop; `state:modified` vs `+`; dependencies come from `ref()`, not column names). Clone tested on DuckDB: it creates a view `dev.X = select * from main.X` (no data copied, no SQL run), so the incremental-in-CI use of clone will not work here. Quiz 4/5; missed the two jobs of `--state` (checksum for `state:modified`, address for `--defer`). Personal notes are at the top of `dbt-state-defer-clone-reading.md`; clone notes kept by me. Wanted to quit twice; stopped and kept going in small steps, no decision made.
- 2026-11-20: Compared `state:modified` and `state:modified+`; changed `fact_order_item` selected its downstream mart. Compiled with defer against a manifest pointing to `main`; local `dev` parents won by default, while `--favor-state` resolved them to `main`. Built `prod` successfully and saved its manifest as a new baseline; no nodes selected against that baseline before another code change.
- 2026-11-19 (end of day): M2 closed (incremental proof, snapshot SCD2 proof, `core` default fixed to table). M3 branch + action items + reading guide created. Felt overwhelmed by the state/defer reading late in the day; stopped on purpose. Restart from Loop A, one concept at a time.
- 2026-11-19: Reviewed M2 notes against the plan's "Done when" (runtime table + audit match: met). Listed close-out items above. Added audit_helper recap to `incremental_proof.md` (review found 2 things to fix, see next action). Checked M1 status from `m1_action_items.md`.
- 2026-11-14: M2 mostly done. Incremental proof written; `on_schema_change` learned from a real failure (default `ignore` broke when `delivery_fee` was added; `append_new_columns` fixed it). Snapshot built and SCD2 history checked by me (not re-verified in this session; DuckDB was locked by another process). Tried model versions early (reading guide written). audit_helper: `compare_and_classify_relation_rows` fails on DuckDB, used `EXCEPT` fallback. Lessons: `-s` selects by resource name, not file name; `dbt --no-partial-parse parse` fixes stale-cache errors; editing a seed `id` makes a new key, so edit tracked columns instead.
- 2026-11-08: Migrated the local Zomato dbt project into `dbt-project/`, including models and local seed CSVs. Renamed dbt project/profile, added a safe profile example, and initialized the parent repository. Full DuckDB validation is the next setup step.
- 2026-11-03: Assessment + curriculum, M0 baseline done.
- 2026-11-07: Workspace structure cleanup.
- 2026-11-07: Reviewed AE Readiness docs, tightened scope (exam 7 Dec, M1-M4 first, Airflow parked), moved to 5x6h with tripwires, built `docs-and-reference/dbt-island-map.html` (A3 landscape overview; also published as an artifact). Planning is done; no more setup until PR #1. Reworking dbt testing notes in the Claude app (not yet in the repo).
