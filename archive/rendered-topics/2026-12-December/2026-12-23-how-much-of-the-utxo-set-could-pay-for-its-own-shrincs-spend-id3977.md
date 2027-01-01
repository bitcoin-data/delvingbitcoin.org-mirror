# How much of the UTXO set could pay for its own SHRINCS spend?

Faycal | 2026-12-25 23:43:02 UTC | #1

In my [first topic](https://delvingbitcoin.org/t/reducing-the-stateless-shrincs-signature-size-constructions-trade-offs-and-open-research/3454) I asked how much of the stateless signature we could save. In the [second](https://delvingbitcoin.org/t/what-survives-an-elliptic-curve-break-ownership-recovery-and-migration-of-existing-coins/3637/3) I counted what was unspent at block 978,959. I wanted to put those questions together. For someone coming back with a backup and one output to spend, how much difference would a smaller signature actually make?

I had a round design target of 1,500 signature bytes in mind. An early calculation seemed to agree with it, but I had picked an input of 100,000 sats and a 1% fee allowance myself. I went back to the output amounts and historical fees to see how much of that result survived.

**The most striking result was the difference between counting outputs and counting bitcoin.** With a hypothetical 1,500-byte signature, a fee limit of 1% and a requirement to fit on at least 54 of the 60 days studied, the range is **23.92–28.68% of outputs**, accounting for **99.948–99.985% of unspent value**. These are outputs. The number of owners is unknown.

## What went into the calculation

Section 3.7 of that post grouped outputs by the number paying the same script. For this calculation I used the 15 amount bands preserved in [Hex Pax’s recheck of the Presidio estimate](https://gist.github.com/anlan666/711de4b0dc6e3a93bcb83ff3dc5cd5c3). They are for exactly the same block and reconcile with §3.2 at 161,904,457 outputs and 2,012,151,984,183,232 sats. The grouping loses information inside each band, so I give bounds, each rounded to the last digit shown.

The transaction is the **subsequent spend** from a [Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) SHRINCS-only leaf. The initial transfer into it pays for the old spending conditions. I give each output amount the same hypothetical transaction, one input to one 43-byte P2MR output with no change, depth one, 48-byte key plus its type byte, default sighash and no annex. Hex Pax’s recheck prices the same later spend, 254 vB at 548 bytes and 1,562 vB at 5,777. Like it, I bound counts from the band totals alone.

For signature lengths from 253 through 65,535 bytes the weight calculation is

```text
W = 94 × 4 + 2 + 1 + 3 + (1 + 51) + (1 + 33) + S = 468 + S
v = ceil(W / 4)
```

I used the [daily mean of each block’s median rate](https://flashfinanceusa.com/data/crypto/bitcoin-fee-rate/) from 20 October to 18 December 2026, the last 60 complete UTC dates in the two fee tables when I checked. I price each sweep at that reference rate, rounding up to a whole satoshi. This does not predict confirmation. The 54th cheapest day was 1.94 sat/vB. The 1% and 54-day requirements are assumptions anyone can change.

| Signature | Sweep | Fee at 1.94 sat/vB | Minimum input for 1% | Share of outputs passing |
|---|---:|---:|---:|---:|
| Draft stateless, 5,777 B | 1,562 vB | 3,031 sats | 303,100 sats | 11.37–23.92% |
| Mixed layers, 5,131 B | 1,400 vB | 2,716 sats | 271,600 sats | 11.91–23.92% |
| Hypothetical, 1,500 B | 492 vB | 955 sats | 95,500 sats | 23.92–28.68% |
| Shortest stateful, 548 B | 254 vB | 493 sats | 49,300 sats | 23.92–34.29% |

The 5,131-byte row is a research construction with an open security analysis. The 1,500-byte row is just a size. The shortest stateful path requires reliable state. No grouping or fee sponsorship is assumed.

For a band with `n` amounts in `[L,U]` and sum `M`, let `k` count amounts at least `T`, with `L < T ≤ U`. For any such count,

```text
kT + (n−k)L ≤ M ≤ kU + (n−k)(T−1).
```

Solving for the smallest and largest integer `k` gives the bounds. One adds the bands entirely above the threshold. No interpolation is required.

I also tried the 10th-percentile column of that fee table in place of the median. The 54th cheapest day is then 1.25 sat/vB and the 1,500-byte row becomes 23.92–31.83%. The lower bound is the count of outputs holding at least 100,000 sats, so it does not move.

## Two things that surprised me

First, the median output can be bounded much more closely than its 1,000–9,999 sat band suggests. There are 63,777,009 outputs of 10,000 sats or more. Reaching half the set requires 17,175,220 more from the band below. Its 23,507,599 outputs total 90,547,800,196 sats. Putting at least 1,000 sats in each leaves a maximum possible median of

```text
1,000 + floor((90,547,800,196 − 23,507,599 × 1,000) / 17,175,220)
= 4,903 sats.
```

At 1%, that buys at most 25 vB at the reference rate. The stripped transaction alone is 94 bytes. Even removing the signature entirely would leave a standalone sweep beyond that budget.

Second, pricing one sweep at the day’s reference rate and matching what a miner earned give very different answers. The 492 vB sweep fits a 1,000-sat budget on 54 of 60 dates. Reserve 4,000 WU for overhead and 2,030 such sweeps fit in a block. If they alone have to reproduce the [average fees per block](https://flashfinanceusa.com/data/crypto/bitcoin-transaction-fees/) observed on each date, the same budget works on only 25 dates. mempool.space’s own per-block fee totals give the same 25. The second comparison assumes identical sweeps filling the block and says nothing about how demand would adjust.

I would drop the idea of a single economically optimal signature length. For any fixed spending conditions in this model a smaller signature is weakly better. A useful target needs a stated budget, a fraction of days, and a unit of coverage.

## One count that would settle a concrete question

A quarter of the set requires 40,476,115 outputs. Exactly 38,726,478 have at least 100,000 sats. At 1,500 bytes, reaching one quarter depends entirely on whether **at least 1,749,637 outputs had between 95,500 and 99,999 sats inclusive**. The published bands allow either answer.

Does anyone who retained a snapshot at 978,959 have that aggregate count? More generally, I would be interested in a cross-tabulation by amount and number of outputs per script. How much of the small-output tail has another input on the same script with which it might share a cost?

*Amount data by [Bitview (bitview.space)](https://bitview.space/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), regrouped here from the recheck linked above, as read on 19 December 2026. Fee summaries from Flash Finance US using mempool.space, and mempool.space’s per-block figures, retrieved 19 December 2026; the live tables roll forward. The proposal is cited as its first post read on 22 December 2026, last edited 17 December. [BIP 141](https://bips.dev/141/) and [BIP 360](https://bips.dev/360/) give the weight and control block rules. The script that reproduces every figure here is [in my repository](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/spend-affordability).*

-------------------------

