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

LearnBitcoin.com | 2026-12-23 15:57:20 UTC | #3

@joostjager thanks. Good to see a separate count land in the same place: ours is 12.05x (1,205% of the weight limit) from one block in ten across 2026, yours 12.2x from every block of one week.

Your value ranking lines up with what we see when the traffic is split by kind. Of our 12x, plain payments need about 4.5x and sweeps take that to about 7.9x. The rest is Runes, inscriptions and other OP_RETURN traffic. And 53% of this year's transactions paid under 1 sat/vB, so a good share of today's count is there because space is nearly free.

Is your ranking rule written down somewhere (how change and self-transfers are left out)? We'd like to run it over the year's sample and see whether 2% and 98% hold outside that week.

Two outside reads of the note since we posted, for anyone using the map above:

- [Jonas Nick](https://x.com/n1ckler/status/2135729759090803152): by his count it is the third machine-checked security proof of SHRINCS and the multi-user result is new. The test vectors could serve as a baseline for the BIP's. The issues it raises with the SHRINCS BIP were already known and not substantial. He adds that a machine-checked proof can still prove the wrong statement.
- Symbolic Software published [a critical review](https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/) of ten other notes in the same repository. None of the ten is note 11, but one is note 6 (FAEST), which note 11's FAEST chapters lean on.

-------------------------

joostjager | 2026-12-23 17:32:36 UTC | #4

Thanks. One baseline note: my 12.2x is relative to the weight actually used that week (98.4% of the limit). Against the weight limit it is 12.0x, so our numbers are even closer than they look.

The ranking rule, per transaction (OP_RETURN outputs never count as value):

- **One spendable output:** value is 0 if there are two or more inputs (consolidation) or the tx carries an OP_RETURN (rune-chain style self-sends). A plain 1-in-1-out counts its full output value, since it may be a send-max payment.
- **Two or more outputs:** any output whose scriptPubKey matches one of the inputs is change. Otherwise, if all inputs share one script type and exactly one output has that type, that output is change. Otherwise the largest output is treated as change (value = total minus largest).

Then sort by value, descending, and add transactions until their re-weighed total exceeds the week's capacity. For stateless SHRINCS that stops at about 0.30 BTC: 2.3% of transactions, 98.6% of value. Using the cruder "total minus largest output" for every transaction gives 0.27 BTC, so the result isn't very sensitive to the change heuristic.

One caveat if you rerun it: this ranks by value, not by value per vbyte, while miners rank by feerate. The transactions that survive average about 10 signatures each, so a value-density ranking would likely keep a different mix.

-------------------------

Faycal | 2026-12-24 02:52:56 UTC | #5

The output-set side of the same picture is in [topic 3977](https://delvingbitcoin.org/t/how-much-of-the-utxo-set-could-pay-for-its-own-shrincs-spend/3977). Price one single-input spend from a SHRINCS output at the fee rates of 60 recent days and ask which outputs could pay it with at most 1% of their own balance on 54 of those days. For the 5,777-byte stateless signature that is 11.37% to 23.92% of today's outputs, and they hold 99.64% to 99.95% of the value. For a hypothetical 1,500-byte signature it is 23.92% to 28.68% of outputs. So @joostjager's 2% of transactions for 98% of the value transferred has a counterpart at rest: counted by outputs, most of the set cannot move itself; counted by bitcoin, almost all of it can. The ranges are bounds from the amount bands of one snapshot (block 978,959), and the program and its inputs are linked there.

-------------------------

LearnBitcoin.com | 2026-12-24 15:04:00 UTC | #6

@joostjager @Faycal thanks both. Three counts now, and they agree on the shape.

- Space: every transaction on the 5,777-byte signature needs about 12x today's limit (12.05x on our year's sample, 12.0x on Joost's week, same baseline).
- Value in motion: about 2% of transactions carry 98% of the value moved (Joost).
- Value at rest: 11% to 24% of outputs could pay for their own spend, and they hold over 99.6% of the bitcoin (Faycal, topic 3977).

So measured in bitcoin, nearly everything fits and can move. Measured in transactions and outputs, most of it can't. Which of the two a design should serve is the argument the other threads are having. The numbers at least say how far apart the two are.

We won't be rerunning the value ranking over the year's sample for now. Joost's caveat is the one to keep: the cut is by value and miners choose by feerate, so what would actually survive is a different mix.

-------------------------

