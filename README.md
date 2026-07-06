# Full-Stack Developer Skill

English | [繁體中文](#繁體中文版)

Claude Code skills for full-stack development. Current skill:
**fullstack-loop-engineering** — "Loop Engineering", a gated four-loop
workflow for AI pair programming.

## Why

One-shot prompting fails at real development in predictable ways:

- The AI dumps a whole feature at once — unreviewable, style drifts.
- One mega-chat mixes DB + backend + frontend — context pollution
  degrades every later answer.
- "Should work" gets reported as done, with zero evidence.
- Failed fixes get retried in circles instead of re-examined.

Loop Engineering replaces this with **four gated loops**. Each loop ends
in a written artifact committed to the repo; the next loop consumes that
artifact; no gate opens without explicit user confirmation. The AI never
runs more than one confirmed module ahead of the human.

## The four loops

| # | Loop | Runs | Artifact | Gate |
|---|------|------|----------|------|
| 1 | Context | once per project | `docs/loops/context.md` — stack with versions, rules, style samples | versions pinned + samples + forbidden list |
| 2 | Architecture & DB | once per feature | `docs/loops/<feature>.md` — assumptions, schema, API spec, risks, task breakdown | self-review, then user confirms in writing |
| 3 | Implementation | once per task | code + ticked task boxes + evidence notes | per task: TDD green + style match |
| 4 | Validation | on every error | append-only validation log + lessons | evidence pasted, lessons written back |

Closing the loop: Loop 4 lessons append to the context artifact, so the
next feature starts from smarter context. After the last task, a
**feature close-out** gates the merge: integration pass over the full
user flow, whole-diff review, doc archived. Trivial changes (single
file, no schema/API change, reversible) take a documented fast path
past Loop 2.

## Iron rules

1. **Artifacts are the loop currency** — repo files, never chat memory;
   handovers pass files, not transcripts.
2. **Gates open only on explicit confirmation** — no implementation code
   before the architecture doc is confirmed; nothing is ever "too simple
   to need a design".
3. **One module per pass** — one endpoint / component / migration: the
   smallest unit that carries its own test cycle.
4. **"Done" needs evidence** — fresh test output or an exercised flow,
   pasted; otherwise say "unverified".
5. **Stop-loss** — the same-shape fix failing twice → failure trail +
   change approach; three failed fixes on one bug → the design is
   suspect, reopen Loop 2.
6. **Context isolation** — new phase or new module → new session, booted
   from the artifacts.

## Two running modes

- **Agentic (inside Claude Code):** the skill IS the behavior — Claude
  writes the artifacts, asks at the gates, runs the checks, delegates to
  subagents per `references/agentic-mode.md` (commander/subagent split,
  delegation packets, report contract, escalation ladder).
- **Manual (any chat AI):** copy templates T1–T6 from
  `assets/prompt-templates.md`, fill the `[...]` slots, open a fresh
  chat per phase, boot it with your artifact files.

Built for Opus-class models: judgment is externalized into checklists,
PASS/FAIL gate examples, and fixed execution protocols — no top-tier
model required.

## Quick start

Install (Claude Code):

    cp -r fullstack-loop-engineering ~/.claude/skills/

**Agentic:** in a project, say "start loop engineering" (or
「用迴圈工程開發某功能」). Claude builds `docs/loops/context.md`, then
walks each gate with you.

**Manual:** new chat + T1 (context) → save the artifact → new chat + T2
(architecture, delta spec for existing code) → iterate until you reply
「架構確認」 → one task at a time with T3 → on errors, T4 → switching
phase or module, boot the new chat with T5 → after the last task, close
out with T6.

## Repository layout

    fullstack-loop-engineering/
    ├── SKILL.md                    # the method: 4 loops, iron rules, anti-patterns
    ├── assets/
    │   ├── prompt-templates.md     # T1–T6 copy-paste prompts (繁中)
    │   └── stack-presets.md        # Chrome MV3 / FastAPI / Laravel / Next.js blocks
    └── references/
        ├── agentic-mode.md         # commander + subagents playbook
        ├── gate-examples.md        # PASS/FAIL examples per gate
        └── execution-protocols.md  # TDD, root-cause debugging, spike, verification floor, close-out, unattended

## Credits

- [obra/superpowers](https://github.com/obra/superpowers) (MIT) — TDD
  iron law, four-phase root-cause debugging, per-task interface blocks,
  progress ledger, self-review before the gate.
- [karpathy/autoresearch](https://github.com/karpathy/autoresearch)
  (README states MIT; repo had no LICENSE file when researched) —
  baseline-first, append-only attempt ledger, unattended metric-gated
  variant. Ideas adapted; no text copied.
- Composes with the author's `agent-foundations` and
  `agent-orchestration` skills when installed; runs standalone without
  them.

## License

MIT — see [LICENSE](LICENSE).

---

# 繁體中文版

全端開發用 Claude Code skill 集。目前收錄:
**fullstack-loop-engineering** ——「迴圈工程」,給 AI 結對開發用的
四迴圈閘門式工作流。

## 為什麼

一次性提示詞在真實開發中的固定死法:

- AI 一口氣噴整個功能——審不動、風格飄移。
- 一個大對話混雜資料庫+後端+前端——上下文污染,越答越差。
- 「應該可以了」被當成完成回報,零證據。
- 修不好的 bug 原地打轉重試,不重新檢視方向。

迴圈工程改用**四個帶閘門的迴圈**:每圈結束產出一份寫進 repo 的產物
檔;下一圈只讀上一圈的產物;沒有明確確認,閘門不開。AI 永遠不超前
人類一個已確認的模組。

## 四個迴圈

| # | 迴圈 | 頻率 | 產物 | 閘門 |
|---|------|------|------|------|
| 1 | 脈絡 Context | 每專案一次 | `docs/loops/context.md`——含版本的技術棧、規範、風格樣本 | 版本釘死+樣本齊+禁改清單 |
| 2 | 架構 Architecture & DB | 每功能一次 | `docs/loops/<功能>.md`——假設、Schema、API 規格、風險、任務拆解 | 先自檢,再由使用者書面確認 |
| 3 | 實作 Implementation | 每任務一次 | 程式碼+勾選任務+證據註記 | 每任務:TDD 全綠+風格相符 |
| 4 | 驗證 Validation | 隨錯誤觸發 | append-only 驗證日誌+教訓 | 貼出證據、教訓回寫 |

閉環:Loop 4 的教訓回寫到脈絡產物——下一個功能從更聰明的脈絡起跑。
最後一個任務勾掉後跑**功能終章**再合併:完整使用者流程整合驗證、
全功能 diff 審查、功能文件歸檔。瑣碎變更(單檔、不碰 schema/API、
可逆)走文件化快速通道,跳過 Loop 2。

## 鐵律

1. **產物是迴圈貨幣**——repo 檔案,不是聊天記憶;交接傳檔案,不傳對話。
2. **閘門靠明確確認**——架構文件確認前零實作碼;沒有「太簡單不用設計」。
3. **一次一模組**——一個端點/元件/遷移:自帶測試週期的最小單位。
4. **完成要有證據**——新鮮的測試輸出或實跑流程,貼出來;否則只能說
   unverified。
5. **停損**——同型修法敗兩次→失敗軌跡+換路;同 bug 敗三次→設計有問題,
   回 Loop 2 改架構。
6. **換階段就換上下文**——新階段/新模組開新對話,用產物檔開機。

## 兩種運行模式

- **Agentic(Claude Code 內):** skill 即行為——Claude 自己寫產物、
  在閘門停下來問、自己跑檢查,並依 `references/agentic-mode.md` 委派
  子代理(指揮官分工、交辦三要素、回報合約、升降級梯)。
- **手動(任何聊天 AI):** 從 `assets/prompt-templates.md` 複製
  T1–T6,填 `[...]`,每階段開新對話,用產物檔開機。

為 Opus 級模型設計:判斷力外化成 checklist、閘門正反例、固定執行
協定——不需要頂級模型。

## 快速開始

安裝(Claude Code):

    cp -r fullstack-loop-engineering ~/.claude/skills/

**Agentic:** 在專案內說「用迴圈工程開發某功能」,Claude 會先建
`docs/loops/context.md`,然後逐閘門帶你走。

**手動:** 新對話發 T1(脈絡)→ 存產物 → 新對話發 T2(架構,
既有程式碼走差異規格)→ 修訂到你回「架構確認」→ 每次一個任務發
T3 → 出錯發 T4 → 換階段或換模組用 T5 開機交接 → 最後任務勾掉
發 T6 終章。

## 檔案結構

見上方 [Repository layout](#repository-layout)——`SKILL.md` 是方法
本體;`assets/` 放可複製的繁中模板與技術棧預設塊(Chrome MV3、
FastAPI、Laravel、Next.js);`references/` 放指揮官手冊、閘門正反例、
執行協定(TDD、根因除錯、無人值守變體)。

## 來源與致謝

- [obra/superpowers](https://github.com/obra/superpowers)(MIT)——
  TDD 鐵律、根因除錯四階段、任務介面契約、進度帳本、送閘前自檢。
- [karpathy/autoresearch](https://github.com/karpathy/autoresearch)
  (README 標 MIT,研究當時 repo 未附 LICENSE 檔)——基準先行、
  append-only 嘗試帳本、無人值守量化閘變體。僅改寫概念,未抄文字。
- 可與作者的 `agent-foundations`、`agent-orchestration` skill 組合
  使用;單獨使用亦可。

## 授權

MIT——見 [LICENSE](LICENSE)。
