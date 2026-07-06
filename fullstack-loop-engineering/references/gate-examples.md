# Gate Examples / 閘門正反例

Judgment externalized so a standard model doesn't need taste: each gate
gets one PASS and one FAIL example that define the boundary. A live case
matching neither → take the cautious branch (gate stays closed) and say
so in one line.
（判斷力外化——比對例子，不靠模型悟性。模稜兩可一律關門。）

## Gate 1 — Context artifact / 脈絡閘門

- 正 PASS: stack reads "FastAPI 0.111 + Python 3.12 + PostgreSQL 16 +
  SQLAlchemy 2"; three ~10-line real snippets (handler / schema / error
  envelope); forbidden list present. → open Loop 2.
- 反 FAIL: stack reads "Python 後端 + SQL 資料庫" — no versions, no
  samples. Generated code WILL drift in style and API version. → stay in
  Loop 1; demand versions + samples.

## Fast path — skipping Loop 2 / 快速通道（跳過架構迴圈的判準）

ALL four boxes must tick: single file; no schema / API-shape /
state-shape change; no new dependency; trivially reversible. Then go
straight to Loop 3 with a one-line acceptance criterion. Any box
unticked → full Loop 2 (delta spec).
- 正 PASS: fix a button label + its i18n key — one file, no contract
  change, reversible. → fast path.
- 反 FAIL: "just add one field to the register payload" — API shape
  changed, readings diverge (optional? validated? persisted?). → full
  Loop 2.

## Gate 2 — Architecture confirmation / 架構閘門

- 正 PASS: after two revision rounds the user replies "架構確認"; all
  five doc sections present; every task has an acceptance criterion.
  → open Loop 3.
- 反 FAIL（模糊同意）: user says "看起來不錯，繼續吧" — not a
  confirmation. Reply: 「請回『架構確認』，或指出要修改的部分」— and
  write zero code meanwhile.
- 反 FAIL（偷跑）: the architecture answer already contains a "順手寫好"
  的 User model. Reject the code, keep only the doc, reconfirm.

## Gate 3 — Task done / 實作閘門

- 正 PASS: pytest output pasted "3 passed"; code shape matches the style
  sample; architecture doc still true. → tick the §Tasks box.
- 反 FAIL: "typecheck 過了，端點完成" — compiling proves boot, not
  behavior. Run the test or curl the endpoint and paste output; until
  then report "implemented, unverified".
- 正 PASS (frontend): testing-library output pasted — renders, click
  submits, error state asserted; or the flow driven in the browser with
  observed behavior described. → tick.
- 反 FAIL (frontend): "component compiles, Storybook loads" — render
  proves boot, not behavior. Drive the interaction once.

## Gate 4 — Validation & stop-loss / 驗證閘門與停損

- 正（停損觸發）: MV3 service worker keeps dying. Fix #1 re-registers
  listeners → fails. Fix #2 adds a setInterval keepalive → fails
  differently. Same goal, two failed shapes → STOP: failure trail, then
  question the assumption ("worker must stay alive" is wrong) → redesign
  event-driven with chrome.alarms. No patch #3.
- 反（正常重試，不算停損）: the new test fails because the fixture has a
  typo — same-class error with an identified cause. Fix and rerun; the
  stop-loss counter does not advance.
- 計數例: fix #1 wrong-column typo (failed), #2 listener re-register
  (failed), #3 keepalive (failed) — no two consecutive same-shape, so
  two-strikes never fired; but three failed fixes total → reopen Loop 2.
  The §Validation log rows are the counter, not memory.

## Ask-the-user boundary / 何時停下來問

- 正（要問）: a migration would drop `users.legacy_id`, and grep shows
  production still reads it. Irreversible → present keep / backfill /
  drop, recommendation first, one line each.
- 反（不問）: "pytest 還是 unittest？" in a repo whose tests/ already
  uses pytest — the convention answers it; state the assumption in one
  line and proceed.

## Reporting language / 回報用語紅線

Words that mean NOT done: "should work"、「應該可以」、"likely fixed"、
"compiles cleanly". The only honest unverified report is
"implemented, unverified because X" — never "done".

## Anti-patterns quick list / 反模式速查（看到就停）

- Whole app or feature in one prompt → back to Loop 2.
- "Too simple to need a design" → the fast-path checklist above
  decides, not vibes.
- Schema changed mid-implementation → gate skip; back to doc, reconfirm.
- Third attempt at the same-shape fix → A5; failure trail now.
- One mega-chat covering DB + backend + frontend → A6; split worker
  contexts.
- `...` or "rest unchanged" in code → reject; demand complete code.
- Success declared with nothing pasted → A4; that is "unverified".
- Weakening verification to pass (skip/loosen tests) → hard stop, always.
- Shipped feature doc kept "live" → archive it at close-out; stale
  design docs lie.
