# Contributing

Thanks for helping people write MetaTrader 5 code that works on real accounts. Fixes, new skills, better checklists and corrections
are all welcome.

## Ways to help

- **Fix a fact.** Link the MQL5 documentation, terminal help or a build's release notes for every fact.
- **Improve a skill.** Each skill is a folder in `plugins/mt5-lab/skills/`
  with a `SKILL.md` (YAML frontmatter `name` + `description`, then instructions).
- **Add a skill.** Same layout. Keep `SKILL.md` under 500 lines; put long
  reference material in a separate file linked from it.
- **Improve the scripts** in `mql5-code-check/scripts` and `mt5-strategy-tester/scripts`.
  They must stay standard-library only, make no network calls, and keep `--self-test` passing.

## Before you open a PR

```bash
python tests/validate_repo.py
python plugins/mt5-lab/skills/mql5-code-check/scripts/mql5_lint.py --self-test
python plugins/mt5-lab/skills/mt5-strategy-tester/scripts/mt5_opt.py --self-test
```

Compile any MQL5 template you change with MetaEditor (0 errors, 0 warnings) and say which build you used.
Never include account numbers, passwords or client code.

## Ground rules

- Accuracy over volume: cite primary sources.
- A clean check or a good backtest is not a promise of profit; nothing here is financial advice.
