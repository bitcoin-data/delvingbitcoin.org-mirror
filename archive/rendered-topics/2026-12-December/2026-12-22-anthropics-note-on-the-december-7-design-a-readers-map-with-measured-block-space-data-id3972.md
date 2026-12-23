# Anthropic's note on the December 7 design: a reader's map, with measured block-space data

LearnBitcoin.com | 2026-12-22 23:55:17 UTC | #1

Disclosure first: we drafted this with Claude's help, the model that wrote the note, so weigh the summary accordingly. 

The measurements below are ours and the scripts are public.

On December 22 Anthropic published a set of cryptography notes. [Note 11](https://github.com/anthropics/crypto-notes/tree/main/notes/000011-bitcoin-upgrade) is a 17-chapter review of the [December 7 design](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338). Nobody has brought it here yet, so this is a short map of the parts that bear on the threads now running, with our own numbers where we have them. We have not checked its proofs or run its code.

**What it covers.** The December 7 design. It names neither Waystone nor Hashstone, and its Tripwire chapter is partly overtaken, since Waystone leaves the Tripwire out of the first leaf type. Most of the rest applies to any P2MR output with an elliptic-curve leaf and a SHRINCS backup.

**Findings that bear on the current threads**

- **Contracts (ch. 2).** One backup leaf is enough for a single owner and not for a contract. If a channel's exit was signed only for the ECC leaf, either party can freeze the other once that leaf is disabled. The note states a "cover condition" for this, and chapter 9 builds a channel that meets it.
- **Backup keys (ch. 4).** A static backup leaf links all of a wallet's spends unless each leaf is salted. It can also spend from the first day, so a signing device that takes the backup leaf's hash from its host can be robbed through it.
- **Validation (ch. 6).** Raising the 520-byte item limit to fit SHRINCS lets a script do ten times the hashing: 3.1 seconds for the worst block becomes 33 on their machine. They suggest restricting what a script may do with a large item.
- **Signing rules (ch. 7).** BIP 340 ported to P-521 line by line gives a nonce so short that one signature reveals the key. The seven spare bits in a 66-byte value also make the s < n check matter, where today a verifier that forgets it is never caught.
- **Channels (ch. 9).** A stateless input weighs about 6,000 WU, over the 4,000 WU cap on a fee-paying child under BIP 431. So the fee reserve needs a stateful key even if the channel's own keys are stateless.
- **SHRINCS (ch. 12 to 14).** A bound on forgery across many keys at once, a proof of the 2019 conjecture that Kudinov's analysis relies on, three pitfalls for signing devices, and 156 test vectors built to catch a port that omits a check.

**Block space (ch. 8), next to measured traffic**

The note works from a model payment with two inputs and two outputs. We re-weighed one block in ten of 2026 (4,997 blocks) as if every input were spent from the new output type. Share of today's payments that still fit:

| Inputs signed with | Note 11, model payment | 2026 traffic, re-weighed |
|---|---:|---:|
| P-521 | 71% | 79% |
| P-521 + secp256k1 | 61% | 68% |
| SHRINCS, smallest stateful | 43% | 48% |
| SHRINCS, 5,777 B stateless | 7% | 8% |

The two agree on the shape. Real traffic does a little better in every row, because much of a real block is outputs and data, which don't grow. The baselines differ (theirs is a block of Taproot payments, ours is the traffic as it was), so these are close cousins and not one measurement.

Two more points where the data adds something:

- **Shared signatures (ch. 10).** The note's rule makes a 20-input backup spend about 90% smaller. Across all of this year's traffic, one stateless signature per transaction cuts the total by 42%, from 12 times today's limit to 7 times, because most transactions have one or two inputs.
- **Moving in.** The note puts a million single-key outputs at 70 to 230 blocks. ChainQuery's weekly count has about 13.0 million single-key addresses holding coins behind an exposed key (block 980,886). At one output each that is 910 to 2,990 blocks. It is a floor, since many addresses hold more than one output.

One more thing from chapter 8 that touches the discount idea: they made a valid stateless signature in which 5,072 of the 5,777 bytes are text of their choosing. A lower weight for SHRINCS bytes would be a lower weight for data.

Method and limits of our count: https://delvingbitcoin.org/t/3559/43

Per-block numbers: https://www.learnbitcoin.com/downloads/pq-block-weight-2026.csv

Script: https://www.learnbitcoin.com/downloads/pq-block-weight-2026-script.txt

Weekly exposure count: https://chainquery.com/reports/quantum-exposure

Corrections welcome, above all from the authors of the design and of SHRINCS, who know which of these points were already settled in the threads the note cites.

-------------------------

joostjager | 2026-12-23 07:48:09 UTC | #2

I ran a similar analysis on a week of recent Bitcoin blocks (4.25M transactions) and independently arrived at a block-space requirement of 12.2× for stateless SHRINCS.

An additional dimension I explored was economic value transferred rather than transaction count. By ranking transactions by value transferred, heuristically excluding change and self-transfers, roughly 2% of transactions could fit within today's block-space limits while still accounting for 98% of the value transferred.

While this is not a prediction of fee market behavior, it illustrates how differently the impact of larger signatures looks when measured in terms of economic settlement capacity rather than transaction throughput.

![image|690x388](upload://q40sOhQPTib48IotjV1e0fH8eoy.jpeg)

-------------------------

