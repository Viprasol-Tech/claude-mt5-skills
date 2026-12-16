<div align="center">

<img src=".github/social-preview.png" alt="Claude MT5 Skills: find the MQL5 bugs the compiler accepts." width="100%">

# Claude MT5 Skills: MetaTrader 5 and MQL5

Claude Code skills for MetaTrader 5 and MQL5.

**Order execution · Strategy Tester and optimisation · a linter for bugs the compiler accepts · MQL4 to MQL5 · indicators that do not repaint · Python · VPS and MQL5 Market**<br>
"0 errors, 0 warnings" is where the work starts.

[![Stars](https://img.shields.io/github/stars/Viprasol-Tech/claude-mt5-skills?style=for-the-badge&logo=github&color=d9ae58)](https://github.com/Viprasol-Tech/claude-mt5-skills/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-25342f?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skills_%2B_plugin-d97757?style=for-the-badge)](https://code.claude.com/docs/en/skills)
[![Skills](https://img.shields.io/badge/skills-7-765820?style=for-the-badge)](#-whats-inside)
[![CI](https://img.shields.io/github/actions/workflow/status/Viprasol-Tech/claude-mt5-skills/ci.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/Viprasol-Tech/claude-mt5-skills/actions/workflows/ci.yml)

[Quick start](#-quick-start) · [What's inside](#-whats-inside) · [See it work](#-see-it-work) · [MCP](#-with-the-official-metatrader-mcp-servers) · [Questions](#-questions-people-ask) · [Changelog](CHANGELOG.md)

</div>

---

## 💬 Just ask

Install once, then talk to Claude Code normally. The right skill loads by itself.

```text
> Check my EA for bugs the compiler does not report.
> Port this MT4 EA to MT5 without changing what it trades.
> Here is my optimisation export. Is the best pass skill or luck?
> My orders fail with retcode 10030 at one broker only. Why?
> Write an RSI divergence indicator that does not repaint.
> Pull two years of EURUSD H1 into pandas and fix the time zone.
> What will the MQL5 Market validator reject in this EA?
```

## 🔎 See it work

**This EA compiles with 0 errors and 0 warnings** (MetaEditor build 6380):

```mql5
#include <Trade\Trade.mqh>
input double InpLots = 0.10;
CTrade trade;

void OnTick()
  {
   double ma = iMA(_Symbol, _Period, 50, 0, MODE_SMA, PRICE_CLOSE);
   double atr[];
   CopyBuffer(iATR(_Symbol, _Period, 14), 0, 0, 1, atr);
   double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);

   if(ask > ma)
      for(int i = 0; i < PositionsTotal(); i++)
         trade.PositionClose(PositionGetTicket(i));
   else
      while(!trade.Buy(NormalizeDouble(InpLots * 1.5, 2)))
         Sleep(200);
  }
```

`mql5_lint.py` on the same file:

```text
$ python mql5_lint.py check MeanRevert.mq5
MeanRevert.mq5:7: error [handle-as-value] iMA returns an indicator handle (10, 11, ...), not a price; this compiles but the number is meaningless. Create the handle in OnInit and read it with CopyBuffer
MeanRevert.mq5:7: warning [handle-in-loop] iMA is called inside OnTick: create the handle once in OnInit and only CopyBuffer here
MeanRevert.mq5:7: warning [handle-unchecked] no indicator handle is compared with INVALID_HANDLE
MeanRevert.mq5:9: warning [copy-unchecked] CopyBuffer result ignored: it returns -1 or fewer bars while data loads, and the array keeps old or no values
MeanRevert.mq5:9: warning [handle-in-loop] iATR is called inside OnTick: create the handle once in OnInit and only CopyBuffer here
MeanRevert.mq5:13: error [forward-close-loop] positions are closed while counting upwards: each close shifts the list and the next one is skipped. Loop from PositionsTotal()-1 down to 0
MeanRevert.mq5:14: warning [no-magic] orders carry no magic number, so the EA cannot tell its trades from manual ones or other EAs
MeanRevert.mq5:14: warning [no-magic-filter] positions are counted or looped without checking POSITION_MAGIC: the EA may act on trades it does not own
MeanRevert.mq5:14: warning [no-margin-check] free margin is never checked before sending (retcode 10019, and a Market validation check)
MeanRevert.mq5:14: warning [no-retcode] the program never reads a trade return code: a true result does not prove execution; success is retcode 10009 or 10010 (10008 for pending orders)
MeanRevert.mq5:14: warning [no-stops-level] stop distances are never checked against SYMBOL_TRADE_STOPS_LEVEL (retcode 10016)
MeanRevert.mq5:14: warning [no-volume-check] volume is never checked against SYMBOL_VOLUME_MIN / MAX / STEP (retcode 10014, and a Market validation check)
MeanRevert.mq5:14: warning [result-ignored] trade call result ignored: read ResultRetcode() (CTrade) or result.retcode after every request
MeanRevert.mq5:16: error [retry-loop] orders are sent in a loop with no attempt limit: a permanent error (no money, market closed) floods the server. Retry a fixed number of times and only for requote / price-changed codes
MeanRevert.mq5:16: warning [lot-rounding] NormalizeDouble on a volume assumes a fixed lot step and can round risk up; use MathFloor(lots / step) * step with SYMBOL_VOLUME_STEP
1 file(s): 3 errors, 12 warnings, 0 notes
```

**Was the best backtest luck?** `mt5_opt.py` on a real forward optimisation of MetaQuotes' Moving Average sample:

```text
$ python mt5_opt.py forward results.forward.xml --top 3
MA EURUSD,H1 2026.10.01-2026.11.01: 78 passes, 76 distinct results
profitable in the forward period: 5 of 78 (6%); under 30 trades: 78 of 78
rank correlation back vs forward: -0.01 over 78 passes (the back-test ranking did not carry over)
of the 7 best back-test passes, 0 made money in the forward period; median forward profit -80.34 (all passes: -77.16)

top 3 by back-test result:
  pass           back        forward  fwd rank   fwd profit fwd trades
    26      10,230.32       9,811.67    77/78       -188.33         12  few trades
       MovingPeriod=6, MovingShift=4
     0      10,190.46       9,977.11     6/78        -22.89         29  few trades
       MovingPeriod=6, MovingShift=0
    42      10,118.46       9,958.66    18/78        -41.34          9  few trades
       MovingPeriod=12, MovingShift=6

note: picking the best FORWARD pass turns the forward period into training data; pick from the back-test, then check forward once
```

<sub>Export from [vincentwongso/mt5-trading-mcp](https://github.com/vincentwongso/mt5-trading-mcp) (MIT). One month of data: a demonstration, not a study.</sub>

## 📦 What's inside

| Skill | What it does |
| --- | --- |
| 🎯 **`mt5-trade-execution`** | What `true` really means, return codes and what to do, filling modes, stops and freeze level, netting vs hedging. Ships **SafeTrade.mqh**. |
| 🧪 **`mt5-strategy-tester`** | What each modelling mode simulates, forward periods, criteria, ini automation. Ships an **optimisation analyser** that finds spikes and dead inputs. |
| 🐞 **`mql5-code-check`** | Compile from the command line and catch what the compiler accepts. Ships an **MQL5 linter** and log reader. |
| 🔁 **`mql4-to-mql5`** | Port EAs and indicators: 105 old names listed by line with their replacement, the traps that still compile, and a same-trades check. |
| 📈 **`mt5-indicators`** | Buffers, `prev_calculated`, handles, array direction and repainting. Ships a **compiled template**. |
| 🐍 **`mt5-python`** | The official Python package: connection, the server-time trap, safe orders. |
| 🚀 **`mt5-deployment`** | Permissions, restart recovery, MetaTrader VPS rules, updates and the MQL5 Market checks. |

Facts come from the MQL5 documentation, the MQL5 book, the terminal help and the
release notes up to build 6410, checked 15 December 2026 and linked in every
skill's `reference.md`. Where MetaQuotes' own pages disagree, the skill says so.

## ⚡ Quick start

**Option A: Claude Code plugin (recommended)**

```bash
claude plugin marketplace add Viprasol-Tech/claude-mt5-skills
claude plugin install mt5-lab@claude-mt5-skills
```

Skills are then available as `/mt5-lab:<skill>` and load automatically
when your request matches.

Want every Viprasol plugin? Add the [Viprasol marketplace](https://github.com/Viprasol-Tech/claude-plugins) once:
`claude plugin marketplace add Viprasol-Tech/claude-plugins`, then
`claude plugin install <plugin>@viprasol`.

**Option B: the open `skills` installer** ([skills.sh](https://skills.sh), needs Node.js)

```bash
npx skills add Viprasol-Tech/claude-mt5-skills --agent claude-code
```

Choose all skills when it asks: some of them share a script.

**Option C: installer** (copies the skills to `~/.claude/skills`, replacing
any existing skills with the same names)

```bash
git clone https://github.com/Viprasol-Tech/claude-mt5-skills
cd claude-mt5-skills
bash install.sh                                        # macOS / Linux
powershell -ExecutionPolicy Bypass -File install.ps1   # Windows
```

The scripts need only Python 3.10+, make no network calls and never touch your
terminal or your orders. Compiling needs MetaEditor.

## 🔌 With the official MetaTrader MCP servers

Since build 6060 (July 2026) MetaTrader 5 includes MCP servers that let Claude Code
compile code, run the tester and read reports. This pack adds what those tools do not
know: which compiled code is still wrong, which backtest to distrust, how to port and
what the Market rejects. The skills use the servers when you have enabled them.

⚠️ The `terminal` server can also place trades. Connect it to a **demo** account.

## ❓ Questions people ask

### Why does MetaEditor return exit code 1 after a successful compile?

As of December 2026, MetaEditor's exit code is reversed: it returns 1 after a successful compile and 0 after a failed one, tested on build 6380. MetaQuotes does not document the exit code, so it may change. The log is the reliable source, so always read it. `/log` writes the log beside the source in UTF-16, and `/utf8` writes UTF-8.
[More on this](plugins/mt5-lab/skills/mql5-code-check/SKILL.md)

### Why does my ported MT4 EA compile in MT5 but trade wrongly or never?

A ported MQL4 EA can compile in MQL5 and still misbehave. A leftover `start()` compiles and never runs. `OrdersTotal()` counts pending orders only, so `if(OrdersTotal() == 0) trade.Buy(...)` compiles, sees 0 forever and can buy on every tick. Open trades are counted by `PositionsTotal()`. Also, `iMA(...)` now returns a handle, not a price.
[More on this](plugins/mt5-lab/skills/mql4-to-mql5/SKILL.md)

### What does MT5 error 10030 invalid fill mean and which filling mode do I use?

Error 10030 means the filling mode is wrong. The symbol's flags and the order's values are different numbers: Fill or Kill is flag 1 and value 0, Immediate or Cancel is flag 2 and value 1, Book or Cancel is flag 4 and value 3, and Return has no flag and value 2. On market execution, FOK or IOC only if flagged, never Return.
[More on this](plugins/mt5-lab/skills/mt5-trade-execution/SKILL.md)

### Why do my MT5 Strategy Tester results change after build 6380?

Build 6380 (3 December 2026) fixed commission, swap, stop-out and the M1 OHLC price sequence in the Strategy Tester, so results can differ from older builds. Terminals update themselves. After an update, recompile, rerun one known backtest and compare. Repeat old baselines after a terminal update.
[More on this](plugins/mt5-lab/skills/mt5-strategy-tester/SKILL.md)

Answers come from the linked skills, checked in November and December 2026. Rules, fees and limits change, so confirm one before you rely on it.

## 🗂️ Repository layout

```text
.claude-plugin/marketplace.json          marketplace manifest
plugins/mt5-lab/
  .claude-plugin/plugin.json             plugin manifest
  skills/<skill>/SKILL.md                one folder per skill
  skills/<skill>/reference.md            sources
  skills/mql5-code-check/scripts/mql5_lint.py
  skills/mt5-strategy-tester/scripts/mt5_opt.py
  skills/mt5-trade-execution/templates/SafeTrade.mqh
  skills/mt5-indicators/templates/ClosedBarEma.mq5
tests/validate_repo.py                   CI: manifests, frontmatter, links, scripts
```

## ⚠️ Disclaimer

Trading leveraged products can lose more than you expect. A clean lint report or a good
backtest is not a promise of profit. Test on a demo account first. Not financial advice.
Not affiliated with MetaQuotes; MetaTrader and MQL5 are trademarks of MetaQuotes Ltd.

## 🤝 Contributing

Corrections that cite the MQL5 documentation or a build's release notes are the most
valuable contribution, and so are false alarms from the linter. See
[CONTRIBUTING.md](CONTRIBUTING.md) and run `python tests/validate_repo.py` before opening
a PR. More free Claude Code packs from Viprasol:
[claude-youtube-analytics-skills](https://github.com/Viprasol-Tech/claude-youtube-analytics-skills) ·
[claude-trading-risk-skills](https://github.com/Viprasol-Tech/claude-trading-risk-skills) ·
[claude-execution-tca-skills](https://github.com/Viprasol-Tech/claude-execution-tca-skills) ·
[claude-backtesting-skills](https://github.com/Viprasol-Tech/claude-backtesting-skills) ·
[claude-prop-firm-skills](https://github.com/Viprasol-Tech/claude-prop-firm-skills) ·
[claude-trading-skills](https://github.com/Viprasol-Tech/claude-trading-skills) ·
[claude-ml-trading-skills](https://github.com/Viprasol-Tech/claude-ml-trading-skills) ·
[claude-market-data-skills](https://github.com/Viprasol-Tech/claude-market-data-skills) ·
[claude-options-trading-skills](https://github.com/Viprasol-Tech/claude-options-trading-skills) ·
[claude-ai-trading-agent-skills](https://github.com/Viprasol-Tech/claude-ai-trading-agent-skills) ·
[claude-broker-api-skills](https://github.com/Viprasol-Tech/claude-broker-api-skills) ·
[claude-crypto-bot-skills](https://github.com/Viprasol-Tech/claude-crypto-bot-skills) ·
[claude-freqtrade-skills](https://github.com/Viprasol-Tech/claude-freqtrade-skills) ·
[claude-tradingview-automation-skills](https://github.com/Viprasol-Tech/claude-tradingview-automation-skills) ·
[claude-prediction-market-skills](https://github.com/Viprasol-Tech/claude-prediction-market-skills) ·
[claude-fintech-skills](https://github.com/Viprasol-Tech/claude-fintech-skills) ·
[claude-india-stack-skills](https://github.com/Viprasol-Tech/claude-india-stack-skills) ·
[claude-voice-agent-skills](https://github.com/Viprasol-Tech/claude-voice-agent-skills) ·
[claude-telegram-bot-skills](https://github.com/Viprasol-Tech/claude-telegram-bot-skills) ·
[claude-whatsapp-business-skills](https://github.com/Viprasol-Tech/claude-whatsapp-business-skills) ·
[claude-discord-bot-skills](https://github.com/Viprasol-Tech/claude-discord-bot-skills) ·
[claude-video-editing-skills](https://github.com/Viprasol-Tech/claude-video-editing-skills) ·
[claude-audio-editing-skills](https://github.com/Viprasol-Tech/claude-audio-editing-skills).

## 📬 Contact — Viprasol Tech Private Limited

Need an Expert Advisor, an indicator or an MT4 to MT5 port? We build them.

- 🌐 Website: [viprasol.com](https://viprasol.com)
- ✉️ Email: [support@viprasol.com](mailto:support@viprasol.com)
- 💬 Telegram: [t.me/viprasol_help](https://t.me/viprasol_help) · 📱 WhatsApp: +91 96336 52112
- 🐙 GitHub: [@Viprasol-Tech](https://github.com/Viprasol-Tech) · 💼 [LinkedIn](https://www.linkedin.com/in/viprasol/) · 𝕏 [@viprasol](https://twitter.com/viprasol)

## License

[MIT](LICENSE) © 2026 Viprasol Tech Private Limited
