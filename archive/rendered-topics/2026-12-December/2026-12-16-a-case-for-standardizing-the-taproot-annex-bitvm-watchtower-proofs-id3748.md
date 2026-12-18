# A case for standardizing the Taproot annex: BitVM watchtower proofs

ekrembal | 2026-12-16 16:21:59 UTC | #1

With [Clementine V2](https://www.blog.citrea.xyz/introducing-clementine-v2-and-post-quantum-bitcoin-bridges/), we tried to simplify our trust-minimized bridge and make all of its transactions standard (except the backup extended-round transactions used during high withdrawal loads). For watchtower challenges, we decided to use a Winternitz script to authenticate the watchtowers’ header-chain proofs. Using the Taproot annex would’ve been simpler and cheaper, but it’s not worth relying on a single miner, MARA via Slipstream, to mine a time-critical transaction.

For small elliptic-curve-based proofs (128-byte BN254 Groth16 proofs), Winternitz is feasible ([Winternitz: 8,914 vB](https://mempool.space/tx/c8919699602ea01c32853376f82565c084de5ce6d40ac8981d3b0b0029fbddb3); [annex: 264 vB](https://mempool.space/tx/01ae10f4a8b81855a44de384262faef19a7afcb4d934a3c4bff737be2117da40)). But as we are working on post-quantum (PQ) migration at Citrea, we plan to switch to larger hash-based proofs, which makes Winternitz harder to use. Inscriptions are the cheapest standard option, but they require additional presigning and add a step with a timelock, which further delays operator reimbursements when the operator is challenged.

## Why the annex simplifies BitVM disputes

[BitVM](https://bitvm.org/) is a way to optimistically verify ZK proofs on Bitcoin that enables building trust-minimized BTC bridges to rollups like [Citrea](https://citrea.xyz/).

But bridge designs rely on one thing, which is the Bitcoin light client: operators need to prove they’ve paid a withdrawal on Bitcoin. Bitcoin Script can’t look up past block headers or transactions on its own. A proof that a payout appears in a fork doesn’t prove it happened on Bitcoin’s best chain.

To solve this, the bridge uses a permissioned set of watchtowers who can challenge operators. In their challenges, watchtowers sign a header-chain proof that shows the cumulative work of the chain they observed. One honest watchtower is enough to disprove a fraudulent claim if its valid challenge confirms in time and the operator can’t prove the payout on a chain that meets the watchtower’s work threshold.

To do this, we need a presigned transaction graph. The transactions that spend the BitVM output are signed before the watchtower knows the challenge data, so the watchtower needs to sign its challenge without changing the `PostChallenge` txid. That lets honest operators create a response proof that includes the watchtower’s signature and the challenge data.

From my research, there are four ways of doing this:

[grid]
![01-winternitz|690x276](upload://ogUbfK0hxdKsgC6OznypJUWXD91.png)
![02-annex|690x276](upload://xC1HLZXWkIrKzdaLf19ZZ3JzGAz.png)
![03-opreturn|665x500](upload://1ITUVMyvW4uF1ziqSxS8Nv8bblj.png)
![04-inscriptions|618x500](upload://a92t5tSsHHU07fTIKtRX4VCPFvU.png)
[/grid]


All four methods let an actor authenticate `m` either directly in `PostChallenge`’s witness or in a separate linked transaction without changing the txid of `PostChallenge`, which creates the BitVM output for the operator to make a response proof that will be optimistically verified on Bitcoin. With Winternitz and the annex, `m` goes in the `PostChallenge` witness. With `OP_RETURN` and inscriptions, `m` goes in a separate transaction instead. The inscription also needs a commit transaction.

For Clementine V1, we used [`OP_RETURN`](https://github.com/chainwayxyz/clementine/pull/1241). To further simplify our transaction graph and minimize the complexity of our bridge, in Clementine V2, we switched to in-script Winternitz signatures.

Signing data directly in the `PostChallenge` witness helps simplify the architecture. With `OP_RETURN` or inscriptions, the graphs above need a separate data-signing transaction and a presigned timeout transaction that lets the operator cancel the challenge and refund the watchtower if the data isn’t published in time. This adds timelocks and an extra presignature from each party.

## Importance of the annex for post-quantum BitVM disputes

As Bitcoin works toward post-quantum output types, we at Citrea are doing our part to migrate to PQ Citrea. As the proofs we’re looking at get larger, the Winternitz signing path becomes harder to use. As [our encoding research](https://github.com/chainwayxyz/pq-research/blob/ea7a5ac655f5da66eba18b3b4dc2f51df1df1dff/README.md) shows, encoding an 80 kB STARK with Winternitz takes about two and a half blocks’ worth of space. Putting 80 kB in an annex would cost around 20,000 vB. Inscriptions would also work for carrying witness data, but the separate commit and reveal add complexity to our graph.

I would also like to mention that if a PQ output disables the annex completely, [as the P2ST draft proposes](https://delvingbitcoin.org/t/bip-draft-pay-to-script-tree-p2st-outputs-consensus-layer/3552), it would remove a feature we had with Taproot in a way that might make future developers choose to use quantum-vulnerable addresses to be able to sign arbitrary data without changing the txid.

## Arguments against the annex and their solutions

As [Antoine wrote](https://groups.google.com/g/bitcoindev/c/d6ZO7gXGYbQ/m/mJyek28lDAAJ):

> Standardness rules exist for 3 mains reasons: mitigate DoS vectors, provide upgrade hooks, or as a nudge to deter some usages.

**For deterring usage:** Inscriptions already allow witness-discounted data publication. They just make the protocols more complex and, in the above case, add presigning and timelocks that affect BitVM dispute timelines when an operator is challenged.

**For upgrade hooks:** The [`0x50 0x00` thread](https://delvingbitcoin.org/t/defining-0x50-0x00-as-unstructured-taproot-annex-data/2620) proposes an additional byte for unstructured annex data, keeping the other byte values available for future upgrade hooks.

**For mitigating DoS vectors:** The only concern I’m aware of here is pinning. To address this, [Bitcoin Core PR #36466](https://github.com/bitcoin/bitcoin/pull/36466) proposes opt-in relay. That protects transactions that don’t opt in, but among participants who do, a signer can add more annex data to its own input and sign it. The txid and the fee stay fixed while the feerate goes down.

One way to mitigate this form of pinning would be to allow witness-only replacements that increase the feerate. I know this isn’t trivial to implement in mempool policy (a previous attempt, [Bitcoin Core #24007](https://github.com/bitcoin/bitcoin/pull/24007), was closed) but [variable-size SHRINCS signatures](https://github.com/bitcoin/bips/pull/2407) provide an independent motivation for revisiting it anyway. If a spend accepts both modes, a backup signer can broadcast a transaction with a larger stateless signature, and the original signer, if their state is intact, can later produce a smaller witness. This would improve the feerate without changing the transaction body, though Core currently does not support such replacements.

## Conclusion

Keeping the annex nonstandard has pushed protocol developers toward workarounds: using inscriptions, in-script Winternitz signatures, or paying more with `OP_RETURN`. These workarounds add complexity or consume more blockspace. Standardizing the annex would reduce complexity across protocols and give us another reason to work on witness-aware transaction replacement so future PQ proposals can work better. We can standardize unstructured data with `0x50 0x00` while retaining the annex’s other prefixes for future upgrades.

-------------------------

