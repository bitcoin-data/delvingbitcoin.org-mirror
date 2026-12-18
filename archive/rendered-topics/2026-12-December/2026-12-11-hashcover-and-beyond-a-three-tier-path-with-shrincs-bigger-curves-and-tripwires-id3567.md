# Hashcover and beyond: a three-tier path with SHRINCS, bigger curves, and tripwires

reardencode | 2026-12-17 00:05:21 UTC | #1

# Hashcover and beyond: a three-tier path with SHRINCS, bigger curves, and tripwires

> **Updated 2026-12-16.** The BIP links now follow each tier's branch, so they stay current. Since the first version of this post:
>
> * **Tier 1.** bip-checkshrincs replaces the consume-but-never-produce rule with a plain 6,000-byte element limit. It also has James O'Beirne's copy edits. rbitcoin's implementation is merged ([#2472](https://github.com/rbitcoin-org/rbitcoin/pull/2472)), and an rbitcoin node can now follow [SHRINCSnet](https://shrincsnet.com/) ([#2488](https://github.com/rbitcoin-org/rbitcoin/pull/2488)).
> * **Tier 2.** bip-bk-schnorr hashes to scalars with two BIP340 tagged hashes instead of `expand_message_xmd`, and adds nonce-derivation rules. bip-bk-curves now records the full curve selection. libbkcurves is portable C only, with bk511 under its weight on 64-bit gcc and Apple clang builds. **I'm asking for review of the curves; see the end of this post.**
> * **Tier 3.** A trip opcode must now be followed at once by a signature opcode of its family, so a trip can only make spends fail. That lets a later soft fork trip a tripwire early, and it simplifies the mempool. The Motivation is rewritten.
> * **All tiers.** In both implementations, each deployment is an activation height that can be set on test networks other than mainnet, not only on regtest.

This post presents an alternative path for the cryptography upgrade discussed in [Design for a Bitcoin cryptography upgrade](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338). It comes as three separate soft forks. Each has one or more draft BIPs, a reference implementation in Bitcoin Core, and a second independent implementation in [rbitcoin](https://github.com/rbitcoin-org/rbitcoin), a Rust full node. Both implementations pass the same shared test vectors.

In brief: P2MR is pay-to-merkle-root (BIP360), a new output type. SHRINCS is a hash-based signature scheme built only on SHA-256. bk383 and bk511 are two new elliptic curves with 383- and 511-bit fields. A tripwire is an on-chain switch: spending a special leaf publicly proves that a key type is broken, and scripts can opt into disabling keys of that type once it has tripped.

The three soft forks, or tiers:

1. **P2MR + OP_CHECKSHRINCS.** A hash-based signature in tapscript, activated together with BIP360.
2. **bk383 and bk511 keys in tapscript.** Larger elliptic curves with the same structure as secp256k1, as new `OP_CHECKSIG*` key types.
3. **OP_TRIPSIG and OP_TRIPSHRINCS.** Tripwires that each script can opt into, key by key.

**Tier 1 is exactly the Hashcover proposal** ([hashcover.org](https://hashcover.org), James O'Beirne's [Delving post](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559) and [X post](https://x.com/jamesob/status/2131475522525831211)): P2MR plus the SHRINCS opcodes, and nothing else. Its BIP and Core branch live in the [bitcoin-hashcover](https://github.com/bitcoin-hashcover) organization. As I [said when it was announced](https://x.com/reardencode/status/2131475989620502959), I think Hashcover is the right first step. Tiers 2 and 3 are optional further soft forks: they can be adopted alongside Hashcover or not. Neither changes how SHRINCS keys work; Tier 3's only change to Tier 1 is that a 2-byte key, its dead key, can never verify.

The code is stacked: each tier's branch builds on the one before it. The deployments are not: each tier is its own soft fork and can be adopted, delayed, or dropped on its own.

* Tier 2 needs nothing from Tier 1: its keys work in P2TR script paths.
* Tier 3's opcodes can also activate alone. Each tripwire only takes effect once its key type exists, though: secp256k1's with Tier 3 itself, SHRINCS's with `OP_CHECKSHRINCS` (Tier 1), and bk383's and bk511's with Tier 2.

In both implementations, each tier's deployment is an activation height until it has real deployment parameters. It is on from genesis on regtest, and it can be set on any other network but mainnet (`-testactivationheight=<name>@<height>` in Core, `--test-activation-height` in rbitcoin), so a signet can run any combination of tiers.

Like Hashcover, these all operate within BIP342 tapscript (leaf version 0xc0) to minimize the cost of upgrading wallet and signing infrastructure across the industry. New signature schemes arrive through tapscript's two built-in upgrade hooks: redefining an `OP_SUCCESSx` opcode, and giving meaning to a public key length that is unknown today. Neither needs a new leaf version or output type, so every scheme works in P2TR script paths and in P2MR leaves alike. Schemes combine through ordinary script, for example:

```
<secp256k1> OP_CHECKSIGVERIFY <bk511> OP_CHECKSIGVERIFY <shrincs> OP_CHECKSHRINCS
```

## Tier 1: P2MR + OP_CHECKSHRINCS (Hashcover)

[bip-checkshrincs](https://github.com/bitcoin-hashcover/bips/blob/p2mr-checkshrincs/bip-checkshrincs.md) adds `OP_CHECKSHRINCS`, `OP_CHECKSHRINCSVERIFY` and `OP_CHECKSHRINCSADD` (0xd2–0xd4, replacing `OP_SUCCESS210`–`212`). They verify [SHRINCS](https://github.com/bitcoin/bips/pull/2407) signatures: a hash-based scheme that relies only on SHA-256, with a stateful variant (the signer keeps track of which one-time keys it has used) and a larger stateless fallback. Tier 1 activates BIP360 (P2MR) and the opcodes in one deployment, so a new output type with no key-path spend and a corresponding hash-based signature scheme activate together. The opcodes themselves do not strictly depend on P2MR: they also work in P2TR script paths. They could activate without BIP360, but there would be little reason to use SHRINCS in an output with a secp256k1 key-path spend.

* **Keys and signatures.**
  * A key is the bare 48-byte SHRINCS public key.
  * Signatures commit to the BIP342 signature message with `key_version` 0x03 and the context `bitcoin/tapscript`.
  * The SHRINCS indicator byte fixes the signature's length (548 to 4,619 bytes for stateful, 5,777 for stateless), so one optional extra byte is the hash type, as in BIP342.
* **Unknown key types.** As in `OP_CHECKSIG*`, an empty key fails the script. A non-empty key of any length other than 48 bytes counts as an unknown key type, which any non-empty signature passes.
* **Element size: 6,000 bytes.** SHRINCS signatures are larger than tapscript's 520-byte element limit. In a script that contains an `OP_CHECKSHRINCS*` opcode, the limit on witness elements and pushes is 6,000 bytes instead, enough for the largest signature with its hash type and a little room for a future parameter set. Every other opcode then handles elements up to that size normally. *(Changed: the first version of this post described a rule that let witness elements of any size in but forbade opcodes from copying or creating one. A fixed limit is simpler to specify and implement, and lets scripts copy a signature or move it with `OP_SWAP`, as Miniscript fragments do. In return, copying and hashing can touch about 11.5× more bytes per opcode than today, still at a constant cost per opcode. The BIP's rationale gives the trade-off.)*
* **Validation weight.** Tapscript gives each input a signature budget of 50 plus its witness size in bytes, and charges each check with a non-empty signature against it (50 for BIP340). An empty signature costs nothing.
  * **Weights:** from benchmarks, 75 for a stateful signature and 750 for a stateless one. The indicator byte says which before anything is hashed, so the budget is still charged before verification.
  * **Keys of unknown lengths:** not charged until a soft fork defines them. This differs from BIP342, which charges unknown key types 50.
  * **Effect:** a SHRINCS signature (548 bytes or more) adds more witness bytes than its charge, so a valid one always brings in more budget than it costs. The charge only matters when a script mixes `OP_CHECKSHRINCS*` with `OP_CHECKSIG*` checks.

Implementations:

* **Bitcoin Core:** the [`p2mr-checkshrincs`](https://github.com/bitcoin-hashcover/bitcoin/tree/p2mr-checkshrincs) branch. The SHRINCS verifier is PortlandHodl's.
* **rbitcoin:** merged to master in [#2472](https://github.com/rbitcoin-org/rbitcoin/pull/2472). With [#2488](https://github.com/rbitcoin-org/rbitcoin/pull/2488), an rbitcoin node can follow [SHRINCSnet](https://shrincsnet.com/), PortlandHodl's post-quantum signet, as a Hashcover node.
* **Test vectors:** 104 script-level vectors in `script_assets_test` form.

## Tier 2: bk383 and bk511 keys in tapscript

[bip-bk-curves](https://github.com/rbitcoin-org/bips/blob/bk-tapscript/bip-bk-curves.md) specifies two curves with the same structure as secp256k1: short Weierstrass with *a* = 0, prime order, cofactor 1, and a GLV endomorphism.

* **Parameters:** they come from a rigid, published selection rule, and ECPP certificates prove the primes. A new rigidity disclosure records the full search: its space, its rules and their precedence, every candidate and why it was not chosen, and how to reproduce the selection. The same procedure reproduces secp256k1.
* **Encoding:** each curve leaves one spare top bit in its 48- and 64-byte encodings, which carries the *y* parity.

[bip-bk-schnorr](https://github.com/rbitcoin-org/bips/blob/bk-tapscript/bip-bk-schnorr.md) follows BIP340 over them, with full points with parity as keys, full-width hashing to scalars, and messages of any length. Signatures are 96 and 128 bytes.

* **Hashing to scalars** now takes the first 48 or 64 bytes of two BIP340 tagged hashes, instead of RFC 9380's `expand_message_xmd`. SHA-256 stays the only hash function, and implementations reuse BIP340's tagged-hash code. A new rationale section explains why a pair of SHA-256 outputs is enough for the curves' goal: keeping 128-bit security even if attacks on secp256k1 bring it to about 85 bits.
* **Nonces:** the BIP now requires that *k* be derived from at least bitlen(*n*) bits of hash output, and that no nonce come solely from a secret narrower than the curve's security target. A 32-byte nonce in an *L*-byte buffer is the bias behind CVE-2024-31497 (PuTTY's P-521 ECDSA).

[bip-bk-tapscript](https://github.com/rbitcoin-org/bips/blob/bk-tapscript/bip-bk-tapscript.md) uses BIP342's unknown-key-type hook, so it adds no opcodes, leaf versions or output types:

* 48- and 64-byte keys in `OP_CHECKSIG*` become bk383 and bk511 keys, with `key_version` 0x01 and 0x02.

The motivation is a hedge that stays within elliptic curves: a much wider margin against progress on the elliptic-curve discrete logarithm problem (ECDLP), against special-purpose hardware, and against a quantum computer that can break secp256k1 but not the larger curves. The signatures are far smaller than hash-based ones such as SHRINCS, and they combine with SHRINCS in script for users who want both.

* **Verification:** [libbkcurves](https://github.com/rbitcoin-org/libbkcurves), a port of libsecp256k1 to both curves, is now portable C only, with no assembly. With gcc and Apple clang on 64-bit machines it measures 2.06–2.39× (bk383) and 3.47–3.83× (bk511) the cost of BIP340 verification as Bitcoin Core builds it.
* **Weights:** 147 and 195, equal to the number of witness bytes one more key+signature adds to an n-of-n script. So n-of-n with a distinct key per check never runs out of budget, and validation stays within today's worst case on those builds.
  * bk383 stays at least 18% under its weight everywhere it was measured.
  * bk511 exceeds its weight only where the compiler lacks a native 128-bit integer type, or on Neoverse-N2 with clang 18 (4.06–4.09×, about 4–5% over; Core's Linux ARM64 releases use gcc).
    * 64-bit MSVC: 4.18–4.22×, so a worst-case block of bk511 checks takes up to about 8% longer to validate than today's worst case.
    * 32-bit targets: 4.39–4.60×, about 13–18% longer.
    * Core's Windows releases are built with mingw-w64 gcc, which has the native type; its 32-bit ARM releases take the second fallback.
  * *(Changed: the first version cited 4.4–5.1× for bk511 on machines without libbkcurves' former assembly, and up to about 30% longer.)*
* **48-byte overlap:** SHRINCS keys are also 48 bytes. Today a 48-byte key in `OP_CHECKSIG*` is an unknown key type, so a SHRINCS key used there by mistake can be spent with any non-empty signature. After Tier 2 it is read as a bk383 key: its owner cannot sign for it, and when it happens to decode as a point, only someone able to break bk383 can. Either way, wallets must keep SHRINCS keys with `OP_CHECKSHRINCS*`. The BIP discusses separating the two lengths in consensus but does not do it.

Implementations:

* **Bitcoin Core:** [`bk-tapscript`](https://github.com/rbitcoin-org/bitcoin/tree/bk-tapscript), which vendors libbkcurves (`master`).
* **rbitcoin:** [#2473](https://github.com/rbitcoin-org/rbitcoin/pull/2473), using the same libbkcurves commit through C FFI.
* **Test vectors:** 150 shared vectors in all, 46 of them for this tier, plus the 32 bip-bk-schnorr vectors.

## Tier 3: OP_TRIPSIG and OP_TRIPSHRINCS

[bip-tripwire](https://github.com/rbitcoin-org/bips/blob/tripwire/bip-tripwire.md) keeps the Tripwire trigger from the cryptography upgrade thread, proposed by Pieter Wuille after an idea of Tadge Dryja. The tripwire leaf is `<K> OP_CHECKSIG`, or `<K> OP_CHECKSHRINCS` for SHRINCS, where *K* is a nothing-up-my-sleeve (NUMS) key: derived so that nobody knows its secret. A signature under *K* can only come from breaking the scheme, so spending that leaf publicly proves the key type is broken.

Unlike the thread's version, honoring a trip is a per-script choice rather than mandatory. The rewritten Motivation gives two reasons:

* Whether a weakened key type is still good enough depends on the coins' value, how long they are held and the holder's tolerance for risk. A mandatory tripwire takes that choice away, and holders must accept it to use the new output type at all.
* It does not settle the question it was meant to settle. No rule can make holders add a SHRINCS path. Wallets that want the new output type but not the tripwire will leave it out, and their users will resist any trip, or any later disabling, that would strand their coins.

An opt-in tripwire protects holders who cannot act in time when a break becomes public, such as heirs, an incapacitated owner or rarely touched cold storage. Their elliptic-curve keys stop working from the next block on, with nothing for anyone to do, and the script's other paths still spend.

* **Tripwires:** four, one per key type, each with its own NUMS key. They are named SIG32 (secp256k1), SIG48 (bk383), SIG64 (bk511) and SHRINCS.
* **Tripping:** anyone can put a tripwire leaf in the script tree of an output they create (P2TR today, or P2MR once BIP360 is active). Spending that leaf by script path trips the tripwire network-wide, from the next block on. It affects only keys placed behind a trip opcode. A key-path spend never trips anything and is never blocked.
* **Trip opcodes:** `OP_TRIPSIG` (0xd5) replaces the key on top of the stack with the 2-byte dead key if the SIG tripwire for its length (32, 48 or 64 bytes) has tripped, and `OP_TRIPSHRINCS` (0xd6) does the same for a 48-byte key if SHRINCS has tripped. Having one trip opcode per signature-opcode family is what lets bk383 and SHRINCS keys share the 48-byte length.
* **Followed by its check (new).** A trip opcode must be followed at once by a signature opcode of its family: `OP_TRIPSIG` by `OP_CHECKSIG`, `OP_CHECKSIGVERIFY` or `OP_CHECKSIGADD`, and `OP_TRIPSHRINCS` by `OP_CHECKSHRINCS*`. Otherwise the script fails. The key a trip opcode leaves can then reach nothing but a signature check, so a trip can only make a spend fail, never valid. Before this rule, a script such as `OP_TRIPSIG 0xdead OP_EQUAL` would have become spendable after a trip.
* **Dead keys:** a 2-byte key never verifies, in any tapscript. With a non-empty signature the whole script fails, so a tripped key can never be satisfied. With an empty signature the opcode acts as for any key that did not sign, so thresholds degrade instead of locking funds:

```
<secp256k1> OP_TRIPSIG OP_CHECKSIG <shrincs> OP_TRIPSHRINCS OP_CHECKSHRINCSADD 1 OP_NUMEQUAL
```

This keeps working through the SHRINCS key after secp256k1 trips.

* **Opt-in:** a trip affects only keys behind a trip opcode; scripts without the opcodes are unaffected. Holders who accept the risk of secp256k1-only paths can keep them.
* **Early trips by soft fork (new).** A break may be evident, from a published attack or forgeries under other keys, long before anyone signs for the NUMS key. Every key behind a trip opcode carries a byte its holder added to ask that it stop working once its key type is broken. That request does not depend on the NUMS spend reaching the chain. So a later soft fork can declare a tripwire tripped without waiting for it, and doing so is not controversial in the way disabling a key type for everyone would be: it reaches only holders who asked. Because a trip can only make spends fail, such a soft fork is a pure tightening.
* **Mempool:** because a trip only adds failures, nodes re-check unconfirmed trip-opcode spends only when a tripwire newly trips. A reorg that undoes a trip invalidates nothing.

Implementations:

* **Bitcoin Core:** [`tripwire`](https://github.com/rbitcoin-org/bitcoin/tree/tripwire).
* **rbitcoin:** [#2477](https://github.com/rbitcoin-org/rbitcoin/pull/2477), which records trips in a per-block sidecar.
* **Test vectors:** 393 shared vectors in all, 243 of them for this tier.

## Test vectors and the second implementation

Each Core branch dumps its functional tests into `src/test/data/pq_script_assets.json`, in the `script_assets_test` format: a transaction, its prevouts, flags, and a valid or invalid witness with the expected error.

* Each entry lists the deployments it `requires`, so an implementation of only some tiers can run the entries that apply to it.
* rbitcoin runs every entry of each tier and must accept or reject exactly as Core does, with the same error.
* Mutating the consensus constants, for example a validation weight off by one or a wrong `key_version`, fails the vectors.

## Review requested: the bk curves

Tier 2 now has a complete record of how its curves were chosen, and libbkcurves has had several rounds of hardening. It is ready for outside review. I'd especially welcome:

* **Curve selection and its proofs:** [bip-bk-curves](https://github.com/rbitcoin-org/bips/blob/bk-tapscript/bip-bk-curves.md): the rigidity disclosure, whether the rules leave any room to choose, and the [ECPP certificates](https://github.com/rbitcoin-org/bips/tree/bk-tapscript/bip-bk-curves/certs).
* **Signatures:** [bip-bk-schnorr](https://github.com/rbitcoin-org/bips/blob/bk-tapscript/bip-bk-schnorr.md), especially the tagged-hash pair and the nonce rules, against its [reference code and vectors](https://github.com/rbitcoin-org/bips/tree/bk-tapscript/bip-bk-schnorr).
* **The C library:** [libbkcurves](https://github.com/rbitcoin-org/libbkcurves): its field and scalar arithmetic, the 4D GLV verification, constant-time signing and its tests.

## Status and open questions

Everything is a draft; deployment parameters are TBD, and the opcode values are provisional (chosen to avoid every `OP_SUCCESSx` used by merged BIPs and open BIP pull requests). I'd especially welcome feedback on:

* the 6,000-byte element limit for scripts with `OP_CHECKSHRINCS*`, and whether it is the right way to admit large signatures into tapscript;
* the SHRINCS weights, 75 and 750, and leaving unknown key lengths uncharged;
* the bk curves' selection rule, and whether bk511's weight of 195 is acceptable given its cost on builds without a native 128-bit integer type;
* the 48-byte overlap between bk383 and SHRINCS keys;
* an opt-in, per-key tripwire versus the mandatory one, and early trips by a later soft fork.

Thanks to PortlandHodl for the SHRINCS verifier in Core and SHRINCSnet, James O'Beirne and Ethan Tuttle for edits to bip-checkshrincs, fractalencrypt for reviewing the bk curves and BIPs, the SHRINCS authors, and everyone else engaging in this conversation about bitcoin's future.

-------------------------

zipadoodlez | 2026-12-12 20:58:28 UTC | #2

Appreciate you writing up the detailed proposal, and splitting it up into digestable bites, which should help in adoption. The p2mr direction first makes sense regardless of how the LLM story shapes out.

I am wary however about bundling SHRINCS in with tier 1: the security analysis is only 3 weeks old and the parameters are still not settled.

Tier 2 and beyond are worthy of drafting, but perhaps not sequence yet, despite credible parties pushing for them.

Why wouldn't we begin with the first half of your tier 1 (p2mr), along with support for SLH-DSA/SPHINCS+? Yes it does take more block space, but granted, this will only be required in the hypothetical post-quantum future. What it does do is simplify the proposal *significantly*.

The cost is only 36% more blockspace for a pq spend, but 3x less verifier surface. Plus SPHINCS+ support is still progress towards SHRINCS rather than a detour.

Thoughts?

-------------------------

