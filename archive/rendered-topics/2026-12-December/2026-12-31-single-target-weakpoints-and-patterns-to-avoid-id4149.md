# Single-target weakpoints and patterns to avoid

AdamISZ | 2026-12-31 15:25:12 UTC | #1

This doesn't really belong in the protocol or implementation section, but I'll put it here for the sake of it.

The best publically known attacks come from the [Zhang](https://arxiv.org/abs/2512.15904) and [Klitz](https://arxiv.org/pdf/2512.16458) research. The latter was where we get the claim of L[1/2, 2], in particular. Cue a long discussion/argument of exactly what the real cost in bits is.

But here's the thing: that kind of attack is specifically **single-target** [1]. This is in stark contrast to the recent progress on attacking pairing curves like BN254 in which a large upfront preprocessing cost is reusable to solve *any* dlog. Here, these kinds of attacks require you to basically re-do the (probably immensely costly, if they ever become possible at all) whole attack for every dlog you crack.

Which brings up an interesting practical --- if still hypothetcal --- question: *which* dlog would an adversary actually attack first?

A naive answer is "patoshi" coins: 50 BTC per. That is not a great payoff if all of those keys are randomly generated ('just a bunch of keys') which they almost 100% certainly were. So no (or little) amortized cost.

Worth briefly mentioning that stuff like `1Counterparty..` isn't relevant as it's p2pkh and, because it's currently unspendable, the pubkey is not known [2] (a curious kind of security-from-obscurity :laughing: ). Otherwise it'd enter for contention with more than 2K BTC in-play.

A better answer, I think, lies in NUMS points. We first started using these in the bitcoin world in the original Confidential Transactions proposal as implemented in Elements, secp256k1-zkp and later in Liquid.
If you look at the BIP341 recommendations, it recommends a basic NUMS of hash(G) (basically), but it also recommends tweaking it with some rG for privacy. The thing is, Babylon Labs are using [the untweaked bare form of that point](https://github.com/babylonlabs-io/babylon/blob/8d195edbcfd45dfb49df16a79dabf6f82f52774e/docs/staking-script.md#32-the-unbonding-output) . Not that this is a criticism, but it's interesting specifically because there's non-trivial coins there. Like 4-5K BTC. [This link](https://pathwaysbtc.com/leads/lead_0mxgnx5gce25aec4ec437d9dc/per-output-nums-keys-babylon-s-4-528-btc-shares-one-internal-key-h) I haven't chased up the details on, but it looks like that amount is fully at risk of theft. That's a pretty remarkably large figure, but - there's more ...

Then there's L-BTC itself. Obviously with the disaster earlier this year, the amount held is cut from about 4K to about 1K BTC, but it's all exposed directly, and invisibly - in theory, at least. A nuance here crops up about inflate vs steal. The attack this year was so effective because inflate-then-exit worked almost surreally well. It shouldn't have, but effectively infinite inflation is a thing, while stealing isn't, in other cases:

... outside of Bitcoin but in the same conceptual area, there's Monero - also using a Confidential Transactions setup (until FCMP? But I have no idea where that stands given what's going on). So again, all directly and potentially invisibly exposed, here, to infinite inflation, but there is no bridge to some other not-inflatable asset. Depending on details there's about $7 billion at risk according to coinmarketcap. A different curve (ed25519), but in the same 256 bit set that's currently under discussion.

But there are other candidates. For example this (I struggled to believe it at first) [address](https://arkm.com/explorer/address/bc1ql49ydapnjafl5t2cp9zqpjwe6pdgmxy98859v2) is a p2wsh with single-key control being constantly reused by Robinhood and contains 140,000 BTC as I write! $7+ billion dollars is not a bad haul for 1 dlog. https://mempool.space/address/bc1ql49ydapnjafl5t2cp9zqpjwe6pdgmxy98859v2

I'm sure there are other cases like Robinhood. I shudder to think.

If there's any lesson from all this, it's that even single-target could be lucrative if attacks ever get anywhere close to practical; maybe consciously avoid design/deployment patterns like the ones described here.

But it remains a bit pie-in-the-sky for now, and (preprocessing at cost, then any dlog for cheap) would be *way, way worse than this*.

[1] I'm fairly confident that this is mostly or entirely true, from looking especially at Klitz's paper and having an LLM help me. Of course this says near-to-nothing about other attack techniques that haven't been published.

[2] uhh.. 'the pubkey'. well, not that there ever was one, but you know what i mean! (preimage etc etc; since it's a p2pkh, they can't choose any other script, they'd specifically have to find a pubkey which either they controlled (in which case easy, but that's a ridiculously powerful preimage attack), or, they just can get any (valid) pubkey in the string and then use the aforementioned single target dlog attack.

-------------------------

