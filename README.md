# Trading Fleet: a multi-agent trading research system built on Grok Bot

**A 12-bot specialized trading fleet plus 19 trading tutor bots (49 Grok bots in total), where each bot has one job, works with alerts and research only, and leaves every trading decision to a human.**

Built by Mike (The Observer) · X: [@UncleMikeyLA](https://x.com/UncleMikeyLA) · GitHub: [MikeAir808](https://github.com/MikeAir808)

**Built with:** designed and operated entirely with Grok Bot (long-lived agents with memory, routines, and bot-to-bot handoffs).

> This repository documents the system's architecture. It contains no trading logic, keys, or account data, and nothing here is financial advice.

---

## 1. Summary

The Trading Fleet works like a team of specialists. Bots that watch the market and collect research feed a daily archive and a setup-writing bot, and a live co-pilot brings it all to Mike. One weekly bot grades the alert watcher's past alerts against what price did next and suggests threshold changes, which Mike approves or rejects. The fleet is one piece of Mike's larger **Trading OS**, which is still a work in progress.

### Why single-job bots?

A bot with one narrow job is easier to check and harder to confuse. It has less room to make things up, its output can be graded against a clear standard, and its thresholds can be tuned one at a time without side effects on the rest of the fleet.

## 2. Architecture

### Roles

| Layer | Bots | Job |
|---|---|---|
| **Watch & collect** | Scanner, Hyperliquid Flow, Intel Collector, Alpha Hunter, Bookmark Miner, Video Analyst | Watch markets and public sources, then write short, sourced notes. |
| **Archive** | Brief Vault | Files each day's collector output by bot and date into one bundle. |
| **Synthesize** | Setups | Turns new intel into at most 1–2 setup ideas, or reports "no setup." |
| **Decide support** | Rooster (Co-pilot) | Mike's live trading co-pilot. It pulls in what the fleet produced and reviews his ideas in real time. |
| **Feedback** | Threshold Tuner | Grades Hyperliquid Flow's alert log weekly and suggests one threshold change. |
| **Manage** | PM, Chart General | PM keeps the roadmap and status. Chart General maintains TradingView chart layouts. |

### How work flows

1. Watchers and collectors gather raw material: exchange data, charts, on-chain and whale activity, public catalyst clues, X bookmarks, and trading videos.
2. Brief Vault packages each day's collector output into a dated bundle with an index that lists what came in and what's missing.
3. Setups runs when a bot tells it new intel arrived. It proposes 0–2 ideas and never invents a candidate.
4. Rooster brings fleet output into Mike's live trade conversations. **Mike makes every final call.**
5. Hyperliquid Flow logs the price at every alert and again about 1 hour later. Every Friday, Threshold Tuner grades those alerts.

```mermaid
flowchart LR
    subgraph SRC["Intel sources"]
        HL["Hyperliquid API"]
        TV["TradingView charts"]
        OC["Public on-chain / whale sources"]
        PC["Public catalyst clues (repos, docs, listings)"]
        XB["X bookmarks"]
        VID["Trading videos"]
    end

    subgraph COL["Watchers & collectors"]
        SCN["Scanner"]
        HLF["Hyperliquid Flow"]
        INT["Intel Collector"]
        ALP["Alpha Hunter"]
        BKM["Bookmark Miner"]
        VDA["Video Analyst"]
    end

    TV --> SCN
    HL --> HLF
    OC --> INT
    PC --> ALP
    XB --> BKM
    VID --> VDA

    BV["Brief Vault<br/>(daily archive)"]
    INT --> BV
    ALP --> BV
    BKM --> BV
    VDA --> BV

    SET["Setups<br/>(0–2 ideas)"]
    SCN -- "new-alert ping" --> SET
    HLF -- "new-alert ping" --> SET
    BV -- "brief ready" --> SET
    SCN -- "alert" --> ROO
    SET --> ROO["Rooster (Co-pilot)"]

    MIKE(["Mike: makes every final call"])
    ROO --> MIKE

    TT["Threshold Tuner<br/>(weekly grading)"]
    HLF -- "alert log: price at alert + 1h later" --> TT
    TT -- "one suggested threshold change" --> MIKE
    MIKE -- "approves / rejects" --> HLF

    PM["PM (roadmap & status)"]
    CG["Chart General (TradingView layouts)"]
    PM -.-> MIKE
    CG -.-> TV
```

## 3. The 12 trading bots

| Bot | What it does | What it never does | Trigger / schedule |
|---|---|---|---|
| **Scanner** | Live market scanner. Alerts when price nears or crosses levels Mike set for SOL, BTC, or HYPE. | No confluence scoring, trade calls, entries, or sizing. Charts are look-only. | Every 30 min. It pings Mike, Setups, Rooster, and PM on each new alert. |
| **Hyperliquid Flow** | Alert-only watcher for funding extremes and open-interest jumps on BTC, SOL, HYPE, and ZEC, using the Hyperliquid public API only. Logs the price at each alert and about 1 hour later. | No setups, sizing, or trade calls. Doesn't guess when data is missing. | Every 15 min. Pings Mike and Setups on each new alert. |
| **Intel Collector** | Collects, structures, and deduplicates public on-chain and whale-movement intel. | No trades, signals, or opinions. | Scheduled watch |
| **Alpha Hunter** | Finds early public crypto catalysts (for example, new asset support showing up in public code repos or docs) and writes a short daily digest. Every item is labeled UNVERIFIED. | No trade calls, private or paywalled data, or posting anywhere. Doesn't track wallets (that's Intel Collector's job). | Parked until Mike turns it on. Then one digest a day. |
| **Bookmark Miner** | Mines Mike's X bookmarks for research and sorts each item as STEAL / LAB / REFERENCE / TRASH for human review. | Read-only on X. Sorting an item doesn't approve building it or trading on it. | On demand only, continuing from a saved checkpoint. |
| **Video Analyst** | Turns approved trading-analysis videos into structured briefs, with visible chart levels kept separate from spoken claims and inferences. | No trades and no conviction transfer. Doesn't invent prices from vague spoken phrases. | Daily upload watcher |
| **Brief Vault** | Archivist. Files each day's collector output by bot and date into a bundle with an index of contents, coverage, and gaps. | Doesn't collect new intel, trade, or synthesize setups. Never invents content. | Weekday evenings. Silent when nothing new came in. |
| **Setups** | Synthesis. Turns scanner alerts and intel into at most 1–2 setup ideas, each with an invalidation, checked against Mike's locked checklist. | Never places trades, sizes positions, or auto-trades. Never invents a candidate. | When another bot pings it that new intel arrived. |
| **Rooster (Co-pilot)** | Mike's live trading co-pilot. All his trade talk goes here first. It pulls in what the other fleet bots produced and reviews his ideas, decisions, and risk in real time. | Never places trades. Mike makes every final call. | On demand (live chat) |
| **Threshold Tuner** | Weekly grader of Hyperliquid Flow's alert log. Suggests whether one funding or open-interest threshold should move. | Never changes a threshold itself. Doesn't watch markets or give trade alerts. | Weekly, Friday evening |
| **Chart General** | Maintains Mike's TradingView chart layouts and handles any chart fix he asks for. | No trades, signals, or sizing. | On demand |
| **PM** | Project manager for the fleet. Owns the roadmap, sequencing, and status (Now / Next / Later / Done). | No code, trades, or intel collection. Parks new ideas instead of chasing them. | Weekday morning check-in with Mike's one next step |

### Hyperliquid Flow thresholds (general)

- **Funding:** the hourly rate × 8, shown as an "8h-equivalent." BTC alerts above +0.05% or below −0.03%. SOL, HYPE, and ZEC alert above +0.08% or below −0.05%.
- **Open interest:** BTC alerts on a 3% or larger change in a 15–30 minute window. SOL, HYPE, and ZEC alert on 6% or larger.
- If the API rate-limits a request, it waits 60–90 seconds and retries once before reporting "data missing."

## 4. The feedback loop

Most alert systems never check whether their alerts meant anything. This fleet does.

1. **Log.** After every alert, Hyperliquid Flow writes the price at the moment of the alert and the price about 1 hour later, with the % move, into the same log entry.
2. **Grade.** Every Friday evening, Threshold Tuner counts alerts per coin and signal since the last review. It grades each alert from the log alone. An alert counts as **noise** if price moved less than about 1% in the signal's direction over 1 hour. A tag from Mike or Rooster overrides the rule.

   *Illustrative example (made up, not real data):* a SOL funding alert fires at +0.09% (8h-equivalent). One hour later price has moved 0.3% in the signal's direction, so it's graded **noise**. A BTC open-interest jump alert is followed by a 1.4% move in the signal's direction, so it's graded **useful**.

3. **Suggest.** If the pattern is clear, it suggests **one** simple change. For example: "BTC OI threshold fired N times, most of them noise. Suggest raising it."
4. **Approve.** Threshold Tuner never changes anything. Mike approves or rejects. After a yes, Hyperliquid Flow applies the change and logs the old number, the new number, and the date.

To avoid reacting to thin data, it stays quiet until there are 2+ weeks of alerts and a signal has fired 10+ times.

## 5. Design principles

- **One job per bot.** Every bot has a written job and a written list of anti-jobs (things it never does, even if asked). That keeps lanes clean and handoffs clear.
- **Alert-only by default.** Watchers alert and log. Nothing in the fleet places trades.
- **A human approves changes.** Rule changes, threshold changes, and every trade go through Mike.
- **Long-lived agents, not one-off chats.** Each bot keeps memory, runs on scheduled routines, saves checkpoints, and logs its output, so it picks up where it left off.
- **Evidence over guesses.** If data is missing, bots say "data missing" or mark a check "unverified." They don't fill the gap.
- **Files are the source of truth.** Bots hand off through shared logs and daily bundles, not chat memory.
- **Quiet unless something qualifies.** No filler reports.

## 6. Trading tutor bots (19)

Each tutor follows the same pattern: a placement chat, lessons with check questions, quizzes, a final exam, and saved progress. After the course it keeps drilling weak spots. Tutors give no buy or sell calls.

Market Structure · Market Microstructure · Time Frames · Top-Down Approach · Trendlines · Horizontal Support/Resistance · Retests · Candlestick Charts · Candlestick Retests · Pattern Failure · First Trouble Area · RSI · Ichimoku Cloud · Funding, OI & Leverage · Entry Triggers · Daily Open Trade Strategy · Overthrow for Stop Losses · Trade Management · Risk Management

## 7. Other projects

- **[Round Table](https://github.com/MikeAir808/round-table)** *(separate project, work in progress, 1.5.0 release candidate)*. An app built with Claude Opus. You plug in your AI subscriptions, and the AIs debate each other's answers so you can compare them.
  - **Synthesize mode:** merges every model's answer into one cohesive answer.
  - **Red team mode:** the models pick apart each other's answers.
  - **Chairman:** assign one model (for example, Claude) to judge the other 2 or 3 as they debate.
- **Trading OS** *(work in progress)*. A larger trading platform that the fleet feeds into, including a morning review with trade candidates and trade-management tools.

## 8. What's next

- **Execution bot (planned).** A bot that places trades, starting on **paper trading with hard limits** (max position size, max daily loss) before it touches real money.
- **Fleet reshape (planned).** A dedicated LL chart-reader bot, a trade journal, a risk officer that can veto, and a performance analyst that grades bots and trades.
- **Finish Roundtable and Trading OS.**

---

*Status notes are kept honest: some fleet bots are active, some run only on demand, and some are parked until Mike turns them on. This README describes how the system is designed, not trading results.*
