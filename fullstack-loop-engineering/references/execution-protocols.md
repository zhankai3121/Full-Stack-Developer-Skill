# Execution Protocols / 執行協定（TDD・根因除錯・無人值守）

Per-task execution recipes for Loops 3–4, adapted from obra/superpowers
and karpathy/autoresearch (sources at bottom). Follow the steps
literally — none of this needs model taste.
（Loop 3/4 的具體配方——照步驟執行，不靠悟性。）

## TDD per task / 每任務 TDD（Loop 3 預設配方）

Iron law: **no production code without a failing test first.**
（沒有先失敗的測試，就沒有實作碼。）

1. RED — write ONE test for the task's acceptance criterion; run it;
   confirm it fails **for the expected reason**. Passing, or failing for
   the wrong reason → the test is wrong; fix the test first.
2. GREEN — write the MINIMUM code that makes it pass; run; paste output.
3. REFACTOR — clean up while green; rerun after each change.
4. Repeat per behavior until the acceptance criterion is covered.

Hard rules:
- Code written before its test → delete it and restart from RED. No
  "I'll add the test after".
- One behavior per test; the test name states the behavior.
- Hard-to-test surface (UI glue, framework wiring): say so explicitly
  and name the observable check used instead (render + interaction,
  curl + response shape). Silence about it is a gate violation.

Layer fit / 分層適用 — red-green fits logic, API handlers, data
transforms. It does NOT fit everything:
- Migrations: verify forward AND rollback on a copy, row counts
  before/after — not red-green (floor table below).
- UI/styling and third-party boundaries: use the verification floor —
  a faked red-green ritual there is worse than an honest observable
  check.

Manual-mode honesty: strict RED verification needs a runner, so it is
agentic-only. Manual mode = test-first ordering (test shown before
impl; user runs once, pastes both results) — report it as "test-with,
RED unverified", never as strict TDD.

## Root-cause debugging / 根因除錯（Loop 4 診斷的內容）

Iron law: **no fixes without root-cause investigation first.**
（未查根因，不准出修法。）

- Phase 1 Investigate: read the FULL error verbatim; reproduce it;
  trace the failing path from symptom back to cause; state the root
  cause in one sentence.
- Phase 2 Pattern check: grep — does the same defect exist elsewhere?
  one-off or systemic?
- Phase 3 Hypothesis & test: the smallest experiment that confirms the
  cause (a failing test encoding it, a log line, a REPL probe).
- Phase 4 Fix: minimal change at the CAUSE, not the symptom; the Phase 3
  test goes green; nothing refactored "while here".

Thresholds (extends iron rule A5). Counting rule — no taste needed: a
"failed fix" is any attempt that reached verification and failed; the
§Validation log rows ARE the counter, one row per attempt.
- Two CONSECUTIVE failures of the same shape → stop; failure trail;
  change approach (shape matters for this threshold only).
- **Three failed fixes on the same bug, any shapes → the defect is
  architectural: stop patching, reopen Loop 2, revise the doc first.**

## Spike / 探針（架構閘的合法例外）

Some Loop 2 questions are only answerable by code ("does the ORM
support this query shape?", "does the MV3 API permit this flow?").
Design-by-speculation produces confident wrong schemas — spike instead:
- One spike answers ONE named question, written down BEFORE coding.
- Timeboxed (default ≤30 min), on a throwaway branch, never merged;
  delete the code after reading — the ANSWER goes into the feature doc.
- Spike code is exempt from TDD and style rules, and must never be
  promoted to implementation "since it already works".

## Verification floor / 各層驗證底線（低於此不得稱完成）

| Change type | Minimum verification |
|---|---|
| Docs / config / artifacts | read-back: paths and links resolve, budgets kept, no placeholders |
| Logic / API handler | tests green incl. ONE new behavior test, output pasted |
| UI / endpoint / flow | drive the real flow once (run app, curl, load extension); describe what was observed |
| DB migration | backup or dry-run first; forward + rollback verified; row counts before/after |
| Third-party boundary (webhook, OAuth) | one real sandbox call or a contract test — unit doubles alone never count |
| Batch mechanical (N sites) | recount N matches expectation + spot-check 3 random sites |

## Unattended variant / 無人值守變體（選用，非預設）

Default mode keeps human gates. Allowed only when the task has ONE
quantitative metric (benchmark ms, bundle KB, error rate) AND a safe
sandbox (own branch, no prod access, reversible):

1. **Baseline first:** the first run changes nothing — measure and log
   the starting metric.
2. **One idea per attempt**, committed; fixed time budget per attempt
   so attempts stay comparable.
3. **Auto accept/reject:** metric improved AND the full test suite
   still green → keep the commit; anything else (metric flat or worse,
   any test red) → `git reset` to the previous commit. No human in the
   micro-loop. The metric alone never decides — a number can improve
   while correctness regresses.
4. **Append-only ledger**, one row per attempt — kept, discarded, or
   crashed: (attempt, commit, metric, status, one-line description).
   Crash → fix if trivial (typo/import), else log it and move to the
   NEXT idea — discard-and-continue; the run never stalls on one idea.
5. Exit on budget exhausted or user interrupt. The HUMAN gate moves to
   the end: review the ledger + branch diff before anything merges.

Boundaries: never unattended on auth / payments / migrations / data
deletion (ask-first list). Metric gaming — deleting tests, loosening
asserts to move the number — voids the whole run.

## Feature close-out / 功能終章（最後一個任務勾掉後）

Task-level green is NOT feature-done. In order:
1. **Integration pass:** drive the FULL user flow end-to-end once
   (UI → API → DB and back); cross-task interfaces exercised for real,
   not assumed from the doc.
2. **Whole-feature diff review:** producer≠verifier — fresh subagent or
   reviewer walks the diff against the feature doc, both verdicts (spec
   compliance AND code quality). Solo manual mode: self-review next
   day beats same hour.
3. **Write-backs:** lessons → `context.md` §Lessons; §Lessons >20
   entries → distill (promote repeats into Rules, prune the rest).
4. **Archive the feature doc** — move to `docs/loops/done/` (or delete;
   git history keeps it). A shipped design doc left "live" turns into a
   lie as code evolves; living truth = context.md + the code.
5. **Merge** per your branch discipline; solo minimum: squash-merge,
   message links the feature doc.

## Simplicity tie-break / 精簡裁決

Borderline result? Weigh gain against complexity added:
- tiny gain + tens of hacky lines or new special cases → **reject**.
- the same tiny gain from DELETING code → **keep**.
（收益微小＋程式碼變髒＝丟；收益微小＋程式碼變少＝留。）

## Sources / 出處

- obra/superpowers (MIT): test-driven-development, systematic-debugging,
  writing-plans, subagent-driven-development, brainstorming skills.
- karpathy/autoresearch (README states MIT, but repo had no LICENSE file
  as of 2026-07-06): experiment-loop ideas adapted; no text copied.
