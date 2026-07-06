# Full-Stack Developer Skill

Claude Code skills for full-stack development. One top-level directory
per skill, each with a `SKILL.md`.

## Skills

- [`fullstack-loop-engineering`](fullstack-loop-engineering/SKILL.md) —
  gated four-loop workflow (Context → Architecture & DB → Implementation
  → Validation) for AI pair programming: artifacts as loop currency,
  explicit user gates, TDD by default, root-cause debugging, two-strikes
  stop-loss with an escalation ladder. Judgment externalized so it runs
  reliably on Opus-class models. 繁中提示詞模板：
  [assets/prompt-templates.md](fullstack-loop-engineering/assets/prompt-templates.md)。

## Install / 安裝

Copy a skill folder into `~/.claude/skills/`:

    cp -r fullstack-loop-engineering ~/.claude/skills/

## Credits

Methods adapted from [obra/superpowers](https://github.com/obra/superpowers)
(MIT) and [karpathy/autoresearch](https://github.com/karpathy/autoresearch);
details in `fullstack-loop-engineering/references/execution-protocols.md`
§Sources.
