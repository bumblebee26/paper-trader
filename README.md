# paper-trader

> **Archived on 1 Dec 2026.** Every schedule is paused and the cloud resources are being deleted; this repository is
> kept read-only as a record. See [docs/SHUTDOWN.md](docs/SHUTDOWN.md) for the final state, what the experiment
> found and how to restart, and [docs/REBUILD_SPEC.md](docs/REBUILD_SPEC.md) to rebuild the platform as one
> repository on Upstox data.
> The final Stocks Platform Field Guide is in [docs/FIELD_GUIDE.html](docs/FIELD_GUIDE.html) (download and open it in a
> browser).

📝 Project write-up on LinkedIn: <https://lnkd.in/p/deDTKYeT>

A **mock intraday trader for NSE stocks** with dummy money (an Rs 40,000 intraday pool, part of an Rs 2,00,000 dummy portfolio). Claude reads the market,
proposes trades with reasons on **Telegram**, and nothing happens unless you tap **YES**. No broker, demat
or bank account is involved.

It builds on [stocks_lakehouse](https://github.com/bumblebee26/stocks_lakehouse): the lakehouse's
pre-market data (India VIX from NSE's own index file, the Nifty 50's trend, the technical scanner's picks, unusual volume, ADRs; the US
only as support) sets each day's risk level and focus list.

![Platform at a glance: AWS Sydney, GitHub Actions and Databricks, meeting at the morning SQL read and the 15:45 journal export](docs/diagrams/platform_overview.png)

Orange is this repo; blue is [stocks_lakehouse](https://github.com/bumblebee26/stocks_lakehouse).
More pictures, each explained: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (this repo's architecture, the
life of one trade).

## A trading day (IST, Mon–Fri)

| Time | What happens |
|---|---|
| 08:30 | Lakehouse pre-market brief (India first: India VIX, the Nifty 50's trend; the US only as support) and the **technical scanner** (Nifty 200 strict picks with indicative levels and a Swing buy button) arrive on Telegram |
| 08:55 | Kicker starts the **morning session** (09:08 until 24 Nov; the plan is sent at ~09:10 with NSE's pre-open auction): Claude reads the lakehouse data (any source missing the day it should have is left out, never replaced by an older day), sends the day plan and focus list. Risk per trade comes from India VIX (NSE's own index file, Yahoo as the backup); if neither has the last session, it is the cautious 0.75%, not the full 1% |
| 09:20–12:25 | Every 5 minutes, a few seconds after each candle closes: check positions, scan the focus list (up to 15 names: the 36-stock watchlist plus news-radar picks from the Nifty 200), and any stock with a fresh NSE filing; propose setups. Between cycles stops and targets are checked every minute, and a fresh filing on a tradable stock starts a cycle at once. From 20 Nov a trade also closes early when its idea breaks: two 5-minute closes past its exit line (or one 0.2%+ past it), never on one close that just touches it |
| 09:45 | Scanner check: each strict pick against the first half hour (triggered, in its entry zone, waiting, extended or invalidated) |
| 12:27 | Afternoon session. New entries stop at 14:30 |
| 15:10 | Everything squared off, then the day report (with the day's paper tests: opening-range breakouts, from 21 Nov the 09:15 opening buy and the gap-fade short, and from 23 Nov the selector's picks for tomorrow) |
| 15:12 / 15:40 | Guardian backstops: square-off and report if the session didn't |
| 15:45 | The day's journal and a portfolio snapshot (all pools and holdings) are copied to the lakehouse; its `stocks-trading` job builds the trading and portfolio tables and dashboard pages |
| 15:50 | Swing shadow tests: news breakouts, the technical scanner's strict picks (entry at its level the next day, stop, T2 or 15 days), and momentum + news (from 18 Nov: 6 holdings, 2% risk, trailing stop) with its concentrated copy (top 3, 3% risk), bought and sold on paper, compared with NIFTYBEES (`/shadow`); stops and targets on your own swing trades checked |
| 16:10 | **Shadow models** (GitHub job): the volatility stop, trade filter, early cut and let-winners-run models, plus stop variants (no stop, wider stops, stop on a 5-minute close), nearer targets (1.5R, yesterday's high/low) and skipping "stretched" breakouts, trained on 60+ days of every tradable stock's setups and judged walk-forward; today's real trades replayed under each. Paper only, reviewed with you before December |
| 23:30 | The last 4 days' journals are copied again, so late events reach the lakehouse |

Money is split into three dummy pools (Rs 2,00,000 in total): **intraday** Rs 40,000 (trading now), **swing**
Rs 60,000 (held in NIFTYBEES: the swing rules failed their backtest) and **long-term** Rs 1,00,000 (shadow
mode, below). If all pools together fall 12% below their peak, a circuit breaker stops new buys until you send `/resume`. Every Friday
evening a **weekly report** explains the week in plain words. Every Saturday a GitHub Actions job sends
company financials for NSE's Nifty 200 list to the lakehouse, which scores them for the long-term pool.
The ledger was reset on 17 Nov: every pool, shadow pools included, started again with its starting cash on
Wed 18 Nov (trade history, track record and ratings kept), so all strategies are compared from the same day.

**Long-term pool (shadow mode until the 18 Dec go/no-go).** Each week the lakehouse ranks Nifty 200 companies
on five quality tests (return on capital, debt, cash flow, growth, price) and names 10 picks, at most 2 per
industry. Every Saturday at 10:15 the *Long-term shadow* job "buys" the next pick (two when Nifty is 5%+ below
its 52-week high), sells anything that stops qualifying and trims anything above 18%, in a shadow ledger only,
and explains each move on Telegram. A second shadow (from 21 Nov) holds the Nifty 200's top 15 by momentum,
rebalanced monthly, and a third swing shadow (from 18 Nov) trades momentum + news with 2% risk per trade. Each
momentum shadow has a concentrated copy (long-term top 5, swing top 3 with 3% risk, no sector cap) to see whether
fewer, bigger holdings pay more. The rules were backtested first (`backtest/run_longterm.py`). Picking on 1 Jul 2025
from the most traded stocks of the time (no hindsight) and holding to 9 Nov 2026 returned +1.9% (+8.4% when
re-picked a year later) vs +0.3% for NIFTYBEES, with smaller falls (about 9% vs 14%). Picking from today's
Nifty 200 list showed +19.7%, but most of that gap was hindsight. The swing rules failed the same kind of test, so the swing pool is held in NIFTYBEES.

Each proposal also lists the company's **NSE filings** from today and the last trading day (from the
lakehouse news feed), flags worrying ones (regulatory, rating, pledge) and an upcoming board meeting, and
names the **market mood** (trending up or down, jumpy, choppy). Stale prices pause proposals with an alert.

Each proposal is **compact** (about 15 lines): a headline that says BUY (bet on a rise) or SHORT (bet on a fall:
sell first, buy back by 15:10), the suggestion and its three scores, every number (entry, target and stop with
the rupees at each, margin, risk), and one line each for the reasons for, the risk against, the agent, the
reviewer, the market, the track record and news. Buttons under it open the stock in **Groww** (the app, on a
phone that has it; any tradable stock, its address made from the company name) or on **NSE**, and **ℹ️ Full reasons** replies with the long version: what you'd buy or sell,
why now, what you'd make or lose, and a **market check** of Nifty 50,
Sensex, the stock's sector index (Bank Nifty, Nifty IT), whether the price has already run, and the time
left. An **independent risk reviewer** (a second Claude, with no tools, that sees only facts gathered by
code, never the trading agent's pitch) tries to argue against each trade and gives its own verdict in
plain words. The percentage averages three scores: the live checks, the trading agent and the reviewer.
It is not a chance of profit. With **auto mode** off you make the call. With it on (`/auto on|off`, on by default,
dummy money only) a trade is placed without asking only if the suggestion is over 55%, the trading agent itself is
over 50% and the reviewer answered (exactly 55% / 50% is a coin flip and is skipped). The bar rises by 5 for a setup,
market mood, hour, sector or direction (BUY or SHORT) whose track record (8+ outcomes) is losing, and to 60% for the opposite side of a stock already
proposed that day. Otherwise it's skipped, and the day report lists what each skipped trade would have made. Up to 6 auto trades a day;
the weekly brake turns it off. Only real outcomes teach the system: each trade's final result (and what skipped trades
would have made) reaches `stocks.gold.track_record`, which every session reads with the last days' results to calibrate
its suggestions. Rate any proposal with 👍/👎 (buttons or a reaction, for 7 days): ratings are for **your** review on
the dashboard's "Your calls" page and never train the system. The lakehouse table `stocks.gold.trading_decisions` shows later how
your YES and NO calls worked out.

**Tested on paper, never traded** (day and weekly reports, `/shadow`, the dashboard's Intraday page): from 21 Nov,
buying the plan's news and scanner picks at the 09:15 open; shorting a 3%+ gap-up once it breaks its first 15
minutes' low; every auto bar from 50% to 70% and trades sized by their suggestion (0.5x / 1x / 1.5x); no SELLs
while the Nifty 50 is in an uptrend; selling the swing shadows' trades after 5 or 10 days; and each paper fill
against the real minute. From 23 Nov a **selector** picks tomorrow's exit rule, auto bar and entry from the last
20 trading days, with guardrails against luck (30+ trades, and a switch only for a Rs 40-a-trade edge).

Send `/help` (or ask "what can you do?") for every command, with or without the `/`: `/ledger`, `/plan`,
`/exit SYMBOL`, `/news SYMBOL`, `/screen` (the technical scanner's picks, or `/screen SYMBOL`), `/portfolio`, `/shadow` (everything tested on paper), `/analyze SYMBOL`, your own trades with `/buy`, `/short`, `/swing buy|sell`, `/longterm buy|sell` (each order shows its numbers and costs and runs only when you tap Confirm within 3 minutes; marked custom and kept out of the trader's own track record), `/auto on|off`, `/pause`, `/stop` (kill switch), `/resume`. They also appear in the bot's `/` menu, and the bot answers at any time:
within seconds during sessions, within ~2 minutes otherwise (evenings, weekends). A `/pause` sent in the evening
skips the next trading day. `EXIT RELIANCE` closes that position; `LEDGER` gives a statement: balance,
money in use, money free, and open positions with live P&L. Every fill and exit also ends with a one-line ledger.

## Repository layout

```
trader/            Engine, scanner, brief and news (lakehouse), pools, reviewer, track record, exit rules on trial, swing shadows
                   (swing_shadow.py, swing_tech.py, swing_momentum.py) and their holding-period study (swing_hold.py),
                   the selector (selector.py, paper), technical scanner (screen.py), your own trades
                   (custom.py), Groww/NSE links, weekly report, shadow-model summary (model_report.py), export,
                   storage (S3/local), Telegram, MCP server, Lambda handlers. Standard library + boto3 only.
models/            Shadow models for the intraday pool (intraday.py, walkforward.py; scikit-learn, GitHub job only)
jobs/              fundamentals.py (weekly company financials for the lakehouse), longterm_shadow.py (weekly shadow pools:
                   quality picks, momentum top 15 and top 5), model_shadow.py (daily shadow models)
backtest/          Swing and long-term backtests on the lakehouse's NSE daily prices
prompts/           trading_rules.md: the rules Claude follows in a session
infra/
  modules/         secure_bucket: private, encrypted, versioned, HTTPS-only S3 (same as stocks_lakehouse)
  aws/             State bucket, kicker, guardian + responder Lambdas, schedules, IAM, SSM, session CI user
tests/             Unit tests (no network or AWS needed)
scripts/           render_diagrams.sh (re-render docs/diagrams)
.github/           CI (tests, fmt, validate), security checks, Terraform CD (plan on PR, apply on merge),
                   trading session, shadow models (weekdays 16:10), Saturday jobs (fundamentals, long-term shadow),
                   backtests and ledger reset (manual)
docs/              The documents below; docs/diagrams/ holds diagram sources and images
```

## How changes ship

```
edit on dev  ──push──▶  CI: tests, MCP check, terraform fmt + validate
              ──PR to main──▶  terraform plan posted as a PR comment; security checks (CodeQL, zizmor, Checkov, pip-audit)
              ──merge──▶  terraform apply; the next trading session uses the new code
```

`main` only changes through pull requests (same rules as stocks_lakehouse).

## Documentation

Start with the [wiki](docs/wiki/Home.md): how it works, strategies and shadow tests, Telegram commands, FAQ.

| Doc | Read it when |
|---|---|
| [docs/PLATFORM.md](docs/PLATFORM.md) | The whole platform with stocks_lakehouse: diagram, daily timeline, contracts, security, costs |
| [docs/SYSTEM_PLAN.md](docs/SYSTEM_PLAN.md) | The complete system plan: pools, phases, rules, backtests, risks, decisions |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How it fits together and why it's built this way |
| [docs/SETUP.md](docs/SETUP.md) | Setting it up: every step in order, Windows commands |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | Day to day: changes, rules, monitoring, secrets |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Something failed |

## Laptop mode (optional)

The same tools run locally in Claude Desktop with state in `journal/`: copy `.env.example` to `.env`, run
`pip install -r requirements.txt`, test with `python trader/server.py --test`, then add
`trader/server.py` as an MCP server in Claude Desktop. Don't run laptop mode while GitHub sessions are on:
only one program can read the Telegram bot at a time.

*Mock trading with dummy money for learning. Not investment advice.*

## Licence

Copyright 2026 Viren Baria. Licensed under the [Apache License, Version 2.0](LICENSE); see [NOTICE](NOTICE).
