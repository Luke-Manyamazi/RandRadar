# RandRadar design notes

The living record of what we decided, why, and what we rejected. Read this before building the next phase. Update it whenever a decision changes.

Last updated: 2026-12-01

## Purpose

RandRadar watches ZAR crypto markets (VALR, Luno, Binance) for price gaps that are tradeable **after all fees, slippage and delays**.

The guiding rule: **watch 24/7 and refuse almost everything.**

## Current status

| Item | State |
|---|---|
| Phase 0 logger | Built, 26 tests passing, endpoints verified live on 2026-11-20 |
| Fee fetching | Built (optional read-only keys). VALR trade-fee endpoint still unverified against a real account |
| 2–4 week study | **Not started yet.** This is the next step |
| VALR account | ID verification in progress (2026-12-01) |

## Findings so far

**2026-11-20 snapshot (one moment, not proof):**
- The USDT premium over the official USD/ZAR rate was about +1.1% (VALR) and +1.2% (Luno).
- BTC on VALR was also about 1.16% above the official-rate price. **The premium is already priced into every ZAR crypto price**, so crypto-only loops between these exchanges don't capture it.
- All routes were under 0.15% gross. Taker fees alone cost about 0.2% per round trip.
- Capturing the premium would need real dollars brought in through the bank (for example, the SDA allowance), and the bank's FX margin eats into it. That's outside what RandRadar models.

The study will show whether routes ever break out of this, for example during volatility, on weekends or at month-end.

## Roadmap

| Phase | What | Gate to move on |
|---|---|---|
| 0. Study | Log real spreads for 2–4 weeks; weekly `analyze.py` reports | Enough gaps at ≥1.2% net that last ≥10s |
| 1. Paper trading | Simulated trades with latency, split balances and rebalancing costs. Owner only | 30 days profitable on paper; capacity measured |
| 2. Choose the business | See table below | Decided by gap duration and capacity |
| 3. Small live trading | Own money only, strict limits | Paper results hold up live |
| 4. Alert product (optional) | Telegram free (delayed) and paid (instant) channels | Legal opinions in hand |

**Choosing the business (Phase 2):**

| Study shows | Build |
|---|---|
| Gaps last minutes | Alert product: a person has time to act |
| Gaps last seconds | Owner-only executor: alerts would be too slow for humans |
| Both | Executor first to prove the edge, then alerts backed by a real track record |

**Capacity decides scale.** If gaps only absorb R20k a few times a week, this is a side income, not a business.

## Principles adopted

From the original ZAR-ARB-BOT prompt:
- No custody of anyone's money. Never ask users for withdrawal-enabled keys.
- Paper trading before live. No leverage. No martingale.
- Every calculation is logged. Learning is statistical and explainable, never black-box price prediction.

From the six-agent trading desk prompt (2026-12-01), implemented as **code, not chat agents**:
- **Separation of duties:** the component that can move money has no authority to choose what gets bought. Nothing approves its own work.
- **Required trade ticket:** before money moves, a ticket must hold the asset and direction, timestamp and data age, entry conditions, evidence, invalidation point, stop, exit plan, maximum size, maximum loss, expected spread and slippage, expiry time, filter decision and risk decision. **If one field is missing, nothing moves.**
- **Risk can only shrink a position**, never grow it. Missing or conflicting limits mean BLOCKED.
- **The executor never improvises.** If the market moves outside the ticket before execution, cancel.
- **The log comes first.** A trade missing from the log counts as never approved.
- **Failure rules:** stale data, missing evidence or conflicting evidence means no trade. A broken data source freezes that workflow. Failed calls never retry forever. An expired approval cancels the order.
- **Daily loss limit reached:** lock the whole desk until the operator explicitly restarts it.
- **Never invent risk limits.** The operator must supply all of them before execution is enabled: markets, capital, risk per trade, daily loss limit, total exposure, open positions, leverage policy, trading hours and approval mode.
- **Dashboard status:** ACTIVE, PAUSED or LOCKED, each traceable to the log.

How the desk roles map onto RandRadar:

| Desk role | RandRadar equivalent | Phase |
|---|---|---|
| SCOUT | Price feeds and the spread calculation | 0 (built) |
| SKEPTIC | Filters: stale data, thin books, slippage, persistence | 0 (mostly built) |
| LOGGER | SQLite log of every calculation | 0 (built) |
| RISK | Position limits, daily loss lock | 1 |
| EXECUTOR | Places pre-approved orders only | 3 |
| ANALYST | Not needed: for arbitrage, the arithmetic is the thesis | n/a |

## Ideas rejected, and why

| Idea | Why not |
|---|---|
| LLM agents in the trade path | Too slow (gaps last seconds to minutes) and not repeatable. Trade decisions must be fixed, testable rules |
| Stock analysis prompts (Claude-for-stocks thread, 2026-11-30) | A different product. Usable in any Claude chat; would distract RandRadar from its one question |
| Fixed slippage estimate (0.15%) | Replaced by walking the real order book for the trade size |
| Selling alerts before the study | No evidence yet that the gaps exist or last long enough to act on |

**Where AI agents may help later:** the slow loop, not the trade path. For example, a weekly reviewer that reads the logs, challenges the results and drafts the report.

## Research filter

When evaluating new ideas, prompts or posts:
- **Keep** ideas that make the system refuse more, check more or log more.
- **Be cautious with** ideas that promise more trades or better predictions.

## Legal notes (not legal advice)

- **South Africa:** crypto assets are financial products under FAIS (FSCA declaration, October 2022). Paid "buy here, sell there" alerts may count as advice, which requires an FSP licence. A disclaimer alone may not be enough.
- **Zimbabwe:** S.I. 99 of 2026 (gazetted 10 June 2026) requires virtual asset service providers to register with the Financial Intelligence Unit (FIU). Whether a signals or information service is covered is unclear.
- **Before charging anyone:** get a written opinion from a South African FAIS compliance specialist and a Zimbabwean lawyer. Consider asking the FIU directly in writing.
- **Unaffected:** running the logger and trading your own money.

## Open questions

1. How often do net gaps ≥1.2% occur, and how long do they last? (Phase 0 answers this)
2. Inventory model or transfer model: does profit require money pre-funded on both exchanges?
3. Capacity: how many rand per month can the gaps absorb?
4. Does the VALR trade-fee endpoint work with a real key? (`python run.py --check-fees`)
5. Is Luno USDT/ZAR deep enough? It showed only 27 ask levels on 2026-11-20.

## Research log

| Date | Source | Takeaway |
|---|---|---|
| 2026-11-19 | Original ZAR-ARB-BOT prompt | Two-layer idea (alerts and owner executor), self-healing, nightly learning. Build only after the study |
| 2026-11-20 | `--check` snapshot | Endpoints work; premium is priced into all ZAR crypto prices |
| 2026-11-30 | Claude stock-trading prompts thread | Not RandRadar's job |
| 2026-12-01 | Six-agent trading desk prompt | Adopted governance rules as code for Phases 1 and 3 |
| 2026-12-01 | n8n workflow tutorial (AdiiX post, "Contractor Callout Automation") | No-code automation. Possible later for the slow loop (delivering reports, admin alerts, alert-channel plumbing). Not for the trade path |
