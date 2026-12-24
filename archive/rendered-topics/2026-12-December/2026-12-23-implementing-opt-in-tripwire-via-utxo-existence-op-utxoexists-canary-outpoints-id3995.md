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

