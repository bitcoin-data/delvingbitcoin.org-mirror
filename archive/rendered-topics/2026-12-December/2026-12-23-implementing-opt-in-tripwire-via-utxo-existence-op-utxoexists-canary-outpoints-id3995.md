# Implementing Opt-In Tripwire via UTXO Existence (`OP_UTXOEXISTS` / Canary Outpoints)

JeremyRubin | 2026-12-23 20:19:10 UTC | #1

Following the recent discussions around **Tripwire** (and its removal from [Waystone](https://delvingbitcoin.org/t/some-thoughts-on-tripwire/3527)), there have been several ideas for making cryptographic "kill switches" opt-in—such as `OP_TRIPWIRE_<curve>`, where a spending path fails once a valid signature for a curve's NUMS point (H) appears on-chain. For example, @ajtowns has proposed [SCRAM](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/100?page=5).

Tripwire maps closely to an old experimental opcode I explored in 2017 [`enable-fun-opcodes`](https://github.com/JeremyRubin/rubits/compare/enable-fun-opcodes): **`OP_UTXOEXISTS`**.

#### The Mechanism: A Canary UTXO Instead of Global Signature State
Rather than introducing special consensus state to track whether a NUMS signature has ever been broadcast, a Tripwire can be modeled directly on the UTXO set:

1. **The Canary UTXO:** Someone creates a publicly known UTXO locked purely to the NUMS point H (e.g., `H = lift_x(SHA256(G))`) with a non-trivial bounty.
2. **Opt-In Script Condition:** Any user who wants an opt-in Tripwire on their P-521 (or `secp256k1`) spending path includes a check asserting that the canary UTXO is still unspent:
   ```text
   <canary_outpoint> OP_UTXOEXISTS OP_VERIFY <P521_pubkey> OP_CHECKSIG
   ```
3. **Triggering the Tripwire:** As long as the discrete log of $H$ is unknown, the canary UTXO remains unspent (`OP_UTXOEXISTS == 1`), and normal P-521 spends work without friction. The moment someone breaks the curve and sweeps the canary bounty, `OP_UTXOEXISTS` flips to `0`, immediately disabling the vulnerable spending path across all opted-in UTXOs and forcing fallback to the post-quantum (e.g., SHRINCS) branch.

#### Consensus & Validation Trade-offs

While it might seem unintuitive to allow checking an arbitrary other input from script, transactions _already_ observe utxo spentness state. The only change OP_UTXOEXISTS creates is if READ is a destructive operation (and also the execution free static analyzability of utxo dependencies...  In theory the vector could also be moved to the annex[^annex]?).

While conceptually clean -- and completely avoiding mandatory soft-fork freezes or special-cased NUMS tracking -- a UTXO-existence tripwire runs straight into classic Bitcoin validation edge cases:

* **Mempool Invalidations / Pinning:** Because `OP_UTXOEXISTS` makes script validity depend on global UTXO state rather than just the spending transaction, sweeping the canary UTXO invalidates every unconfirmed P-521 transaction in the mempool simultaneously. As noted, transactions already have to keep a vector of input dependencies.
* **Intra-Block Ordering (MEV):** Within a single block, whether `OP_UTXOEXISTS` evaluates against the live sequential `CoinsViewCache` or a block-start snapshot matters:
  * If evaluated sequentially, an attacker who breaks $H$ can sweep the canary at `tx_index = 1` and race to steal from non-tripwired or poorly constructed scripts later in the same block, while miners have to re-validate dependent mempool transactions mid-block assembly. I probably prefer the semantic treat OP_UTXOEXISTS the same as normal spend-ability rules.
  * If evaluated against the block-start UTXO snapshot, the tripwire has a 1-block activation delay, giving an attacker a one-block window after sweeping the canary (though an attacker wouldn't sweep the canary until *after* stealing funds anyway).
* **Verify Form may be Preferable to Bool Form** Mandating that only true scripts can continue simplifies the evaluation / caching of txns
* **Flexible Canaries** Canaries can encode arbitrary user-selected properties. E.g., a Circuit Verifying output could break on arbitrary P statements.
* **Validation Cost:** Packing 36-byte outpoints in the witness allows \~4x more UTXO lookups per block than normal inputs. Under a BIP 342-style per-input witness budget (`50 + witness_bytes`), a 1-in, 1-out P2MR spend provides **`192 WU`** at depth \(m=0\) (`142` witness bytes) and **`224 WU`** at depth \(m=1\) (`174` witness bytes). Charging **`164 WU`** per `OP_UTXOEXISTS` (plus `50 WU` for `OP_CHECKSIG`, or `214 WU` total) keeps worst-case UTXO cache lookups at 1x and fits inside a realistic 2-leaf quantum-backup spend (\(m=1\), `224 WU` budget) with zero padding. (Charging **`142 WU`** instead would even fit single-leaf m=0 spends without padding while still capping worst-case block lookups at \~1.05x, though any realistic tripwire construction requires a fallback leaf anyway, so m ≥ 1 is the practical baseline.)
* **Hashed COutpoint v.s. Raw** Can either do the raw COutpoint or hashed. Hashed saves blockspace, but makes assumptions about COutpoint Storage.



------


[^annex]: Were we to use the annex, probably a form like `marker byte || CScriptNum(length) ||  delta encoded positions of  H0, H1 ...` in the annex and `<H0> OP_CHECKANNEXUTXOVERIFY <H1> OP_CHECKANNEXUTXOVERIFY <H2> OP_CHECKANNEXUTXOVERIFY` in the script.  if `<BAD> OP_CHECKANNEXUTXOVERIFY` executes, with BAD not in the hint, validation would fail. This technique would disable stack passed in or constructed COutpoints, but similar techniques could allow encoding a pointer to the pre-exec static copy of the witness stack or literal COutpoint hint for dynamically created cases, but that has overhead for the common case.

-------------------------

ajtowns | 2026-12-24 07:34:39 UTC | #2

The scram design linked addresses most of those concerns:
 * putting the utxo reference in an OP_RETURN avoids the 4x utxo increase, and (unlike the annex approach) allows sharing references across inputs. keeping roughly the same cost per utxo reference implies a 36-byte txid+vout encoding (though some additional padding would be needed to avoid any increase at all)
 * mempool invalidations is addressed by keeping existing references when a spend arrives, rejecting new references (ie preferring to mine the spend over any further delays),  and evicting any remaining references after a spend is mined. complicated, but I think feasible.
 * intra-block ordering is addressed by leaving references and spends of the same utxo in different chunks and reordering the block templates to ensure spends are after any references, independent of chunk fee rates.
 * miners may prefer to include additional high-feerate references, delaying an "urgent" spend, however increasing the feerate of the spend probably aligns miner and user incentives pretty quickly, and ignoring references after a spend is the mempool bypasses the problem
 * (in general, canaries like this only seem suitable as a preventative measure to me: if you spend the canary after your security primitive is already broken, it's too late)
 * verify form is the only way to have the reference be structural rather than the result of executing the script, which seems preferable in general to me
 * structural references requires two references to the utxos: one a (hashed) commitment in the script, and the other the (plain) structural reference

Note that this structure also allows for related constructions, like "sibling pays for sibling" (a low fee tx is in the mempool and I want to boost it, so I post a tx referencing it with a higher fee). I think it would also be useful for some of the path-controls in bitvm and similar constructions, though I haven't checked in detail.

-------------------------

jonathanbulkeley | 2026-12-24 12:44:51 UTC | #3

[quote="JeremyRubin, post:1, topic:3995"]
#### The Mechanism: A Canary UTXO Instead of Global Signature State

Rather than introducing special consensus state to track whether a NUMS signature has ever been broadcast, a Tripwire can be modeled directly on the UTXO set:

[/quote]

Thanks for writing this up. Tying the tripwire to a UTXO rather than to new signature state is a clean way to make it opt-in.

One case an opt-in check can't reach is coins that already exist, since it protects only outputs created with it. A census at block 981,048 puts about 5.6M BTC in outputs that are already exposed, either by their form or by a revealed key or script (Delving topic 3834). ES8 ([pq-settlement](https://github.com/jonathanbulkeley/pq-settlement)) addresses that side of the split. It is designed to govern spends of existing, in-scope elliptic-curve outputs from a trigger height T, without the owner having opted in, so the two approaches look complementary rather than competing. ES8 also relies on SHRINCS, though in a different role. There the SHRINCS signature comes from a separate carrier input that holds the evidence, not from a fallback branch of the same output.

@ajtowns's point that a canary only works as prevention applies to any trigger that waits for a demonstrated break. An attacker can take other coins before the canary is swept, and those spends come before T. ES8 also allows T to be a fixed height, and its open questions include a trigger set by signalled vote, which could activate before any demonstrated break. Because ES8's trigger is chain-wide rather than per script, it can use a coarser ordering rule than SCRAM needs. A transaction is after the trigger when its block height h ≥ T, whatever its position relative to the canary spend.

Your post also shows a gap in ES8. It sets T from "the first header that carries the canary" without saying which event sets that flag. If the event is the spend of a bounty outpoint held in an output type ES8 governs, and the offset d is 0, the sweep would itself be a post-trigger spend needing ES8's evidence, so the canary could never fire. Either d ≥ 1, a named exemption for the canary outpoint, or a bounty held outside the outputs ES8 governs is needed, and the choice is now on ES8's open list (§15).

-------------------------

JeremyRubin | 2026-12-24 15:17:04 UTC | #4

[quote="ajtowns, post:2, topic:3995"]
* putting the utxo reference in an OP_RETURN avoids the 4x utxo increase, and (unlike the annex approach) allows sharing references across inputs. keeping roughly the same cost per utxo reference implies a 36-byte txid+vout encoding (though some additional padding would be needed to avoid any increase at all)
[/quote]

I'm not strongly convinced that the scram design makes sense v.s. the complexity.

Generally, I would *expect* one trigger to be sufficient, not 16.

If you expect there to be up to 16, then people may have all unique triggers, requiring masking to show whose is whose, there isn't much savings from sharing.

Using an output uses more valuable space than using witness space. If we're going down the route of PQ signatures, we should be extra careful not to waste block capacity. The "accounting trick" doesn't matter much since OP_UTXOEXISTSVERIFY can just charge extra units like CHECKSIG (be sure to cost them based on the # of encoded entries up front, before doing any lookups to avoid DoS. There could be scripts that couldn't possibly pay for their utxo lookup and be valid).


In theory an annex approach can share across annexes, especially if you're doing SIGHASH_ALL and already know which leafs you're spending with, could allow pointing at someone else's script in the txn. If you're sharing a single scram output, you're already probably SIGHASH_ALL. We could also in theory make CHECKSIG not hash the (entire) annex, leaving some fields flexible when they are "repackable".

You could adapt the SCRAM encoding as well and just require that _one_ annex has a scram section which has the literal COutpoints in it, and the rest of the inputs have hashes. Though again, I'm not convinced the addtl complexity is better given the expected case of 1 UTXOEXISTS per input.

[quote="ajtowns, post:2, topic:3995"]
* (in general, canaries like this only seem suitable as a preventative measure to me: if you spend the canary after your security primitive is already broken, it’s too late)
[/quote]

I suspect you'd see 4 classes of trip users might pick:

1) Weak Instance || Strong Instance
2) Benevolent Party || Strong Instance || Weak Instance
3) Benevolent Party || Strong Instance
4) Strong Instance

You would always want to accept a Strong instance. You might agree or disagree on the value of Weak Instance or Benevolent Party (e.g., this could be a multisig of your favorite devs).

Along with 1 other decision:

Global Instance | Private Instance

[quote="ajtowns, post:2, topic:3995"]

* structural references requires two references to the utxos: one a (hashed) commitment in the script, and the other the (plain) structural reference

[/quote]

In the Annex design, you just require the plain reference in the script and an in annex byte offset, which enables the cheap structural scan.
 




------------------



:robot: bonus analysis:

Even assuming perfect sharing of a single canary across all inputs, and assuming a 4-byte serialized annex, I get the following marginal costs:

| Additional weight | SCRAM | OP_EXISTS annex |
|----|----|----|
| Fixed output overhead, including outpoint | 216 WU | 0 |
| Per input | 37 WU | 42 WU |
| 1 input | 253 WU | 42 WU |
| 4 inputs | 364 WU | 168 WU |
| 16 inputs | 808 WU | 672 WU |
| 44 inputs | 1,844 WU | 1,848 WU |

SCRAM: `216 + 37n` WU

Annex: `42n` WU

So even in the best case for sharing, you'd need 44 inputs to break even.

-------------------------

moonsettler | 2026-12-25 05:30:57 UTC | #5

Not opposed to the idea, but in my humble opinion, Targeted Unvault Flow (with clawback to PQ vault) > Tripwire. Will expand on it later, but should be obvious why for present company. It just doesn't rely on weird assumptions about what the attacker does and does not do. He either reveals his intent and commits to it on-chain, or can't steal.

-------------------------

shesek | 2026-12-25 16:19:37 UTC | #6

[quote="ajtowns, post:2, topic:3995"]
Note that this structure also allows for related constructions, like “sibling pays for sibling” (a low fee tx is in the mempool and I want to boost it, so I post a tx referencing it with a higher fee)

[/quote]

Basically kind of like a more generalized version of [transaction sponsorship](https://gist.github.com/JeremyRubin/92a9fc4c6531817f66c2934282e71fdf) (also Jeremy's idea), only that you reference an outpoint instead of a txid, and that the condition is that it must still exists rather than created specifically in the same block.

This seems like a generally useful construction... say, an honeypot UTXO that once stolen (for any reason, like a wrench attack, not necessarily a curve break) forces your main stash to go through a different spend path (slower, pre-designated destinations etc)

-------------------------

josh | 2026-12-25 16:52:56 UTC | #7

My preference is a consensus rule that enforces a tripwire via a version bit (invalidating the transaction if the tripwire is tripped). If more than one tripwire is desirable, more than one bit can be given consensus meaning.

This can then be enforced in script with a dedicated opcode or via generic `OP_VERSION` introspection.

-------------------------

0300dbdd1b | 2026-12-26 07:41:20 UTC | #8

My main concern with both SCRAM and OP_UTXOEXISTS is non-monotonic transaction validity.   
As I mentioned in [this post](https://delvingbitcoin.org/t/some-thoughts-on-tripwire/3527/10), I think many of the objections raised against OP_BBV and OP_EXPIRE apply here as well.

If the goal is cryptographic deprecation, I'd still favour an opt-in flag in CHECKSIG(MUX). We'd still have non-monotonic validity but at least it's a one-time event per signature scheme.

For generic spending-path invalidation, I'd rather use a consuming approach such as the OP_TX construction I described here :

[quote="0300dbdd1b, post:10, topic:3527"]
```php-template
Leaf A :
    <revocation_token_input_index>
    <outpoint_selector> OP_TX
    <revocation_token_outpoint> OP_EQUALVERIFY
    <ECC_pubkey> OP_CHECKSIG(MUX)

Leaf B :
    <PQC_pubkey> OP_CHECKSIG(MUX)

```
[/quote]

Normal execution consumes the revocation token which limits its use cases, but invalidation is just an ordinary double spend. No new chain-state dependencies, no new intra-block ordering constraints.

I don't think we can achieve non-consuming spending-path invalidation while preserving monotonic transaction validity. If that's the case, I'd rather stick to consuming mechanisms.

-------------------------

conicalflask | 2026-12-26 11:59:57 UTC | #9

I'm a fan of the concept, just as an aside, it seems such a construct could enable universal opt-in replay protection [previously discussed](https://delvingbitcoin.org/t/universal-opt-in-replay-protection/2792/), by predicating that OP_UTXOEXISTS on a chain-exclusive coinbase UTXO `100 (preferably much lower)>N>=6` blocks deep, at the cost of an intermediate UTXO with different spend paths for each chain (and one without such a condition, for safety).

-------------------------

JeremyRubin | 2026-12-26 17:10:02 UTC | #10

It doesn't really break monotonicity, if implemented properly (e.g., verify semantic, with an Annex or OP_RETURN making the dependencies clear) any more than a reorg with an output getting spent differently breaks monotonicity.

I think you can prove equivalence formally wrt monotonicity...

Usually when we think about monotonicity, it's not that transactions cannot break given different sets of transactions (within 100 blocks given spendable coinbases...), it's that they don't automatically break. For example, expiring timelocks.

-------------------------

moonsettler | 2026-12-26 20:27:35 UTC | #11

[quote="shesek, post:6, topic:3995"]
This seems like a generally useful construction…
[/quote]

No doubt. But would you rely on it for the security of your coins?

-------------------------

shesek | 2026-12-27 02:36:00 UTC | #12

[quote="shesek, post:6, topic:3995"]
say, an honeypot UTXO that once stolen (for any reason, like a wrench attack, not necessarily a curve break) forces your main stash to go through a different spend path (slower, pre-designated destinations etc)

[/quote]

That example actually has some pretty terrible privacy properties: not only you'd be linking all your fast-path vault spends together, you'd also be tipping off attackers that the honeypot UTXO is (likely) being used as such

[quote="moonsettler, post:11, topic:3995"]
No doubt. But would you rely on it for the security of your coins?

[/quote]

Not sure I follow, you mean for revoking vault spend paths? Or as a NUMS tripwire? why wouldn't it be reliable?

-------------------------

moonsettler | 2026-12-27 03:00:04 UTC | #13

[quote="shesek, post:12, topic:3995"]
Not sure I follow, you mean for revoking vault spend paths? Or as a NUMS tripwire? why wouldn’t it be reliable?
[/quote]

I meant the second. If you control the UTXOs in question, then that's a whole different story.

-------------------------

