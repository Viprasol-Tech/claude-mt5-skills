# Changelog

All notable changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-15

### Added
- `mt5-lab` Claude Code plugin with 7 skills: `mt5-trade-execution`, `mt5-strategy-tester`,
  `mql5-code-check`, `mql4-to-mql5`, `mt5-indicators`, `mt5-python`, `mt5-deployment`.
- `mql5_lint.py`: finds MQL5 bugs that compile without a warning, lists MQL4 leftovers with
  replacements, and reads MetaEditor logs.
- `mt5_opt.py`: plateau and forward analysis of Strategy Tester optimisation exports.
- `SafeTrade.mqh` and `ClosedBarEma.mq5`, compiled with 0 errors and 0 warnings on build 6380.
