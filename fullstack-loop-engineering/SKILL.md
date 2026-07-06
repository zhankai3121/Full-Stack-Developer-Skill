---
name: fullstack-loop-engineering
description: >-
  Gated loop workflow for AI pair-programming full-stack development: four
  loops (Context → Architecture & DB → Implementation → Validation), each
  closed by a written repo artifact and an explicit user gate before the
  next may start. Controls generation rhythm (one module per pass),
  isolates context per phase via artifact handover instead of chat history,
  enforces evidence-backed "done", applies a two-strikes stop-loss on
  failed fixes, and writes lessons back into project context to close the
  loop. Ships copy-ready prompt templates and stack presets, usable inside
  Claude Code or with any chat AI. Use when starting a full-stack project
  or feature with AI, designing schema and API before any code,
  implementing module by module, or feeding build/test errors back for
  structured debugging. Judgment externalized into checklists, gate
  examples, and an escalation ladder — runs reliably on Opus-class
  models. (中文觸發詞：迴圈工程、全端迴圈、提示詞迴圈、
  脈絡迴圈、架構迴圈、實作迴圈、除錯迴圈、全端開發流程、結對開發、
  風格樣本、閘門)
---

# Full-Stack Loop Engineering / 全端提示詞迴圈工程

One-shot prompting yields one-shot code. This skill runs development as
**four gated loops** — each ends in a written artifact the next loop
consumes; no gate opens without confirmation.（產物先行、閘門確認。）

Core intent: **rhythm control / 節奏控制** — the AI never runs more than
one confirmed module ahead of the human. Built for Opus-class models:
gates are checklists + PASS/FAIL examples, not taste.（判斷已外化。）

> Precedence: calibrated local rules (`~/.claude/rules/…`) win on
> specifics. Siblings `agent-foundations` / `agent-orchestration`:
> load-bearing parts baked in, plus methods from obra/superpowers and
> karpathy/autoresearch (see references/execution-protocols.md).

## Part A — Iron rules / 鐵律（每個迴圈都適用）

**A1. Artifacts are the loop currency / 產物是迴圈貨幣.** Every loop's
output is a file in the repo (`docs/loops/…`), never chat memory. The
next loop starts by reading that file; artifacts version with the code.

**A2. Gates open only on explicit confirmation / 閘門靠明確確認.** The
user says "confirmed", in writing, per gate. No implementation code
before the architecture artifact is confirmed. "Too simple to need a
design" is a checklist, not a vibe: single file + no schema/API/state
change + no new dependency + reversible → fast path to Loop 3 with a
one-line criterion; anything else runs Loop 2.

**A3. One module per pass / 一次一模組.** One endpoint, one component,
one migration per Implementation pass — the smallest unit that carries
its own test cycle. Whole-feature batch generation is the exact failure
this skill exists to prevent.

**A4. "Done" needs evidence / 完成要有證據.** Fresh test output, command
output, or an exercised flow — pasted. "Should work / 應該可以" means
NOT done; say "unverified" instead.

**A5. Stop-loss / 停損.** Attempts are counted by §Validation log rows
(reached verification, failed). Two consecutive same-shape failures →
stop patching: failure trail (goal / attempts ≤2 lines / verbatim
errors / hypothesis), then change approach, escalate along the ladder
in [references/agentic-mode.md](references/agentic-mode.md), or ask —
never a third identical attempt. Three failed fixes on one bug, ANY
shapes → the design is suspect: reopen Loop 2.

**A6. Context isolation via handover / 換階段就換上下文.** Worker
contexts are disposable: new phase or module → fresh session/subagent,
booted from artifact files, never the transcript. The agentic commander
session persists across tasks — it stays clean by keeping bulk out, not
by restarting.

## Part B — The pipeline / 迴圈管線

Artifacts live under the target project's `docs/loops/`:

| # | Loop | Artifact | Gate to pass |
|---|------|----------|--------------|
| 1 | Context 脈絡 | `docs/loops/context.md` | stack pinned + style samples + rules |
| 2 | Architecture & DB 架構 | `docs/loops/<feature>.md` | self-review, then user confirms in writing |
| 3 | Implementation 實作 | code + ticked §Tasks + evidence notes | per task: TDD green + style match |
| 4 | Validation 驗證 | append-only §Validation log | evidence pasted, lessons written back |

### Loop 1 — Context / 脈絡迴圈（每專案一次）

Build `docs/loops/context.md` with:
- Tech stack **with versions** (framework, language, DB, ORM, state).
- Rules: complete runnable code (no `...`), error-handling shape, comment
  policy, security baseline (parameterized queries, escaping, authz).
- **Style samples / 風格樣本 (few-shot):** ~10 real lines per layer —
  hook shape, handler shape, error envelope. Samples beat rule prose.
- Forbidden list: no dependency upgrades, no reformatting, no "while
  I'm here" fixes.

Gate check: versions pinned + ≥1 sample per layer + forbidden list
present. Hygiene: ≤200 lines; first line states purpose. In Claude Code
the project `CLAUDE.md` may serve as (or link to) this artifact.
Closure: Loop 4 lessons append here (§Lessons).

### Loop 2 — Architecture & DB / 架構迴圈（每功能一次）

Input: context artifact + business need (one paragraph) + CURRENT state
(existing tables/endpoints/components touched — survey the code first).
Output is a DELTA spec — migrations and changed contracts — never a
redesign of what exists. Produce `docs/loops/<feature>.md`, in order:
1. **Assumptions & edge cases** (≥2) — self-review before design;
   uncertainty becomes questions to the user, not silent guesses.
2. **Schema:** tables, field types, relations, indexes, constraints.
3. **API spec:** method, route, request/response shapes, error codes,
   auth requirement per endpoint.
4. **Risks:** ≥2 risks specific to THIS feature (canned injection/XSS
   with no concrete surface doesn't count); mitigations map to tasks.
5. **Task breakdown / 任務拆解:** checkbox list, each task ≤1 module,
   with ONE checkable acceptance criterion (can't write it → split the
   task) and an **Interfaces block** — consumes/produces: exact routes,
   types, signatures — so an isolated implementer knows its neighbors.

**HARD GATE / 硬閘門:** self-review the doc first — no placeholders,
consistent, in scope, unambiguous — then iterate with the user until
they confirm in writing; zero implementation code before that, except
a sanctioned **spike** (timeboxed throwaway answering ONE named
question; rules in execution-protocols). The doc is the SSoT: a schema
change discovered later returns HERE first.

### Loop 3 — Implementation / 實作迴圈（每任務一次）

Pick exactly ONE unticked task from §Tasks. Micro-loop:
1. **Pre-code self-review:** restate the acceptance criterion, edge
   cases + plan in ≤5 lines; doubt → ask first. Two tests: would a
   senior call it overcomplicated? does every change trace to the task?
2. **TDD by default:** failing test first, watch it fail for the right
   reason, minimum code to green, then refactor — recipe in
   [references/execution-protocols.md](references/execution-protocols.md).
   Layer fit + per-layer verification floor: execution-protocols.
   Match style samples; error handling in; logic ≠ view. Actual
   signature differs from the task's Interfaces block → update the
   block NOW; stale contracts poison the next isolated task.
3. **Check & iterate:** run lint/typecheck/tests now (manual mode: the
   user pastes results back); adjust until green, then end the pass
   asking: adjust logic / more tests / next task?（調整？補測？下一個？）

Gate per task: evidence (A4) + style match + arch doc still true →
tick the box, note commit/evidence beside it (a ledger surviving
compaction; ticked = never re-dispatched). Producer≠verifier: agentic
spawns a fresh verifier; manual's human-runs-the-code IS the separation.

### Loop 4 — Validation & Debugging / 驗證除錯迴圈（隨錯誤觸發）

Input: the verbatim error + the code site — never a paraphrase. Know
the baseline before the first fix (what passed before?). Protocol:
1. **診斷 Diagnose — no fix without root cause:** read the full error,
   trace the failing path, root cause in ONE sentence; patching before
   understanding is forbidden (four phases: execution-protocols).
2. **修復 Fix:** reproduce first when feasible (a failing test), then
   minimal corrected code, changed lines marked, nothing refactored
   "while here".
3. **防範 Prevent:** how to avoid recurrence; systemic → write back to
   `context.md` §Lessons (one block: 症狀/根因/規則/出處) or the feature
   doc — closing the big loop: the next feature starts smarter.

Log EVERY attempt — kept or discarded — as one append-only §Validation
log row (attempt, change, result, status): the rows ARE A5's counter.
Last task ticked ≠ shipped: run the **feature close-out**
(execution-protocols) — integration pass over the full user flow,
whole-diff review, lessons distilled, feature doc archived, then merge.

## Part C — Two running modes / 兩種運行模式

- **Inside Claude Code (agentic):** this skill IS the behavior — Claude
  writes the artifacts, enforces the gates by asking, runs the checks
  itself, and delegates per
  [references/agentic-mode.md](references/agentic-mode.md); local
  dispatch rules win where present.
- **Manual (any chat AI):** copy the matching template from
  [assets/prompt-templates.md](assets/prompt-templates.md) per loop,
  fill the `[...]` slots (stack blocks:
  [assets/stack-presets.md](assets/stack-presets.md)), open a fresh chat
  per phase and boot it with the artifact files (template T5).

## Part D — Anti-patterns & ambiguity / 反模式與模糊判斷

Quick list lives in
[references/gate-examples.md](references/gate-examples.md). The three
that bite hardest: gate skip（順手寫好了）, retry tunnel (third
same-shape attempt), and weakening verification to pass — that last is
a hard stop, always. Ambiguous gate → match the examples; no match →
cautious branch, gate stays closed.

## Files / 檔案

- `SKILL.md` — this method.
- [assets/prompt-templates.md](assets/prompt-templates.md) — copy-ready
  T1–T6 prompts（繁中）: per loop + handover + feature close-out.
- [assets/stack-presets.md](assets/stack-presets.md) — fill-in stack
  blocks: Chrome MV3, FastAPI, Laravel, Next.js + Node.
- [references/agentic-mode.md](references/agentic-mode.md) — commander +
  subagents: per-loop dispatch, packet, report contract, ladder.
- [references/gate-examples.md](references/gate-examples.md) — PASS/FAIL
  examples per gate, for standard-model judgment.
- [references/execution-protocols.md](references/execution-protocols.md)
  — TDD recipe, root-cause debugging, unattended variant, tie-breaks.
