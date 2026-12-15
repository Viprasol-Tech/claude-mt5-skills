# Security policy

## Reporting a vulnerability

Please report security problems privately through
[GitHub security advisories](https://github.com/Viprasol-Tech/claude-mt5-skills/security/advisories/new)
or by email to [support@viprasol.com](mailto:support@viprasol.com). Do not open a public issue.
We aim to reply within 3 working days.

## Scope

- The bundled scripts (`mql5_lint.py`, `mt5_opt.py`) read files you pass in, make no
  network calls and never place or cancel orders.
- Skill instructions that could lead an assistant to disable risk controls, place live
  orders without the user's say-so, or present a backtest as a guarantee.

## Keep secrets out of chats

These skills never need your trading login. Never paste passwords, account
numbers or private EA source into a public issue or pull request; change any password that
was exposed.
