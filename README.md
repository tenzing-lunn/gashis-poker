# Gashi's Poker

A poker trainer built like a quant course. Every decision at the table is tied to
the number behind it: learn the math, drill it until it's fast, then use it
against bots and get graded in big blinds of EV lost.

**Live:** https://gashis-poker.vercel.app

## What's in it

| Room | What you do |
|---|---|
| **Learn** | A 10-module course, from combinatorics and pot odds to game theory and variance, with an interactive widget in each lesson |
| **Drill** | Timed mental-math rounds on outs, equity, pot odds and combos |
| **Play** | No-limit hold'em against rule-based bots with distinct styles, or at a private table with friends |
| **Review** | Each hand graded decision by decision, with the math shown |
| **Lab** | Equity calculator, push/fold solver, a Kuhn poker CFR visualizer and a heads-up river solver |

## What is exact and what isn't

Full no-limit hold'em can't be solved in a browser, so the app says which numbers
are exact:

- **Exact:** hand odds, equity, combinatorics, pot odds, toy games (Kuhn, AKQ) and
  heads-up push/fold equilibrium.
- **Exact against the bot, not against perfect play:** postflop grading. The bots
  are our own code, so the range a bot holds after its actions is known exactly,
  and the EV of your call against that opponent is computable. That teaches
  exploitative play. It is not solver output.
- **Heuristic:** 6-max preflop opening charts, labeled as a starting point.

## How it's built

Next.js and TypeScript, with the math in pure TypeScript modules that have no DOM
and run unchanged in Web Workers.

- **`lib/poker`**: cards, seeded shuffling and a hand evaluator.
- **`lib/engine`**: the hold'em state machine. Each hand is an immutable state;
  `applyAction(state, action)` returns a new one. It handles blinds, min-raises,
  side pots and odd chips.
- **`lib/gto`**: game trees, vanilla CFR and CFR+ (counterfactual regret
  minimization, the standard algorithm for computing poker equilibria), exact best
  response and exploitability, a push/fold solver on a precomputed 169×169
  preflop matrix, and a river subgame solver using Discounted CFR.
- **`lib/sim`**, **`lib/grading`**, **`lib/bots`**: equity simulation, EV grading
  and bot policies.
- **`table-server/`**: multiplayer on a Cloudflare Worker, one Durable Object per
  table, over WebSockets. See [MULTIPLAYER.md](MULTIPLAYER.md).

## How it's checked

The math is tested against code that shares nothing with it:

- **An independent Python oracle** (`oracle/`), standard library only, with its
  own evaluator and exact equity. Its slow mode enumerates all 133,784,560
  seven-card hands.
- **A fuzz test against [pokerkit](https://github.com/uoftcprg/pokerkit)** that
  replays 2,000 hands and compares every decision the engine makes.
- **100,000 seeded random hands** with invariants checked at every step.
- **CFR results cross-checked** against OpenSpiel and Kuhn poker's analytic
  equilibrium.

About 500 Vitest cases in all.

## Run it

```bash
npm install
npm run dev            # http://localhost:3000
npm test               # Vitest
npm run test:slow      # exhaustive evaluator check (minutes)
python3 oracle/test_oracle.py
```

Multiplayer needs the table server running: `cd table-server && npm run dev`,
then set `NEXT_PUBLIC_TABLE_SERVER_URL` (see `.env.example`).

## More

[PLAN.md](PLAN.md) has the build plan, [RESEARCH.md](RESEARCH.md) the learning
research behind the drills, and [DESIGN.md](DESIGN.md) the visual direction.
