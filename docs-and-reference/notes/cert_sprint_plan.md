# Cert sprint plan: 1-8 Dec 2026

dbt Analytics Engineering Certification (dbt Core 1.11). Written 1 Dec, after M4 closed.

**Proposed exam day: Tue 8 Dec, morning slot** (STATE had Mon 7 Dec; confirm when booking).

## Outline

- Plan: [Exam facts](#exam-facts) · [Topic map and scoreboard](#topic-map-and-scoreboard) · [Daily plan](#daily-plan) · [Extra topics](#extra-topics-from-a-passers-post-added-1-dec) · [Rationale](#rationale) · [Baseline setup](#baseline-re-take-tue-1-dec) · [Gate](#gate-decide-fri-4-dec) · [Practice sources](#practice-sources) · [Drill format](#drill-format-about-75-min) · [Rules](#rules)
- Results: [Drill log](#drill-log) (grows daily; newest at the bottom)
  - [Tue 1 Dec: baseline](#tue-1-dec-baseline-125--20)
  - [Wed 2 Dec: Drill 2](#wed-2-dec-drill-2-d1--documentation-165--20)
  - [Thu 3 Dec: Drill 3](#thu-3-dec-drill-3-official-topics-1675--19)
  - [Fri 4 Dec: Topic 01 drill](#fri-4-dec-topic-01-drill-25--28)

## Exam facts

Source: the official study guide PDF, "updated for dbt Core 1.11", read 3 Dec (text extracted from my downloaded copy, pages 1-16 of 22).

| Label | Item |
| --- | --- |
| Fact | 65 questions, 2 hours, online proctored, pass at 65% or higher, $200 (each retake too), English and Japanese, valid 2 years, not open book. |
| Fact | Scoring: 1 point per correct answer, all questions weighted equally. An undisclosed number of unscored questions is mixed in and cannot be told apart. |
| Conflict | Study guide p.4 says reschedule or cancel on Talview without penalty up to 24 hours before the exam, no refund for no-shows. The Talview payment page (seen 3 Dec) says rescheduling "may incur a fee depending on how close it is to your scheduled slot" and cancellation "may be eligible for a partial refund", fees subject to change. Treat the payment page as the stricter, more current one: assume rescheduling can cost money. Pay first, then book the slot. |
| Fact | Formats listed: multiple-choice, fill-in-the-blank, matching, hotspot, build list, DOMC. The guide says its samples do not show every format. The 9 samples I read are all multiple-choice. |
| Fact | **7 topics, no percentage weights are published in the guide.** 01 Developing and optimizing dbt models; 02 Managing dbt models governance; 03 Debugging data modeling errors; 04 Troubleshooting and optimizing dbt pipelines; 05 Implementing dbt tests; 06 Implementing and maintaining external dependencies; 07 Leveraging the dbt state. |
| Fact | Documentation is **not** its own topic in 1.11. Only trace: "commands such as build, run, test, docs, show, snapshot, and seed" under 01. Exposures sit under 06. |
| Hypothesis | Multiple select (pick 2-3, count stated) appears on the exam: third-party source only. |
| Unverified | A pasted cheat sheet (source unknown, 3 Dec) lists 8 topics with weights (29/18/13/12/10/8/6/4). It does not match the 7 topics above and the official guide gives no weights, so ignore its numbers. |
| Unknown | How many questions each topic gets. Since all questions weigh the same and no weights exist, treat topic 01 (longest sub-topic list, 14 items) as the biggest by list length only. |

### Topic outline (official, 1.11)

| # | Topic | Sub-topics (short) |
| --- | --- | --- |
| 01 | Developing and optimizing models | raw object dependencies; core materializations; modularity and DRY; `build`, `run`, `test`, `docs`, `show`, `snapshot`, `seed`; clean DAGs; configs in `dbt_project.yml`; packages; Python models; `grants`; snapshots in YAML; optimal incremental strategy; `--empty`; `--sample`; microbatch |
| 02 | Governance | contracts; versions and deprecation; constraints in YAML |
| 03 | Debugging | logged errors; compiled code; `.yml` compilation errors; fix and test before merging; behavior flags |
| 04 | Pipelines | failure points in the DAG; `dbt clone` |
| 05 | Tests | generic, singular, custom, custom generic, unit tests; testing assumptions; tests in the workflow |
| 06 | External dependencies | exposures; source freshness |
| 07 | State | state and state selection; `dbt retry` |

Sample questions in the guide touch: test `where` on incremental data, incremental fit (append-only, large), `git pull`, `ref()` vs `source()` for build order, sources per database+schema, `1+my_model`, `--empty` with a unique test passing, check constraint + contract needing `data_type`, and `build` skipping a model after a failed test.

## Topic map and scoreboard

Where each module sits in the 7 official topics (my mapping, 3 Dec). Study and drill per topic, not per module.

| Exam topic | Comes from |
| --- | --- |
| 01 Develop and optimize | M2 (materializations, incremental, snapshots, `--empty` / `--sample`), Jinja and macros, packages, Python models, `grants`, docs commands |
| 02 Governance | M4 |
| 03 Debugging | scattered: `compiled` vs `run`, compile vs database errors, `execute`, YAML errors |
| 04 Pipelines, 07 State | M3 |
| 05 Tests, 06 External deps (exposures, freshness) | M1 |

Scores per topic. 2-5 questions per topic is a gap signal, not a measurement. Baseline had "Documentation" as its own domain; the 1.11 guide does not, so it is folded into 01 here. AI-written questions, none counts toward the gate.

| Topic | My notes (folder, file) | Baseline 1 Dec | Drill 2 (2 Dec) | Drill 3 (3 Dec) | Repeated misses / next |
| --- | --- | --- | --- | --- | --- |
| 01 Develop | • M2: `dbt-materialization-reading.md` ("My notes" at the top, "Lessons from running it myself")<br>• M2: `dbt-snapshots-scd-reading.md`<br>• M2: `incremental_proof.md`<br>• M2: A3 pages 1-5<br>• M0 Jinja: A3 pages 1-3 | 1.5 / 7 | 14.5 / 17 | 5.75 / 6 | Incremental without `unique_key` (fixed 3 Dec); Python models; `dbt show`; selector syntax |
| 02 Governance | • M4: `dbt-governance-reading.md` ("My notes" at the top)<br>• M4: `m4_action_items.md` | 2 / 2 | (none) | 2 / 2 | Light review only |
| 03 Debugging | • Scattered, no single file yet<br>• M0 Jinja: A3 page 3 (phases, `execute`)<br>• M2: `dbt-materialization-reading.md`, "Lessons from running it myself" (compiled vs run vs `run_results`) | 1 / 2 | 1 / 2 | 1 / 2 | `compiled` vs `run`, compile vs database error, debug order (diagnose before fixing), `run_query` at compile |
| 04 Pipelines | • M3: `dbt-ci-cd-reading.md` ("My notes" at the top)<br>• M3: `dbt-state-defer-clone-reading.md` ("My notes" at the top)<br>• M3: A3 pages 1-4 + appendix<br>• M3: `m3_action_items.md`<br>• M3: `evidence - ci runner/` | 2 / 2 | 1 / 1 | 2 / 2 | Strong on exam-style questions |
| 05 Tests | • M1: A3 pages 01-04 and 07 (png/html)<br>• M1: `m1_action_items.md` ("Personal Response M1")<br>• M1: `m1_testing_strategy.md` | 2.5 / 3 | (none) | 2.5 / 3 | **Custom generic test needs no package** (missed baseline Q11 and Drill 3 Q17) |
| 06 External deps | • M1: A3 pages 05-06 (freshness)<br>• M1: `m1_action_items.md`<br>• M4: `dbt-governance-reading.md` (exposures) | 1.5 / 2 | (none) | 1.5 / 2 | **Freshness syntax** (`warn_after`/`error_after`/`loaded_at_field`; missed 3 Dec) |
| 07 State | • M3: `dbt-state-defer-clone-reading.md` ("My notes" at the top)<br>• M3: A3 pages 1-4 | 2 / 2 | (none) | 2 / 2 | Strong on exam-style questions |

Priority from this table: 05 + 06, then 03, then 01 (largest list of sub-topics), then light review of 02, 04, 07.

**M3 (topics 04 + 07) caveat:** 4 / 4 on exam-style questions in three drills, but the 1 Dec clone/defer check was 3 / 5 (a parent already in `dev` is not deferred unless `--favor-state`; defer never creates parent tables). Exam-style is strong; the finer defer/clone details are not yet solid.

## Daily plan

| Day | Objective | Morning core | Afternoon drill (after Dzuhur) | Done when |
| --- | --- | --- | --- | --- |
| Tue 1 Dec | Baseline and M4 gaps | (done: M4) | **Baseline re-take, 20 questions** (see below), review misses, then **Drill 1: governance** (5 shaky points and model access, short form) | Score out of 20 recorded; shaky points explained without notes |
| Wed 2 Dec | Largest domain: develop and optimize | Read the study guide topic list and domain weights. Check slots and policy, then book | **Drill 2: D1.** Materializations, incremental, microbatch, snapshots, `--empty` / `--sample`, grants, Python models, packages | `--empty` run once for real; misses logged |
| Thu 3 Dec | First measurement | Practice test 1: full length, timed. Review every miss against the docs | **Drill 3: state and pipelines (D7, D4).** `state:`, `result:`, defer, clone, retry, skip behaviour, exit codes, hooks | Score per domain recorded |
| Fri 4 Dec | Gate | Practice test 2, different source or set. Review misses | **Drill 4: tests, debugging, external deps (D5, D3, D6),** weighted to what the two tests missed. Then go / no-go | Decision written in `STATE.md` |
| Sat 5 Dec | Light review | Max 90 min: re-read the miss log, 10 mixed questions. No new topics | none | Stopped on time |
| Sun 6 Dec | Off | none | none | No study |
| Mon 7 Dec | Warm and calm | Max 2 h: miss log. System check, ID, network, quiet room | none | Check passes; stop by Dzuhur |
| Tue 8 Dec | Exam | Sit the exam | none | Submitted |

## Extra topics from a passer's post (added 1 Dec)

Source: [Nabil Khamassi's LinkedIn post](https://www.linkedin.com/posts/nabil-khamassi_certified-from-dbt-analytics-engineering-activity-7458664694250115073-bUO7), pasted by me. It lists 8 domains, including a separate documentation domain.
**Unknown:** whether that list matches the v1.11 blueprint (Domain 6 repeats bullets from Domain 5, and the version is not stated in the pasted text). Check it against the official study guide on Wed. Cover these either way:

| Topic | Where |
| --- | --- |
| Model access: `public`, `protected`, `private`, groups | Drill 1 (Tue) |
| Documentation, grants, Python models, packages (first check) | Baseline Part B (Tue) |
| Docs: `docs generate` / `serve`, source, table and column descriptions, doc blocks, `persist_docs`, lineage from `ref()` / `source()` | Drill 2 (Wed) |
| Git in the development lifecycle; DRY, modularity, clean DAG | Drill 2 (Wed) |
| Combining `state:` and `result:` selectors; errors from integrated tools | Drill 3 (Thu) |

## Rationale

- **Baseline today:** redirects Wed to Fri a day earlier and makes Wed lighter. Moved up from 3 Dec.
- **Governance same day:** it is fresh and `STATE.md` already lists the shaky points. If tired, move it to Wed morning.
- **D1 on Wed:** it covers the most ground (judged from the topic list, not from official weights).
- **State and pipelines on Thu:** D4 scored 0/2 and D7 0.5/2 at baseline.
- **Tests on Fri:** studied first (M1), so recall may have faded; the two practice tests show how much.
- **Mon is for logistics, not learning:** cramming after the day off adds noise.
- **Tue over Mon:** one working day after Sunday to check setup without studying on Sunday.

## Baseline re-take (Tue 1 Dec)

20 questions, closed book, one at a time, own words plus confidence 1-3, about 30 min. Corrections only after the last one. Do not open `m0_results_and_feedback.md` or notes first.

One score out of 20, with a per-domain breakdown.

| Questions | Content |
| --- | --- |
| 1-16 | The 16 questions from M0 (D1 3, D2 2, D3 2, D4 2, D5 3, D6 2, D7 2) |
| 17-20 | 4 new: 2 documentation, 2 D1 topics not touched yet (grants, Python models or packages) |

It is a gap finder, not an exam simulation: the mix does not follow official weights (Unknown). The score is not compared directly with the M0 result (3.5/16, mostly blank answers), and it is likely inflated on questions 1-16 because the corrections were read before. It does not count toward the gate.

## Gate (decide Fri 4 Dec)

- **Go:** both practice tests at 75% or higher (49 of 65).
- **No-go:** move the exam one week (14 or 15 Dec). Not a failure; OMSA starts 11 Jan 2027.
- AI-written questions (this repo's drills, the AE Cert Hub bank) do **not** count toward the gate. They teach; they do not measure. Some can be wrong.

## Practice sources

- Official study guide sample questions: <https://www.getdbt.com/dbt-assets/certifications/dbt-certificate-study-guide-version-1-11>
- Open Exam Prep (free, some questions may predate 1.11): <https://open-exam-prep.com/practice/dbt-analytics-engineering>
- Udemy v1.11 practice tests (paid, optional): <https://www.udemy.com/course/dbt-analytics-engineering-certification-practice-tests/>

## Drill format (about 75 min)

1. Explain-back, closed book (15 min).
2. 10 questions, one at a time, answer plus confidence 1-3 (30 min).
3. Fix the misses: docs or a real command in the repo (20 min).
4. Log each miss in one line: topic, wrong belief, corrected model (10 min).

## Rules

- Stop around 15:00. No night study, no early-hours start.
- Sleep under 7 h two days in a row: drop that day's drill.

## Drill log

One entry per drill: score, miss log, follow-ups. Add each new entry at the bottom and link it in the Outline.

### Tue 1 Dec: baseline (12.5 / 20)

20 questions, closed book. Questions 1-16 rebuilt from the M0 notes; 17-20 new. Graded by Claude (half points allowed). Not a gate score.

#### Score by domain

| Domain | Questions | Score |
| --- | --- | --- |
| D1 Develop and optimize | 1, 2, 3, 19, 20 | 1 / 5 |
| D2 Governance | 4, 5 | 2 / 2 |
| D3 Debugging | 6, 7 | 1 / 2 |
| D4 Pipelines | 8, 9 | 2 / 2 |
| D5 Testing | 10, 11, 12 | 2.5 / 3 |
| D6 External dependencies | 13, 14 | 1.5 / 2 |
| D7 State | 15, 16 | 2 / 2 |
| Documentation | 17, 18 | 0.5 / 2 |

Full marks: 4, 5, 7, 8, 9, 10, 12, 14, 15, 16.

#### Miss log

| Q | Score | Gap | Corrected model |
| --- | --- | --- | --- |
| 1 | 0.5 | No `unique_key` | Incremental + `is_incremental()` filter with a lookback of at least 2 days (3 gives a buffer) + `unique_key` with merge. A lookback re-reads rows, so without a key they are duplicated. |
| 2 | 0 | Flag unknown | `--sample` builds on a time-based slice of real data (inputs need `event_time`). `--empty` builds with zero rows to check SQL and schema. |
| 3 | 0 | `check` vs `timestamp` (confidence 2) | Use `timestamp` when a reliable `updated_at` exists. Use `check` when it does not: dbt compares the `check_cols` values. Not about business filtering or freshness. |
| 6 | 0 | **Wrong with confidence 3** | `target/compiled/` = the rendered `select`. `target/run/` = the statement actually sent (`create table as`, `merge`). |
| 11 | 0.5 | Construct missing | Custom generic test: `{% test assert_non_negative(model, column_name) %}` returning bad rows, in `tests/generic/` or `macros/`. No package needed. |
| 13 | 0.5 | Thresholds missing | `freshness:` with `warn_after` and/or `error_after` (`count`, `period`), plus `loaded_at_field` (some adapters can use metadata). |
| 17 | 0 | Commands | `dbt docs generate` builds the artifacts (including `catalog.json`); `dbt docs serve` hosts the site locally. |
| 18 | 0.5 | Syntax | In a `.md` file: `{% docs order_status %} ... {% enddocs %}`. In YAML: `description: '{{ doc("order_status") }}'`. |
| 19 | 0 | Grants confused with access | `grants` config (`{'select': ['reporter']}`) in the model, YAML, or `dbt_project.yml` gives warehouse privileges. `access` (public / protected / private) only controls which dbt models may `ref()` a model. |
| 20 | 0.5 | File name | Packages go in `packages.yml` (or `dependencies.yml`), then `dbt deps`. Not `dbt_project.yml`. |

#### Small notes on full-mark answers

- Q5: add `latest_version`. Keep it on v1 while consumers pin and test v2, because raising it moves every unpinned `ref()`.
- Q10: data tests are generic or singular.
- Q14: an exposure does not warn by itself; you see impact through lineage and `+exposure:` selection.

#### Follow-up: why not raise `latest_version` to 2 at release?

- My answer: downstream would error right away; without `latest_version`, dbt resolves to the newest version (v2).
- Right: with no `latest_version`, the highest version number wins, so unpinned `ref()`s go to v2.
- Sharper: only **unpinned** refs move; refs pinned with `v=1` are unaffected. Moved refs break only if they depend on what changed (for example a renamed column). Keeping `latest_version: 1` makes v2 a prerelease that consumers test by pinning `v=2`.

### Wed 2 Dec: Drill 2, D1 + documentation (16.5 / 20)

20 questions, closed book, one at a time, answer plus confidence 1-3. Mix: 10 single choice, 5 multiple select, 2 matching, 1 build list, 2 fill-in. Graded by Claude. AI-written and on topics studied the same day, so it is a gap finder, not comparable with the baseline (D1 1/5) and not a gate score.

#### Miss log

| Q | Answer (conf) | Corrected model |
| --- | --- | --- |
| 1 | A (3) | `merge` without `unique_key` does not error: it behaves like append, so a lookback re-reads old rows and duplicates them. Same bug as `dim_restaurant` (297,082 rows) and baseline Q1. |
| 14 | A (3) | `execute` is already true at compile, so `run_query` hits the warehouse on `dbt compile`. Compile is not "no warehouse". |
| 18 | D (2) | Python models support only `table` and `incremental`. Already in my A3 p1: recall problem, not a notes gap. |
| 19 | A, D, E (2) | Correct: A, C, D. Microbatch needs `event_time`, needs no `is_incremental()` block (in my M2 notes), backfills with `--event-time-start/-end`. Not tied to `merge`; the per-batch mechanism varies by adapter (Hypothesis, docs not checked). |

Q10: concept right, but the folder is `target/compiled/` (I wrote "compile"). Spelling counts on fill-in.

#### Correct but shaky (review anyway)

| Q | Topic | Why |
| --- | --- | --- |
| 17 | Hooks: `on-run-end` vs `post-hook` | conf 1, guessed from the name. Material: A3 Jinja p3, "Hooks" box. |
| 7 | `grants` config | conf 1 on the grants statement. Try one `grants` on a real model. |
| 6 | Doc block syntax | conf 2, by elimination. |
| 12 | Microbatch (matching) | conf 1. |

#### Patterns

- Two wrong at confidence 3 (Q1, Q14): the dangerous kind. Q14 shows the "compile never touches the warehouse" belief is still there.
- Q18 and Q19 are already correct in my own notes: recall, not understanding.

#### Follow-ups

- [ ] Test `run_query` at compile: a macro that logs `run_query('select count(*) ...')`, then `dbt --debug compile -s <model>` and find the query in the output or `logs/dbt.log`. Not tested yet (Hypothesis). My compile of `fact_order` on 3 Dec had no `run_query`, so it did not prove anything.
- [x] Q1 reproduced (3 Dec): removed `unique_key` from `fact_order_v2`, `dbt run` green, 10,132,292 rows vs 10,000,000 distinct `order_id` (132,292 duplicates). `dbt run` skips tests; the `unique` test only catches it on `dbt test` / `build`. Notes in `M2 - Materialization/dbt-materialization-reading.md`, "Lessons from running it myself".
- [ ] Restore `unique_key` in `fact_order_v2.sql`, `dbt run -s fact_order --full-refresh`, check `n = d`.
- [ ] Re-read the Q1 miss against `unique_key` in A3 p2.
- [ ] One real `grants` config; re-read hooks box (A3 Jinja p3).
- [x] `dbt docs generate` and `dbt docs serve` run once for real (2 Dec).
- Next drill: follow the real exam composition (weights from the study guide), not topics just learned. Needs the study guide read first.

### Thu 3 Dec: Drill 3, official topics (16.75 / 19)

20 questions in the official format (scenario multiple-choice, multiple select, fill-in, matching, build list, DOMC, a text hotspot), spread over the 7 official topics, topic 01 heaviest. Closed book, answer plus confidence. **Q3 voided:** my question was flawed (the error `'stg_order' is undefined` is a Jinja undefined name, not a missing `ref()` model). Graded by Claude. Not a gate score.

#### Miss log

| Q | Topic | Answer | Corrected model |
| --- | --- | --- | --- |
| 6 | 06 | `warn_if`/`error_if`, `dbt source --freshness`, column unknown | `warn_after: {count: 12, period: hour}`, `error_after: {count: 24, period: hour}`, `loaded_at_field: _loaded_at`, command `dbt source freshness`. `warn_if`/`error_if` belong to tests (row counts). |
| 11 | 03 | e, a, b, c, d (conf 3) | Order: E, B, C, A, D. Diagnose first (read output, compile, run compiled SQL in the warehouse), then fix, then re-run. |
| 13 | 01 | 2-e | `dbt show` previews a model or inline query without materializing it (c). `docs generate` writes `catalog.json`. |
| 17 | 05 | C + D | Correct: A + C. A custom generic test needs no package. Same miss as baseline Q11. |

Q14: line 12 right (confidence 1): `to:` and `field:` must be nested under `relationships:`. Q3: compile error vs database error.

#### Patterns

- Confidence 1 answers were all right (Q14, Q15, Q19); the confident misses were Q11 and Q13 (2-e). Distrust the answer that feels certain.
- Repeated: custom generic test (baseline Q11, Q17), freshness syntax.
- Strong: 02, 04, 07 on exam-style questions.

#### Follow-ups

- [ ] Freshness: add `loaded_at_field` and `warn_after`/`error_after` to one real source, run `dbt source freshness`.
- [ ] Write one custom generic test in `tests/generic/` and attach it to a column (no package).
- [ ] Restore `unique_key` in `fact_order_v2.sql`, `dbt run -s fact_order --full-refresh`, check `n = d`.
- [ ] Optional: `result:error+ --state prev_run/` and `--sample="3 days"` on the repo (syntax from memory, Hypothesis).


### Fri 4 Dec: Topic 01 drill (25 / 28)

Topic 01 only (Part A: 13 / 15, Part B: 12 / 13), plus a 5-question Python models mini-drill (4 / 5). Closed book, one question at a time, answer plus confidence 1-3.

#### Miss log

| Part / Q | Sub-topic | Answer (conf) | Corrected model |
| --- | --- | --- | --- |
| Part A Q10 | Packages | `A` (1) | Package macros require the package namespace prefix: `{{ dbt_utils.generate_surrogate_key(...) }}`. |
| Part A Q12 | `source()` | `stripe.payments` (2) | Question asked for the Jinja expression in `.sql`: `{{ source('stripe', 'payments') }}` (not the compiled SQL output). |
| Part B Q5 | Microbatch | `A, D` (2) | Correct: `A, B`. Microbatch needs `event_time`, needs no `is_incremental()` block, and **supports** partial backfill via `--event-time-start` / `--event-time-end`. |
| Python Q1 | Python models | `A` (1) | Python models execute on the **warehouse compute platform** (Snowpark, Dataproc, Databricks), not on the local machine. |

#### Reminders / notes added
- Added 1-page Python models reference: `docs-and-reference/M2 - Materialization/dbt-python-models-1page.md` (pushed to `main`).
- Added `grants` section to `docs-and-reference/M4 - Governance/dbt-governance-reading.md`.
- Review snapshots (`strategy: check` vs `timestamp`) before Mon 7 Dec practice test.
