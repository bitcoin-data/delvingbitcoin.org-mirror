# Freestone: opt-in Tripwire per leaf on top of Hashstone?

MiguelMedeiros | 2026-12-22 16:42:21 UTC | #1

[Hashstone](https://delvingbitcoin.org/t/3835) lets wallets choose their keys. [Waystone](https://delvingbitcoin.org/t/3789) dropped the mandatory Tripwire, but sipa noted that an opt-in version may still be useful. Could the two fit in one P2MR output type?

I've been calling this idea Freestone. It's basically Hashstone plus an optional Tripwire per leaf. This is a rough sketch, not a spec:

- secp256k1 and P-521 leaves work as in Hashstone.
- A leaf can opt in to a Tripwire for its curve when the output is created.
- If that curve's trigger fires, only the leaves that opted in are disabled.
- SHRINCS leaves are unaffected.

So a wallet could use k1 alone with no Tripwire, skip k1 entirely, or put a Tripwire on both curves and keep SHRINCS as a fallback. Before a spend, the address alone doesn't reveal which policy was chosen.

The parts aren't new:

- sipa mentioned a [future opt-in leaf type](https://delvingbitcoin.org/t/3789/1) in the Waystone post.
- gmaxwell suggested [flag bits in the P-521 key](https://delvingbitcoin.org/t/3559/12).
- shafemtol's [Stonehedge](https://delvingbitcoin.org/t/3838) adds k1 with a Tripwire that can be overridden at spend time.
- erickcestari argued for a [reserved opt-in bit](https://delvingbitcoin.org/t/3789/136).

I'm asking whether they belong together on top of Hashstone.

The use case I find most convincing is keys or scripts that others already know: multisig cosigners, Lightning peers, reused addresses. ThomasV made [a similar point](https://delvingbitcoin.org/t/3338/236).

Open questions:

1. Is that worth the extra consensus complexity?
2. Would a leaf version, a key flag or an opcode be the right place for it?
3. Does an opt-in Tripwire still help if an attacker never triggers it?

I think this could cover most of what these proposals are after with a single output type. Each wallet picks its own trade-off, and nobody has to accept a Tripwire they don't want.

It doesn't settle whether standalone k1 should be allowed at all, which is a key difference between Hashstone and Waystone. If that's the blocker, or if you see another problem with this, I'd like to hear it.

I also made a [short animated explainer](https://x.com/_miguelmedeiros/status/2135408046201577675).

-------------------------

ChiliChilton | 2026-12-22 19:01:26 UTC | #2

Opt-in Tripwire questions

Thanks for pulling these together. A few questions that seem to apply to every opt-in variant so far:

1. **What fires it?** Stonehedge uses an OP_RETURN proof against a NUMS key. The Dec 7 thread described the Tripwire as something "only ... a benign ECDLP breaker" would trigger. If a real attacker never triggers it, what does an opted-in leaf gain over simply not reusing addresses?
2. **Trigger block.** Stonehedge says the trigger doesn't affect transactions in the same block. Would Freestone do the same, and what protects exposed keys spent in that block?
3. **Fallback.** None of the variants can make consensus check that a SHRINCS leaf exists, because only the leaf being spent is visible. If a tripwired ECC-only tree fires, the coins are frozen. Should wallet standards require a fallback leaf whenever a leaf opts in?
4. **Reserved bit.** sipa warned that giving a reserved bit an intended meaning without enforcing it could make later disabling confiscatory. Does Freestone plan to use a leaf version, a key flag or an opcode, and how would it avoid that problem?

-------------------------

