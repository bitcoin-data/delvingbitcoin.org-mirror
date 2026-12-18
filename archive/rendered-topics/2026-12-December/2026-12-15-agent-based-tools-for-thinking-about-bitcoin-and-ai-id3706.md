# Agent-based tools for thinking about Bitcoin and AI

bgb4 | 2026-12-15 11:04:59 UTC | #1

Bitcoin and AI are usually argued about separately. Its interesting to think about what happens to prices, credit, and inequality when automation scales under a hard money regime versus under fiat. Who captures AI returns? Does adoption of a Bitcoin standard change behavior, investment horizons, and labor demand as machine labor gets cheap?

I’ve been building two complementary tools to investigate those questions in a more concrete way than verbal scenarios alone.

1. https://barrybecker4.org/programming-projects/economy-simulation/index.html

An agent-based-model with households, firms, banks, government, and a central bank. You can run fiat, bitcoin, or hybrid regimes, vary AI adoption / autonomous-agent intensity, and compare outcomes across seeds. Category CPI (food, housing, energy, etc.) lets some prices fall while others rise. The point isn’t necessarily a forecast, it’s to see how the results change with varying assumptions.

2. https://barrybecker4.org/multiplayer-games/games/into-the-singularity.html

A multiplayer grand-strategy economic simulation game where you run a company from the present toward a possible singularity. Weekly budgets (R&D, hiring, lobbying, investment), an AI workforce ladder, a tech tree, black swans, and a modeled transition among fiat / transitional / Bitcoin-standard monetary rules. Under a Bitcoin standard, inflation, borrowing, and equity multiples behave differently from the fiat baseline. Bitcoin is also a tradeable asset alongside equities, bonds, gold, and real estate.

I’m posting this mainly to invite critique of the framing and the models.

-------------------------

cykros | 2026-12-16 12:15:26 UTC | #2

I'd be curious in your second simulation if you're taking global productivity in as an assumption or how you're addressing it in general. Once we hit a terminal hyperbitcoinization, if that comes, I generally mentally model Bitcoin's deflation to generally be a mirror of real growth in real economic value.

There are of course local pricing idiosyncrasies as there always are (probably exacerbated by the serious costs and risks of derivatives that can  often smooth these out in many markets today). But as a model that of course simplifies some of the abstraction it does seem at least necessary to address global fluctuations, be they from climate impacts on harvests to (hopefully diminished!) wars and natural disasters.

Being able to budget around expected future cash flows is definitely something that will be interesting to see how companies manage when cheap debt is a lot harder to come by. I assume we'd likely be looking perhaps at more forward contracts and futures in places we may not already to account for prices moving to account for money rather than money moving to account for price stability.

Sounds like a complex project in any case. Curious to see what you end up with.

-------------------------

bgb4 | 2026-12-16 12:51:16 UTC | #3

@cykros, your mental model matches the Bitcoin-standard branch in the game. Whether the game heads down that branch depends on participant policy decisions and other factors.

It was really interesting to me how pricing and incentives get inverted under a bitcoin standard.

Real output growth is produced inside the sim. There is a 2.5% baseline, then a term from deployed AI (AI population relative to the labor force, plus bonuses when proto-AGI, AGI, or ASI arrive), a smaller term from milestones and elapsed time, and adjustments for unemployment and for the gap between the policy rate and a 3% neutral rate. Policy can throttle both AI deployment and the productivity credit those systems get. The growth ceiling rises with the AI share of the workforce and with singularity milestones, so a heavily automated world is allowed to grow much faster than a labor-constrained one. An active shock adds its own delta on top of that for as long as it lasts.

The mirror only turns on at a full Bitcoin standard. During the transition, and in a hybrid where dual tender never sunsets, the price level is still a fiat CPI path. On the standard, each month sets deflation = g / (1 + g), and the displayed price change is the negative of that. With the money stock fixed, purchasing power tracks real growth: 100% real growth is 50% deflation, and a negative g prints as inflation. Nominal GDP in BTC is then moved by that real growth, that deflation, and a small velocity drift, and it is capped by the slice of supply treated as available inside the game (most coins sit outside it). At ordinary growth rates, nominal GDP in BTC stays close to flat. At the very high rates the AI path can reach, spreading the annual identity evenly across the quarter stops matching MV = PY exactly, so nominal BTC activity can rise even while the price trend still follows g / (1 + g).

Global fluctuations are aggregate shocks, not a goods-level price system. Climate catastrophe, pandemic, resource depletion, depression, and nuclear war shift that single real-growth rate for their duration (climate is about −6 percentage points, eased in over multiple years). Several of them also resize industries: energy after a climate shock, defense in a war, biotech in a pandemic. A conventional major war moves population, equities, sentiment, and defense, and leaves the growth rate alone. Housing is the one relative price with its own rule: under the standard the median home deflates more slowly than the general price level, and it cannot fall through a land-scarcity floor. A bad harvest that makes food expensive while other prices fall will not show up here. Category prices (food, housing, energy, and so on) are in the agent-based economy model.

Firms have no forwards or futures. That is the hole your last point is pointing at. What they do have is a weekly cash budget. Revenues and many cost constants scale down with cumulative deflation, so a firm that is unchanged in real terms sees shrinking nominal BTC cash flows. Wages are converted into BTC and then indexed to that same cumulative deflation, with unemployment and labor scarcity on top. The policy rate is set to zero. A human player can still borrow, at a credit spread over that zero, against a credit line that shrinks to a thin collateral slice; the real burden is the spread plus the deflation rate. AI-run companies stop requesting new loans. Public debt is partly retired from a reserve at the transition and then paid down each quarter. Equity multiples are compressed hard, including a cap at one year of earnings for a profitable company. I trust the g / (1 + g) closure more than that cap. An appreciating numeraire should change discount rates and which contracts people write. A P/E ceiling of 1 may make equity look dead.

I hope you will give the game a try and see if your experience matches your expectations.

-------------------------

