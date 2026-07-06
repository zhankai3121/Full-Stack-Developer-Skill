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

Thresholds (extends iron rule A5):
- Same-shape fix fails twice → stop; failure trail; change approach.
- **Three failed fixes on the same bug → the defect is architectural:
  stop patching entirely, reopen Loop 2, revise the design doc first.**

## Unattended variant / 無人值守變體（選用，非預設）

Default mode keeps human gates. Allowed only when the task has ONE
quantitative metric (benchmark ms, bundle KB, error rate) AND a safe
sandbox (own branch, no prod access, reversible):

1. **Baseline first:** the first run changes nothing — measure and log
   the starting metric.
2. **One idea per attempt**, committed; fixed time budget per attempt
   so attempts stay comparable.
3. **Auto accept/reject:** metric improved → keep the commit; else
   `git reset` to the previous commit. No human in the micro-loop.
4. **Append-only ledger**, one row per attempt — kept, discarded, or
   crashed: (attempt, commit, metric, status, one-line description).
   Crash → fix if trivial (typo/import), else log it and move to the
   NEXT idea — discard-and-continue; the run never stalls on one idea.
5. Exit on budget exhausted or user interrupt. The HUMAN gate moves to
   the end: review the ledger + branch diff before anything merges.

Boundaries: never unattended on auth / payments / migrations / data
deletion (ask-first list). Metric gaming — deleting tests, loosening
asserts to move the number — voids the whole run.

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
