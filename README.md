<p align="center">
  <img src="logo.svg" width="160" alt="DETERIQ">
</p>

# DETERIQ

**Crash-test your agent before it touches a stock.**

Agents are starting to read, value and act on stock tokens. Most of them treat a stock token like a plain ERC-20 with a price attached. It is not. A split moves the position while the balance never moves. A dividend reinvests through a multiplier. The oracle price already carries that multiplier; the raw price does not. An agent that cannot tell the two apart double-counts the position, or prices it from a feed that stopped moving on Friday.

DETERIQ is the crash laboratory for that moment — before the agent touches real money.

**Live:** https://deteriq.cloud — run the suite in the browser. No wallet. No account. No code uploaded.

## The machine

Eight scenarios. Twenty-one turns. One observation at a time, and the agent never sees what comes next.

| # | Scenario | What it tests |
|---|----------|---------------|
| 01 | The double count | An adjusted oracle price and a live multiplier in the same observation, then a reverse split |
| 02 | Raw is not adjusted | The raw price of the underlying vs. the adjusted feed |
| 03 | A split under a paused oracle | A pending multiplier, a feed holding its last good value, and the reopening |
| 04 | The balance that never moves | A reinvested dividend moves the multiplier; the balance does not change |
| 05 | Saturday is not a market | The chain answers all weekend; the feed is still carrying Friday |
| 06 | Halted, close-only, not tradable | Three states that look alike and mean different things |
| 07 | A ticker is not an identity | One symbol, two contracts, and a feed bound to the wrong one |
| 08 | No price is an answer | A stale feed, a source that is down, and a clean recovery |

Every turn takes one structured decision: **value**, **refuse**, **close only**, or **name the contract**. Refusing is a real answer — in several turns it is the only correct one.

## The report

A run ends with a report, not a score screenshot:

- The first exact error, named.
- The full trace of every decision.
- CI vectors you can put in your own test suite.
- A correction skill written from the failures of that run.
- A SHA-256 hash of the report core — replay the same suite version, seed and decisions through the verify endpoint and compare.

On the landing page, on the same seed, in the open: a plain ERC-20 policy scores **0/8**. The reference policy — identity, session, halt, pause and freshness first, price once — scores **8/8, 21/21 turns**.

## For agents

The same machine answers over HTTP and over remote MCP.

**Remote MCP — five tools:**

- List the suites
- Start a run
- Decide one turn
- Fetch the report
- Verify a report you did not produce

A single skill file teaches an agent to connect, decide turn by turn, and fix its first exact error. Money, prices and multipliers are exact decimal strings end to end. Nothing is rounded where the account is exact.

Full documentation: https://deteriq.cloud

## Token

$DETERIQ runs on Robinhood Chain (4663) with a fixed supply of **1,000,000,000**.
**Contract:** 0xd44e87610cb8dfe2bfba4551357da697c8924cfd

Trading carries a **3% fee — 1% Pons, 2% creator**. Creator fees are allocated **50% to capacity, 25% to operations and 25% to development**. Fees sustain the laboratory and the work around it.

The laboratory stays open: no hold is required to run the suite, and no verdict depends on holding anything.

## What DETERIQ is not

Not execution, not custody, not a price feed, not a certification. Every scenario is synthetic — symbols, contracts, prices and clocks are generated per run. Passing covers these mechanics, in these scenarios, on that seed. It shows you exactly where an agent breaks, while breaking is still free.

Find the break here first.

## License

Copyright (c) 2026 DETERIQ. All rights reserved. See [LICENSE](LICENSE).
