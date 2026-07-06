# Agentic Mode / 指揮官模式（在 Claude Code 內運行時讀這份）

How to run the four loops when the AI is an agent with subagents, with a
standard strong model (Opus-class) as the main thread. Adapted from the
`agent-orchestration` skill; if this machine has calibrated local rules
(e.g. `~/.claude/rules/dispatch.md`), those win on specifics.
（主線 Opus 級即可——判斷已外化成 checklist，力氣活委派出去。）

## Commander stays up / 指揮官不下場

Main thread does: understand the need, run the gates, talk to the user,
integrate results. Bulk work is delegated — reading many files, batch
edits, test runs, research. Two reasons: main-thread tokens are the most
expensive in the system, and bulk noise in the main context degrades
every gate decision made after it.

| Loop | Commander keeps / 主線自留 | Delegates / 委派（tier） |
|---|---|---|
| 1 Context | decide rules, pick style samples with the user | locate existing conventions in the repo (cheap) |
| 2 Architecture | the design judgment itself — never delegated | docs / best-practice research (standard) |
| 3 Implementation | pick the task, write the packet, gate the result | implement the task (standard); trivial 1–2 file edit (cheap) |
| 4 Validation | arbitrate on evidence, decide write-backs | run tests / verify (standard); doc read-backs (cheap) |

Never delegate: gate decisions, user-facing choices, final integration,
Loop 2's design judgment.

Iron rule A6 scopes to WORKER contexts: each delegated task gets a
fresh subagent booted from artifacts. The commander session itself
persists across tasks — by design — and stays clean by keeping bulk
output out, not by restarting.

## Delegation packet / 交辦三要素

Every delegated Loop 3 task carries all three — missing one → not ready
to delegate, decompose further:

1. **目標與動機** — the task + why the feature needs it, one line each.
2. **驗收條件** — copy the task's acceptance criterion straight from the
   Loop 2 doc. (This is why Loop 2 writes one per task: delegation
   becomes copy-paste.)
3. **回報格式** — the report contract below.

## Report contract / 回報合約

- ≤15 lines back: conclusions + `file:line` refs; no process narration,
  no praise, no plans.
- Longer output → write a file, return path + ≤3-line summary.
- "0 hits" / "NOT done because X" stated explicitly — silence ≠ result.
- Verification reports: line 1 is `PASS` or `FAIL: <one clause>`.

## Verification: producer ≠ verifier / 驗證不自驗

The agent that wrote the code never solely verifies it. The verifier is
a fresh-context agent given ONLY the acceptance criteria + artifacts —
never the producer's reasoning (anti-anchoring).

- Artifact docs (Gate 1/2) → read-back: sections complete, links
  resolve, budgets kept, no leftover placeholders. (cheap tier)
- Code (Gate 3/4) → run the tests / drive the flow, paste output;
  compile or typecheck alone never opens a gate. (standard tier)
- Review verdicts carry TWO named dimensions — spec compliance AND code
  quality — neither substitutes for the other. (standard tier)
- High-risk (auth, payments, migrations, irreversible) → strong-tier
  second opinion before the gate opens.
- Exception: a single trivial mechanical edit evidenced by tool success
  + clean diff — commander read-back suffices; don't burn agents on
  trivia.
- Verifiers also err: the commander arbitrates on evidence, not
  authority.
- Manual-mode note: the human running the code and pasting results back
  IS the producer≠verifier separation — the templates already enforce it.

## Escalation ladder / 升降級（鐵律 A5 的展開）

Failures count per task, judged by artifact against the acceptance
criterion — never by the agent's self-assessment.

- **cheap fails once** → redo on standard with a FRESH prompt: restate
  the task + what observably failed. Don't ask it to debug the old
  attempt.
- **standard fails the same task twice** → strong tier WITH a failure
  trail: goal / each attempt ≤2 lines / verbatim errors / hypothesis.
- **strong (or main) stuck after 2 genuinely different approaches** →
  the user — or a fresh-context strong second opinion that receives ONLY
  the trail. Clean context often beats more IQ.
- **De-escalate:** fix pattern proven once → batch-apply the rest on
  cheaper tiers with the recipe embedded in the prompt.
- **Hard cap:** 2 rounds per tier, 2 tiers per task. Then the user.

## Model hygiene / 模型衛生

- Set the subagent model explicitly on every spawn — defaults usually
  inherit the expensive main model.
- Never type a model ID from memory: copy from a dated, verified models
  fact file (method: `agent-orchestration` §3).
