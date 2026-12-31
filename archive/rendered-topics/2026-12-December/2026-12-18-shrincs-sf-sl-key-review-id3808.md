# SHRINCS SF+SL Key Review

JeremyRubin | 2026-12-18 19:19:56 UTC | #1


I wanted to evaluate the behavioral assumption behind [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md). If I give you a key which can sign either statefully or statelessly, how often are you going to do each? How many payments can we fit in a block as a function of your answer?

A related question occurred to me. How often do you already know, when you generate the address, that you'll *never* sign statefully?

This reminded me of a discussion we had in 2020. I wrote [Taproot (and graftroot) complexity](https://mirror.b10c.me/lists/bitcoindev/CAH5Bsr1vZ_T_4REUriwJ-1gTMN35g3yjEAzq1RYx6xALhtT2RA@mail.gmail.com/T/) with a group of other contributors. We wrote it anonymously and Bryan Bishop was kind enough to forward it to the list for us. I've since doxxed myself as one of the authors.

One concern we had was that you could enumerate all the things you might want to do with Bitcoin, find that most have an N-of-N happy path, and then the *one* thing that doesn't winds up being wildly popular. And even for the ones that do, how often do you actually take it?

I recommend [aj's reply](https://mirror.b10c.me/lists/bitcoindev/20200210002011.lelhcdmjejmoh6xv@erisian.com.au/), including the part where he corrects our byte counting.


## What am I backing up?

As I understand [the authors' argument](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#why-combine-stateful-and-stateless-signatures), if I can sign statefully today, I ought to be able to drop my signing device in the ocean, restore from a static backup and spend statelessly tomorrow. I may have intended to do 100% of my signing statefully. It's still a pretty good idea to be able to get my coins back.

I'll call the stateful component SF and the stateless component SL. With ordinary `shrincs_keygen` in draft 0.2.0 of BIP 363 I get both. If I've lost track of which one-time keys I've used, [I have to use SL](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#on-managing-state). A copy of the counter I made when I backed up my wallet would be actively dangerous here.

I'm happy to stipulate for the sake of argument that **every SF key must come with SL recovery**. Does it follow that every SL key should come with an SF key?

E.g., suppose I have a wallet which signs on any one of several replicas and I'm unwilling to keep them in sync w.r.t. which one-time keys I've used. I'd like a 32-byte SL pubkey. I can restore it from a static backup just fine. We could give me that and give everybody else the 48-byte SHRINCS key, without ever exposing an SF-only key type to Script.

There are two different calculations I'd like to do here. How much does using SF save? And how much does *bundling* SF and SL save?

## How often do you have to sign statefully to pay for the extra 16 bytes?

By standalone SL I mean the particular SLH-DSA parameter set used in SHRINCS. If you use the size of SLH-DSA-SHA2-128s here, you've given SHRINCS credit for shrinking the stateless signature before you've even used the stateful part.

For the moment assume one revealed pubkey, one signature, same script framing, same depth in a [P2MR](https://bips.dev/360/) tree. The output commits to 32 bytes in all cases. We pay for the pubkey when we reveal the leaf.

| Encoding | Key | Signature | Total (B) |
| --- | ---: | ---: | ---: |
| Standalone SL | 32 | 5776 | 5808 |
| SHRINCS, SL | 48 | 5777 | 5825 |
| SHRINCS, first SF | 48 | 548 | 596 |
| Standalone first SF | 32 | 548 | 580 |

Why 17 bytes? Sixteen for the other root and one for the SL indicator. Throughout the post I omit that byte wherever the key type already tells me the signature has to be SL. That's 5,776 bytes for standalone SL and 5,777 for SL under a key that accepts both. SF still needs its height byte. I'm giving SF its best case here, the first signature from an unbalanced FXMSS tree.

Let `p` be the fraction of **confirmed signatures** which are SF. Then the expected savings in witness bytes per signature over standalone SL are

```text
5808 - (596p + 5825(1-p)) = 5229p - 17
```

So you break even at **0.3251%**. One short signature buys you the overhead on another 306 stateless signatures.

How much does giving SF its best case matter? If the mean size of the SF signatures that actually confirm is `s`, I save `(5777 - s)p - 17` bytes per signature. Even if *every* SF signature is the [largest the draft allows](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md), 4,615 bytes, the break-even is `17 / (5777 - 4615)`, or **1.4630%**. I don't think you can make much of a case against *having* a stateful option on the basis of the 16 bytes.

Back to 548-byte SF signatures. Mean bytes and percentage saved count just the key and signature. For the fee column I use the one-in, two-out transaction in the next section. I [round each transaction up to whole vbytes](https://bips.dev/141/#transaction-size-calculations) before averaging the savings, then round to the nearest sat.

| SF | SL | Mean B | Saved | Sat saved at 10 sat/vB |
| --- | ---: | ---: | ---: | ---: |
| 0.0% | 100.0% | 5,825.00 | -0.29% | -50 |
| 0.3% | 99.7% | 5,809.31 | -0.02% | -11 |
| 0.5% | 99.5% | 5,798.86 | 0.16% | +15 |
| 1.0% | 99.0% | 5,772.71 | 0.61% | +81 |
| 10.0% | 90.0% | 5,302.10 | 8.71% | +1,258 |
| 50.0% | 50.0% | 3,210.50 | 44.72% | +6,490 |
| 90.0% | 10.0% | 1,118.90 | 80.74% | +11,722 |
| 99.0% | 1.0% | 648.29 | 88.84% | +12,899 |
| 100.0% | 0.0% | 596.00 | 89.74% | +13,030 |

Standalone SL costs 1,592 vB, vs. 1,597 vB for combined SL and 289 vB for first SF. Say my SL spends are recoveries at 100 sat/vB and my SF spends are at 10. Compared with using standalone SL for each transaction at its original feerate, I pay 500 sats extra on each recovery and save 13,030 sats on each SF spend. I need `13030p > 500(1-p)`. The fee break-even for this transaction is **3.70%**.

To cut the key and signature bytes in half you need **55.86%** SF usage. And if you get all the way to 90% SF, the other 10% still take up **52.06%** of the bytes.

## How many payments fit in a block?

Let's try filling a block. Give me one 41-byte input, two 43-byte P2MR outputs, a [Waystone-style](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) one-byte key type and a single CHECKSIG. I'll assume [depth-zero script execution](https://github.com/bitcoin/bips/pull/2388), default sighash and no annex. The SHRINCS curves use 48-byte pubkeys throughout.

The script is 51 bytes. The witness is a count, a length-prefixed signature, the length-prefixed script and a length-prefixed one-byte control block. That's 606 bytes for the first SF signature and 5,835 for SL. Including the marker and flag, that works out to

```text
SF     4 × (10 + 41 + 2 × 43) + 2 +   606 = 1,156 WU
SL     4 × (10 + 41 + 2 × 43) + 2 + 5,835 = 6,385 WU
```

Out of [4,000,000 WU](https://bips.dev/141/) I'll set aside 4,000 WU for the header, tx count and coinbase. For each point I pack as many whole transactions of the indicated shape as will fit. I round the number of SL signatures across the block to the nearest integer, ties up. I don't round each transaction to vbytes. I'm only looking at weight here. A separate limit on verification work could lower these numbers.

For comparison, take a [Taproot key path spend](https://bips.dev/341/#taproot-key-path-spending-signature-validation) with the same input and output counts, default sighash and no annex. Each input has a 66-byte witness including the count and length. The outputs are still 43 bytes apiece. That's 616 WU for one input and two outputs, or **6,487 transactions per block**.

![Transactions per block as the fraction of stateless signatures increases, for three input and output counts](upload://mUemUhkqS1B6jC5xLUskFzcgxUj.png)



E.g., if 10% of the signatures are SL I get 2,142 SF transactions and 238 SL transactions. For one input and two outputs that's **2,380 instead of 3,456** transactions per block, a 31% drop.

Now pay ten people in each transaction. I'm counting one output as change and each other output as a payment.

![One input with one, ten or a hundred recipient outputs and one change output, measured in payments per block](upload://BRLVUsITsEcGjyhlW3abWSi1S5.png)



| SL | 1 in, 2 out | 2 in, 2 out | 1 in, 11 out | Payments, 11 out |
| --- | ---: | ---: | ---: | ---: |
| 0% | 3,456 | 2,074 | 1,477 | 14,770 |
| 1% | 3,307 | 1,968 | 1,449 | 14,490 |
| 5% | 2,818 | 1,632 | 1,348 | 13,480 |
| 10% | 2,380 | 1,344 | 1,238 | 12,380 |
| 25% | 1,621 | 880 | 996 | 9,960 |
| 50% | 1,059 | 558 | 750 | 7,500 |
| 90% | 681 | 352 | 539 | 5,390 |
| 100% | 625 | 322 | 503 | 5,030 |

At the same 10% I can make **12,380 payments** in 1,238 transactions. In fact I can make 5,030 payments batching ten at a time with *all SL* vs. 3,456 paying one at a time with *all SF*.

Of course I've given myself an awfully convenient set of UTXOs in the second plot. Where'd I get the one coin big enough to pay 100 people? I'll come back to that. These are single blocks full of the indicated transactions, with no allowance for creating or later spending those coins.

Signature depth matters quite a bit more for capacity than it did for breaking even. With all SF, one input and two outputs, going from 548 bytes to 918 bytes (a balanced tree of depth 24) takes me from 3,456 to **2,618 transactions per block**. If I sign a bunch of replacements and mine the last one, it's the size of the last one I care about here.

## How often do you want the choice?

Now suppose we have a 32-byte SF key type and a 32-byte SL key type. If I want the option to use either at spend time, I can make a tree with two leaves. I reveal one pubkey and one 32-byte sibling. If I only want one, I reveal one pubkey.

So, ignoring the indicator for a second, I pay 32 or 64 bytes depending on which policy I picked. SHRINCS splits the difference and charges me 48.

Let `u` be the fraction of these on-chain authorizations for which I'd have put *both* leaves in the tree, and `q = 1-p` the fraction of signatures which are SL. Putting the indicator back in, the savings from having only the combined format, relative to having only the two separate formats, are

```text
32(1-u) + 64u - 48 - q = 32u - 16 - q
```

So the break-even for `u` is `(16 + q)/32`. It ranges from 50% to 53.125%. For the 90% SL case it's 52.8125%.

Here are two ways I can get you exactly the same ten SF and ninety SL signatures.

* A. A custodian has 90 coins for which they'd never permit SF. Ten coins belong to people who want to sign statefully and be able to recover from seed. All ten do an ordinary spend.
* B. All 100 coins have the latter policy. Ten get spent statefully. The other 90 get swept from a restored wallet.

| Of 100 spends | SL only | Either | SF used | 48 B format saves |
| --- | ---: | ---: | ---: | ---: |
| A | 90 | 10 | 10 | -13.7 B/spend |
| B | 0 | 100 | 10 | +15.1 B/spend |

**Every output in both examples has an SL spending path.** In the two-leaf construction the SF-only key sits alongside a separate SL recovery leaf. Everybody can recover from seed given the wallet's derivation and tree parameters, and I can still get the answer to change signs.

If I offer the short SL key *alongside* ordinary SHRINCS, I can save the custodian the extra bytes on all 90 spends in A and leave the other ten alone. In B nothing changes. There's no break-even threshold for adding that option.

I think this is an important distinction w.r.t. [Dustin Ray's post](https://groups.google.com/g/bitcoindev/c/4jDUWQndNT8). When I restore a wallet from seed I'm very happy to have had both options. Dustin describes a custodian whose signing devices replicate, fail over and get restored as a matter of course. They'd decline the SF option up front. If the only format on offer is 48 bytes, we both wind up putting the same size SL signature on chain. I have no idea what fraction of custodians agree with Dustin.

His [point about cloning](https://mirror.b10c.me/lists/bitcoindev/b4bb636b-819b-4039-a7ee-c45886181477n@googlegroups.com/T/) is worth making separately. If I restore from seed I know I lost my state. If I restore a VM snapshot I might be quite confident that I still have it. The existence of an SL fallback does me very little good in the second case.

How seriously should you take that break-even point?

* I'm comparing two rather specific menus of key types. The arithmetic assumes the two components can share a `pk_seed`. I'll get to the case where they don't.
* The number assumes that bundling saves exactly one 32-byte Merkle level whenever I want both paths. Crossing depth 7 to 8 costs another two bytes of CompactSize. And if I want a timelock on SL recovery, a combined key by itself doesn't implement my policy in the first place.
* The BIP authors have a good point about multisig. In a 2-of-2 where either signer can independently choose SF or SL, naively expanding the four combinations into equally deep leaves costs 64 bytes of Merkle proof. Two combined keys cost 32 extra bytes. If both signers always switch together there are only two combinations, and it's a wash before the indicator bytes. You'd want to price the actual script.


### Do I want all the combinations?

There's an assumption hiding in the multisig example above. Who said I wanted all four combinations?

Suppose I'm constructing a 2-of-2. I might want to permit either party to lose their signing state, but budget for at most one SL signature. Or I might want both parties to sign statefully in the ordinary case and permit both to sign statelessly after a CSV delay.

If I give both parties ordinary SHRINCS keys behind a single 2-of-2 CHECKSIGADD script, I've implicitly authorized all four combinations. Neither party needs the other's permission to switch signing methods.

Maybe that's exactly what I want! But particularly in presigning protocols, where I'm making assumptions about the weight of a transaction somebody else is going to broadcast, I'd like to be able to express which combinations I'm agreeing to.

Of course, if I prohibit SL + SL altogether, I'd better have thought about what happens if we both lose state.

But being able to carefully think through and plan transaction budgets in a protocol is much less of a footgun than automatically over-authorizing $2^t {n \choose t} $ combinations of keys.

## Can we estimate p?

If I had to estimate `p`, I'd ask each class of user how many signatures they'd put on chain, and what fraction of those would be SF. I'd weight the answers by the former. One exchange and one Lightning node don't get one vote apiece. And if the exchange can sweep 100 deposits with one signature, it doesn't get 100 votes either.

Here's one thing we can measure, with a fairly heroic set of assumptions.

Take the [script reuse counts published by setherskine](https://gist.github.com/setherskine/54f2e227db39a0a1ad1e32d38c4f205b) for the UTXO set at height 935,000. Restrict to the 82,907,558 outputs above 1,000 sats. Give each distinct script a brand new key with K SF slots. Spend every coin once, one signature per input, SF until you run out.

For the scripts with more than K outputs, subtract K times the number of such scripts from the number of outputs on them. That's how many SL signatures you need.

| Slots | Scripts over budget | UTXOs on them | SL spends | SL share |
| --- | ---: | ---: | ---: | ---: |
| 32 | 154,117 | 16,754,229 | 11,822,485 | 14.26% |
| 256 | 7,608 | 6,383,915 | 4,436,267 | 5.35% |

Those are my calculations from the published counts in `shrincs_policy_alive.json`. I didn't reparse the UTXO set. This tells us something about exhaustion if we carry over that reuse distribution. It tells us very little about wallet policy. E.g., we don't know how many times someone has already signed with a key, let alone how many signatures they handed to someone privately. Please don't use a chain rescan to decide it's safe to reuse a counter.

### Lightning

Lightning is funny here. If there's *anyone* who can maintain state, you'd think it'd be a Lightning node. If I can bound the number of times a key ever signs by protocol, maybe I only want SF. Of course, remembering which commitment I'm on and knowing which one-time keys I've ever signed with are two different requirements.

Take the BIP's example of five signatures a second under a funding key. For a balanced FXMSS tree of depth `d`, you have `2^d` slots and a signature size of `531 + 16d + ceil(min(d,32)/8)` bytes.

| Depth | SF bytes | Slots | Days at 5 sig/s |
| --- | ---: | ---: | ---: |
| 16 | 789 | 65,536 | 0.15 |
| 20 | 854 | 1,048,576 | 2.43 |
| 24 | 918 | 16,777,216 | 38.84 |
| 28 | 983 | 268,435,456 | 621.38 |
| 32 | 1047 | 4,294,967,296 | 9,942.05 |

That bottom row requires generating over four billion WOTS+C pubkeys up front. If you're going to do SF only, I'd like to know how you're rotating the key or getting out of the channel before you run out of slots, including the ones burned on failed attempts.

But consider a hypothetical PQ version of the [BOLT 2](https://github.com/lightning/bolts/blob/191462825ae341f0a27098765c075f01ca9bc6c2/02-peer-protocol.md#committing-updates-so-far-commitment_signed) / [BOLT 3](https://github.com/lightning/bolts/blob/191462825ae341f0a27098765c075f01ca9bc6c2/03-transactions.md#commitment-transaction) protocol with two signatures on the funding input.

1. Every signature I send you for your commitment transaction is SL. Likewise every signature you send me for mine.
2. If we cooperatively close, we both sign SF.
3. If I unilaterally close, I already have your SL signature. I add my SF signature.

Assume I still have my signer and a safe slot, and we've dealt with fees for the different witness sizes. Ignore HTLCs and subsequent spends. If the probability of a cooperative close is `c`, the SF fraction on chain is `(1+c)/2`.

We could sign a million times statelessly, sign twice statefully, and have **100% stateful usage on chain** for the funding input.

When do we want to commit to the choice? Suppose you've already given me your signature. Under [P2MR](https://bips.dev/360/#common-signature-message-construction) you've [signed for a particular leaf](https://bips.dev/342/#common-signature-message-extension). If switching from SF to SL changes the leaf, I need your signature for that leaf too. If both choices are in the same leaf and your signature doesn't commit to mine, I can decide at broadcast time. Maybe I want that flexibility. Maybe we'd rather fix the signing method up front so we can budget for fees.

## What I would actually propose

### An SL-only key alongside SHRINCS

One of the [arguments for bundling](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#why-combine-stateful-and-stateless-signatures) is that I can't accidentally give myself an SF key with no way to recover. Ordinary `shrincs_keygen` gives me that protection. But the draft also [allows a key-generation variant to disable either component](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#disabling-a-signing-component). I can set `sl_root` to 16 zero bytes and give myself exactly the footgun we were trying to avoid. Requiring 48 bytes in Script doesn't force me to have a working SL key.

Now turn that around. If I've deliberately disabled SF by setting `sf_root` to 16 zero bytes, why do I have to send you the zeroes?

My starting point would be two key types.

```text
SHRINCS_SL    pk_seed || sl_root
SHRINCS       pk_seed || sl_root || sf_root
```

For the short form I'd reject SF signatures and reconstruct the omitted SF root as a specified constant for message binding. The key type tells me to expect SL, so I can leave off the indicator too. That saves **17 bytes** on each such spend and changes nothing for ordinary SHRINCS. I get 627 transactions in the one-in, two-out block vs. 625. I can also put the short key in a descriptor and know the verifier will reject SF even if I change signing software.

This would need specification and review, including derivation, import and signature binding. Today's verifier expects 48 bytes.

I'd separately be interested in `SHRINCS_SF = pk_seed || sf_root`. E.g., I might want to express in Miniscript that I can spend immediately with SF or use an SL recovery key after a CSV delay. That would make it particularly easy to leave out the recovery branch altogether. We can consider the short SL type independently.

### One script path, two wallets

Suppose I buy a hardware wallet A for stateful signing. I already have a perfectly good stateless wallet B which I'd like to use for recovery. I'd like to take a pubkey from each wallet and put them in *one* script path. Why should I have to set them up together?

A gives me `pk_seed_A || sf_root_A` and B gives me `pk_seed_B || sl_root_B`. These are independently generated keys. `pk_seed` is public. It's the independent **secret** seeds that separate the wallets. We could design a keygen that coordinates on a common public seed. Here I'd like to use the two keys I've already got.

One way of doing this would be a 64-byte paired key, with one CHECKSIG.

```text
<PAIR || pk_seed_A || sf_root_A || pk_seed_B || sl_root_B> OP_CHECKSIG
```

`PAIR` is the one-byte type. The signature indicator tells the verifier which half to use. I'd want signatures bound to the transaction and the entire ordered pair, including both public seeds, their roles and the type. This is a proposed format. You can't just concatenate two pubkeys and feed them to `shrincs_verify`. It lets me keep the per-signer choice in a multisig without exposing an SF-only CHECKSIG.

If we do have both standalone key types there's also a pretty mundane way of doing it in one leaf.

```text
OP_IF <SL_B> OP_ELSE <SF_A> OP_ENDIF OP_CHECKSIG
```

That's 72 bytes of script, two 34-byte pushes and four opcodes. [The selector](https://bips.dev/342/) is one more serialized byte for false (SF) or two for true (SL). Here's the whole input witness and the one-in, two-out block again. Only the shared and paired keys need the SL indicator.

| Policy | SF wit. B | SL wit. B | All SF tx/block | All SL tx/block |
| --- | ---: | ---: | ---: | ---: |
| Shared seed, 48 B | 606 | 5,835 | 3,456 | 625 |
| Independent pair, 64 B | 622 | 5,851 | 3,409 | 624 |
| Two leaves, 32 B each | 622 | 5,850 | 3,409 | 624 |
| One IF leaf, 32 B each | 628 | 5,857 | 3,392 | 623 |

The paired key and the two-leaf tree tie exactly on SF. Either I send you the other 32-byte pubkey or I send you its 32-byte leaf hash. On SL the two-leaf tree wins by the one indicator byte. The IF costs another 6 or 7 bytes over the two-leaf tree depending on the selector. Both one-leaf versions reveal both keys. With two leaves I can keep the unused key hidden.

What do I need to back up? If I drop A in the ocean, I can spend with B and a copy of the public descriptor, including A's pubkey. I don't need A's counter or secret. **B's seed by itself won't tell me what A's pubkey was.** If the requirement is that I be able to regenerate both halves from one seed and the tree parameters, ordinary SHRINCS gives me something extra here. And of course A can spend the coins by itself. Having B doesn't make reusing a one-time key on A safe.

Suppose I pair A with B in one descriptor and with C in another. How many SF counters do I get? **One**, if it's the same SF key. Every SF signature for either pair, or for ordinary SHRINCS with that same SF component, consumes a slot from the same tree. I'd use a fresh SF key per pairing if I couldn't keep all those uses under [one counter](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#on-managing-state).

### Scoped Authorization Delegation

I'd also propose we consider [Scoped Authorization Delegation](https://jeremyrubin.github.io/regscript/guide/text/scoped-authorization-delegation.html) independently of which signature schemes we adopt. This doesn't require RegScript.

Suppose I'm an exchange. I'd like to give every customer a different deposit address and sweep a bunch of them with one signature. I can make deposit i pay to

```text
TapBranch(B, Delegate(0x00 || tag_i))
```

where `tag_i` is a fresh opaque 16-byte value. The selector requests the immediate sibling. The remaining bytes are committed to by the leaf and ignored by the selector.

I spend the first deposit through B with a signature committing to all the inputs and outputs. Every subsequent deposit takes the delegation leaf and proves that its sibling is B. The earlier input actually has to have spent through B. Merely revealing B as a sibling somewhere else doesn't cut it.

Each additional witness is 53 bytes. One byte for the item count, 18 for the length-prefixed leaf, and 34 for the length-prefixed control block.

I'd better be able to recover `tag_i` too. Even spending directly through B requires the hash of the other leaf. I'd derive the tags from backed-up material and a recoverable deposit index, or back them up with the deposit records.

What if the exchange already has a third leaf for recovery? Take `TapBranch(TapBranch(B, Delegate(0x00)), R_i)`. I can bury the tag in the rarely used recovery branch `R_i`, or just use a different recovery pubkey per deposit. Both routine paths already carry the 32-byte hash of `R_i`. Making that branch unique costs **zero extra bytes** on those paths and I can drop the 16-byte tag from the delegation leaf. B stays the same across deposits.

I wouldn't add a level just to do this. With two siblings in the proof each additional witness now costs `53 - 16 + 32 = 69` bytes. I'll stick with the 53-byte version below.

If I also want to avoid signing twice with the same key, let B be a balanced P2MR subtree of 256 different signing keys. Use a fresh one per sweep or replacement while supplies last. This does mean keeping track of which keys I've used. Each of those keys can authorize any deposit in the group. Revealing B links the spends. I'd need a plan for late deposits too.

Let's price that using the same assumptions as above, with one 43-byte output back to the exchange. The first input goes down nine levels, eight inside B and one above it. That adds 290 bytes including the CompactSize change. A depth-zero SF witness is 606 bytes. A delegated SL sweep of N deposits costs `6125 + 53(N-1)` witness bytes. The witness column sums the input witnesses. The whole transaction includes the marker and flag.

| 100 deposits | Witness B | Whole tx vB | Sat at 10 sat/vB |
| --- | ---: | ---: | ---: |
| Independent SF | 60,600 | 19,304 | 193,040 |
| Delegated SL | 11,372 | 6,997 | 69,970 |
| Delegated SF | 6,143 | 5,690 | 56,900 |
| Delegated standalone SL | 11,355 | 6,993 | 69,930 |

With the 48-byte keys on both sides, at **11 deposits** I can sign statelessly once and beat signing statefully for each deposit, even giving every independent signature the 548-byte best case. Give the independent SF keys the 32-byte encoding I just proposed and it takes **12 deposits**.

How many *payments* did we make sweeping those deposits? Zero. So let's also spend those same 100 deposits directly to 100 customers and make one change output. That's 100 inputs and 101 outputs. No conveniently pre-consolidated coin.

![Deposits consolidated per sweep-only block and recipients paid per payout-only block under three different signing policies](upload://tykvggNmELN9qibyO06i2oWc58O.png)


| Input policy | Sweeps | Deposits | Payout txs | Payments |
| --- | ---: | ---: | ---: | ---: |
| Independent SF | 51 | 5,100 | 42 | 4,200 |
| Delegated SL | 142 | 14,200 | 88 | 8,800 |
| Delegated SF | 175 | 17,500 | 100 | 10,000 |
| Delegated standalone SL | 142 | 14,200 | 88 | 8,800 |

The first two numbers on each line are for a block full of sweeps. The last two are for a separate block full of payouts. With one SL signature per payout transaction I can pay **8,800 people per block** vs. **4,200** with an independent SF signature per input. If I can do both optimizations I get 10,000.

### Back to the behavioral assumption

Go back to comparing the 48-byte format alone with the two separate 32-byte formats. I can change which one wins without convincing a single additional person to sign statefully.

Take 900 SL-only exchange deposits and 100 ordinary wallet inputs which want both paths. Of those 100, 90 spend statefully. Leave the wallets alone and vary how many deposits the exchange sweeps per signature. Give both encoding designs the same delegation rules. Each exchange sweep costs us 17 extra bytes for a combined key. The 100 wallets save `90 × 16 + 10 × 15 = 1590` bytes between them.

| Deposits/sig | Sigs | SF share | Either share | 48 B format saves |
| --- | ---: | ---: | ---: | ---: |
| 1 | 1,000 | 9.00% | 10.00% | -13,710 WU |
| 9 | 200 | 45.00% | 50.00% | -110 WU |
| 10 | 190 | 47.37% | 52.63% | +60 WU |
| 100 | 109 | 82.57% | 91.74% | +1,437 WU |

Going from nine deposits per signature to ten flips which format wins. At 100, the exchange is responsible for 90% of the inputs and about 8% of the signatures.

I wouldn't read too much into whether we're saving 16 bytes here or there. I *would* be pretty interested in whether the people who expect to use the 5,777-byte signatures are also the people most likely to amortize one over a few hundred inputs.

I've deliberately avoided trying to come up with a single optimal menu of key types. My own inclination is to support all three, SL, SF and SHRINCS, and let people express the policies they actually want. But I'm considerably more convinced of the case for offering SL alongside SHRINCS than I am of the case for exposing SF on its own. I hope the analysis above is useful even if you come to a different conclusion.

For people actually building wallets, signing devices, exchanges, Lightning nodes, etc., which of these policies would you put in your descriptors? If you expect to sign statefully, would you want recovery off the same seed or in a different wallet? How many inputs could you cover with one signature?

And for those who'd like to require every SF key to have an SL recovery path, is there a reason you'd object to also having a 32-byte SL-only key?

## Addenda: Consideration for SF-only being helpful in certain contexts.

If I lose my state I can't recover from a static backup with SF-only. Well, take the Lightning funding input above. If I lose my latest commitment and your signature, I already can't close safely on my own. Restoring my SL key doesn't get me your signature back.

What if I lose *just* my SF counter? If I still have to sign at broadcast time, SL can get me out. But suppose we each keep a complete, signed copy of our own current commitment. Now neither of us needs a fresh funding signature to close.

Suppose CHECKSIG can commit to extra data. For Alice's commitment, she sends Bob a hash of her signature. Bob signs the transaction and that hash. Script hashes the signature Alice supplies on the stack and checks both signatures. For Bob's commitment they reverse roles. Either party spending their copy has to provide the exact signature the other committed to. That's a choice of CHECKSIG semantics, independent of SHRINCS.

That won't force either of us to keep a backup. We'd also have to handle [revoked commitments](https://github.com/lightning/bolts/blob/191462825ae341f0a27098765c075f01ca9bc6c2/02-peer-protocol.md#completing-the-transition-to-the-updated-state-revoke_and_ack) and budget two SF slots per signer per pair of commitments, plus failed attempts.

At depth 24 I save `5,777 - 918 = 4,859` bytes per signature I send you using SF instead of SL. Same saving if that signature goes on chain, holding the rest of the witness fixed. Ordinary SHRINCS already gives us that. Short SF-only keys buy us another **32 witness bytes** once on a two-key close. I can see the appeal here and still sympathize with wanting an SL fallback generally.

*Note: Astra-6.3 was used heavily in the production of this analysis. The ideas are mine and I have checked the analysis for errors, apologies for any that have made it through.*

-------------------------

JeremyRubin | 2026-12-18 19:20:35 UTC | #2

For those interested in reproducing or editing the analysis:

[details="Reproducing the tables and figures"]

Save this as `shrincs.py`. Run `python3 shrincs.py --tables-only` with Python 3.10+ for Markdown and CSVs. For the PNGs, install Matplotlib (`python3 -m pip install matplotlib==3.10.8`) and run `python3 shrincs.py`. The script includes the published reuse counts and runs offline. Outputs go in `results/`.

```python
#!/usr/bin/env python3
"""Rebuild the tables and figures for "SHRINCS, wallet behavior and block capacity"

    python3 shrincs.py                  # self-checks, Markdown, CSVs, three PNGs
    python3 shrincs.py --tables-only    # standard library only
    python3 shrincs.py --out my-results # choose the output directory

Python 3.10+. For figures, install matplotlib (tested with 3.10.8).
All inputs are below. The script runs offline. It prices serialized lengths,
does no signing and does not need a Bitcoin node. The snapshot calculation
starts from published aggregate counts, not a scan of the UTXO set.

Sources and scope, 18 December 2026
  https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md (draft 0.2.0)
  https://bips.dev/141/, https://bips.dev/341/ and https://bips.dev/360/
  https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789
  https://jeremyrubin.github.io/regscript/guide/text/scoped-authorization-delegation.html
  https://gist.github.com/setherskine/54f2e227db39a0a1ad1e32d38c4f205b
"""
import argparse
import csv
from decimal import Decimal as D, ROUND_HALF_UP
from pathlib import Path

# The stateless payload is the SLH-DSA parameter set in the draft.
# Only keys supporting both components need the SL indicator.
KEY, SHORT_KEY = 48, 32
SL, RAW = 5777, 5776
BASE = SHORT_KEY + RAW
PREMIUM = KEY + SL - BASE
TAG, INNER_DEPTH, N, RATE = 16, 8, 100, 10
# Illustrative allowance for the block header, transaction count and coinbase.
# The budget is in WU. Never round individual transaction sizes for packing.
BUDGET = 4_000_000 - 4_000

# From shrincs_policy_alive.json in the gist above. Outputs > 1,000 sats.
# Each tuple contains (slot budget, scripts over budget, outputs on those scripts).
UTXOS = 82_907_558
REUSE = [(32, 154_117, 16_754_229), (256, 7_608, 6_383_915)]


def sf(d):
    """FXMSS at actual leaf depth d. Index width is capped at four bytes."""
    if not 1 <= d <= 255:
        raise ValueError("leaf depth outside 1..255")
    index = (min(d, 32) + 7) // 8
    # Height byte, R, index, grind counter, WOTS+C chain values, Merkle path.
    return 1 + 16 + index + 2 + 32 * 16 + 16 * d


def avg(p, size):
    """Mean public key + signature bytes. p is the on-chain stateful share."""
    return KEY + p * size + (1 - p) * SL


def delta(n, dual, stateless):
    """WU saved by requiring 48-byte keys versus separate 32-byte types.

    One signature per revealed key. A dual policy needs one extra 32-byte
    sibling under the split design. A stateless signature saves one byte
    there. Counts can overlap, e.g. a dual-policy user who went stateless.
    """
    return 32 * dual - (KEY - SHORT_KEY) * n - (SL - RAW) * stateless


def cs(n):
    """Byte length of Bitcoin's CompactSize prefix."""
    if not 0 <= n < 2**64:
        raise ValueError("invalid CompactSize")
    return 1 if n < 253 else 3 if n < 2**16 else 5 if n < 2**32 else 9


def item(n):
    return cs(n) + n


def signed(sig, depth=0, key=KEY):
    """Three witness items, default sighash, no annex, one CHECKSIG."""
    script = 1 + 1 + key + 1  # direct push, type, key bytes, OP_CHECKSIG
    return cs(3) + item(sig) + item(script) + item(1 + 32 * depth)


def delegated(n, sig, key=KEY, inner=INNER_DEPTH, tag=TAG):
    """First deposit signs from inside B. Remaining inputs delegate to B.

    Every deposit root is TapBranch(B, Delegate(00 || unique_tag)).
    Only the source goes down inside B. Each delegate proves a single
    sibling and carries the one-byte selector plus its own tag.
    """
    if n < 1 or not 0 <= inner <= 127:
        raise ValueError("invalid sweep")
    follower = cs(2) + item(1 + tag) + item(1 + 32)
    return signed(sig, 1 + inner, key) + (n - 1) * follower


def weight(n, witnesses, outputs=1):
    """Full tx weight. All inputs are native witness, outputs P2MR or P2TR.
    'witnesses' is the sum of input witness sizes, excluding marker and flag.
    """
    txin = 36 + item(0) + 4
    txout = 8 + item(34)
    stripped = 4 + cs(n) + n * txin + cs(outputs) + outputs * txout + 4
    return 4 * stripped + 2 + witnesses


def vsize(n, witnesses, outputs=1):
    return (weight(n, witnesses, outputs) + 3) // 4


def payment_deltas():
    """Whole vB saved on SF and added on SL for one input, two outputs."""
    base = vsize(1, signed(RAW, key=SHORT_KEY), 2)
    return base - vsize(1, signed(sf(1)), 2), vsize(1, signed(SL), 2) - base


def one_leaf(sig, recovery):
    """One OP_IF leaf, two separately typed keys, SL selected by true.
    Count both pushes and all four opcodes. The branch selector is a
    separate witness item. Each key type identifies its component.
    """
    script = 4 + 2 * (1 + 1 + SHORT_KEY)
    return cs(4) + item(sig) + item(int(recovery)) + item(script) + item(1)


def block_weight(txs, inputs, recipients, sl_pct):
    """Block payload, with one signature per input and one change per tx.
    Round the SL count across the entire block to the nearest integer,
    breaking ties upward. With a constant cost per path and fixed widths
    it doesn't matter which particular transactions get the SL inputs.
    """
    count = inputs * txs
    sl_count = (count * sl_pct + 50) // 100
    short_tx = weight(inputs, inputs * signed(sf(1)), 1 + recipients)
    return short_tx * txs + sl_count * (signed(SL) - signed(sf(1)))


def taproot_capacity(inputs, recipients):
    """P2TR key path, default sighash, no annex, one change output."""
    return BUDGET // weight(inputs, inputs * (cs(1) + item(64)), recipients + 1)


def capacity(inputs, recipients, sl_pct):
    """Maximum whole txs fitting the weight budget at this requested mix.
    sl_pct is an integer percentage of signatures. Counts exclude coinbase.
    """
    if not (inputs >= 1 and recipients >= 1 and 0 <= sl_pct <= 100):
        raise ValueError("invalid workload")
    lo, hi = 0, BUDGET // weight(inputs, 0, recipients + 1) + 1
    while hi - lo > 1:
        mid = (lo + hi) // 2
        if block_weight(mid, inputs, recipients, sl_pct) <= BUDGET:
            lo = mid
        else:
            hi = mid
    return lo


def crossover(key=KEY):
    """First n for which one delegated SL beats n independent SF spends."""
    first = delegated(1, SL)
    extra = delegated(2, SL) - first
    return (first - extra) // (signed(sf(1), key=key) - extra) + 1


def pct(a, b=1, places=2):
    x = 100 * D(a) / D(b)
    return str(x.quantize(D(1).scaleb(-places), rounding=ROUND_HALF_UP)) + "%"


def sweep_options(n):
    """Return labels and total input witness lengths for an n-input spend."""
    return [("Independent SF", n * signed(sf(1))),
            ("Delegated SL", delegated(n, SL)),
            ("Delegated SF", delegated(n, sf(1))),
            ("Delegated standalone SL", delegated(n, RAW, SHORT_KEY))]


def tables():
    """Rows are used verbatim for both the post's Markdown and the CSVs."""
    yield "sizes", ["Encoding", "Key", "Signature", "Total (B)"], [
        [label, key, sig, key + sig] for label, key, sig in [
            ("Standalone SL", SHORT_KEY, RAW), ("SHRINCS, SL", KEY, SL),
            ("SHRINCS, first SF", KEY, sf(1)), ("Standalone first SF", SHORT_KEY, sf(1))]]

    sf_saved, sl_extra = payment_deltas()
    rows = []
    for bp in [0, 30, 50, 100, 1000, 5000, 9000, 9900, 10000]:
        p = D(bp) / 10000
        cost = avg(p, sf(1))
        saving = RATE * (p * sf_saved - (1 - p) * sl_extra)
        sats = saving.quantize(D(1), rounding=ROUND_HALF_UP)
        rows.append([pct(p, places=1), pct(1 - p, places=1), f"{cost:,.2f}",
                     pct(BASE - cost, BASE), f"{sats:+,}"])
    yield "usage", ["SF", "SL", "Mean B", "Saved", f"Sat saved at {RATE} sat/vB"], rows

    rows = []
    for q in (0, 1, 5, 10, 25, 50, 90, 100):
        batch = capacity(1, 10, q)
        rows.append([f"{q}%", f"{capacity(1, 1, q):,}", f"{capacity(2, 1, q):,}",
                     f"{batch:,}", f"{10 * batch:,}"])
    yield "capacity", ["SL", "1 in, 2 out", "2 in, 2 out", "1 in, 11 out",
                       "Payments, 11 out"], rows

    # PAIR needs the indicator. Separate leaves and the IF script use raw SL.
    rows = []
    for name, a, b in [
        ("Shared seed, 48 B", signed(sf(1)), signed(SL)),
        ("Independent pair, 64 B", signed(sf(1), 0, 64), signed(SL, 0, 64)),
        ("Two leaves, 32 B each", signed(sf(1), 1, SHORT_KEY), signed(RAW, 1, SHORT_KEY)),
        ("One IF leaf, 32 B each", one_leaf(sf(1), False), one_leaf(RAW, True))]:
        rows.append([name, f"{a:,}", f"{b:,}", f"{BUDGET // weight(1, a, 2):,}",
                     f"{BUDGET // weight(1, b, 2):,}"])
    yield "wallets", ["Policy", "SF wit. B", "SL wit. B", "All SF tx/block",
                      "All SL tx/block"], rows

    # Both cases have exactly ten SF and ninety SL signatures.
    yield "policies", ["Of 100 spends", "SL only", "Either", "SF used",
                       "48 B format saves"], [
        [name, 100 - dual, dual, 10, f"{delta(100, dual, 90) / 100:+.1f} B/spend"]
        for name, dual in [("A", 10), ("B", 100)]]

    rows = []
    for k, scripts, outputs in REUSE:
        # Sum max(n_i - k, 0) using only scripts for which n_i > k.
        lost = outputs - scripts * k
        rows.append([k, f"{scripts:,}", f"{outputs:,}", f"{lost:,}", pct(lost, UTXOS)])
    yield "reuse", ["Slots", "Scripts over budget", "UTXOs on them", "SL spends", "SL share"], rows

    # Both commitment copies together cost each signer two slots if fully presigned.
    yield "lightning", ["Depth", "SF bytes", "Slots", "Days at 5 sig/s"], [
        [d, sf(d), f"{2**d:,}", f"{2**d / (5 * 86400):,.2f}"] for d in (16, 20, 24, 28, 32)]

    rows = []
    for name, w in sweep_options(N):
        v = vsize(N, w)
        rows.append([name, f"{w:,}", f"{v:,}", f"{v * RATE:,}"])
    yield "sweep", [f"{N} deposits", "Witness B", "Whole tx vB", f"Sat at {RATE} sat/vB"], rows

    # Contrast one internal output with 100 customer outputs + change.
    # Both transactions have 100 inputs. The sweep contributes zero payments.
    rows = []
    for name, w in sweep_options(N):
        sweeps = BUDGET // weight(N, w)
        pays = BUDGET // weight(N, w, N + 1)
        rows.append([name, sweeps, f"{sweeps*N:,}", pays, f"{pays*N:,}"])
    yield "withdrawals", ["Input policy", "Sweeps", "Deposits", "Payout txs",
                          "Payments"], rows

    rows = []
    for batch in (1, 9, 10, 100):
        # 900 SL-only deposits, 100 unbatched dual users, 90 of those sign SF.
        sources = (900 + batch - 1) // batch
        count = 100 + sources
        rows.append([batch, f"{count:,}", pct(90, count), pct(100, count),
                     f"{delta(count, 100, sources + 10):+,} WU"])
    yield "population", ["Deposits/sig", "Sigs", "SF share", "Either share",
                         "48 B format saves"], rows


def figures(out):
    # Only the plots need Matplotlib. Use its bundled font and no GUI.
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    from matplotlib.ticker import PercentFormatter, StrMethodFormatter

    ink, green, orange, gray = "#172F3A", "#006E65", "#AF451C", "#607481"
    plt.rcParams.update({"font.family": "DejaVu Sans", "font.size": 12,
                         "text.color": ink, "axes.labelcolor": ink,
                         "xtick.color": gray, "ytick.color": gray})

    def plot(title, xlabel, ylabel):
        fig, ax = plt.subplots(figsize=(9, 5.25), layout="constrained")
        ax.set_title(title, loc="left", fontsize=16, fontweight="bold", pad=15)
        ax.set_xlabel(xlabel, labelpad=9)
        ax.set_ylabel(ylabel, labelpad=10)
        ax.grid(axis="y", color="#DFE6E9")
        ax.set_axisbelow(True)
        ax.spines[:].set_visible(False)
        ax.tick_params(length=0, pad=7)
        return fig, ax

    def save(fig, name):
        fig.savefig(out / name, dpi=180, facecolor="white")
        plt.close(fig)

    def comparison(fig, ax, shapes, payments=False):
        fig.set_size_inches(9, 7)
        grid = fig.add_gridspec(2, 1, height_ratios=[3, 1])
        ax.set_subplotspec(grid[0])
        footer = fig.add_subplot(grid[1])
        footer.axis("off")
        rows = []
        for i, k, color, _ in shapes:
            scale = k if payments else 1
            counts = [taproot_capacity(i, k)] + [capacity(i, k, q) for q in (0, 10, 100)]
            rows.append([f"{i} in, {k+1} out"] + [f"{scale*n:,}" for n in counts])
        table = footer.table(cellText=rows, cellLoc="center", bbox=[0, 0, 1, 1],
                             colLabels=["Per block", "Taproot key path", "SHRINCS 0%",
                                        "SHRINCS 10%", "SHRINCS 100%"], edges="horizontal")
        table.auto_set_font_size(False)
        table.set_fontsize(11)
        for (r, c), cell in table.get_celld().items():
            cell.set_edgecolor("#DFE6E9")
            if r == 0 or c == 1:
                cell.get_text().set_weight("bold")
            if r and c == 0:
                cell.get_text().set_color(shapes[r-1][2])

    def labels(ax):
        ax.yaxis.set_major_formatter(StrMethodFormatter("{x:,.0f}"))
        ax.legend(loc="upper right", frameon=False, fontsize=11)

    # Keep the first two charts on the same horizontal scale. At a given
    # SL share the first counts transactions and the second counts recipients.
    qs = list(range(101))
    fig, ax = plot("Transactions per block", "Stateless share of signatures",
                   "Transactions")
    shapes = [(1, 1, green, "-"), (2, 1, orange, "--"),
              (1, 10, ink, "-.")]
    for inputs, payees, color, style in shapes:
        ys = [capacity(inputs, payees, q) for q in qs]
        ax.plot(qs, ys, color=color, ls=style, lw=2.6,
                label=f"{inputs} in, {payees+1} out")
    for x, xy in [(0, (10, 3510)), (10, (23, 2630)), (100, (79, 1130))]:
        y = capacity(1, 1, x)
        ax.scatter(x, y, color=green, zorder=4)
        ax.annotate(f"{y:,}", (x, y), xy, color=green, weight="bold",
                    arrowprops=dict(arrowstyle="-", color=green))
    ax.xaxis.set_major_formatter(PercentFormatter(100))
    ax.set(xlim=(-1, 101), ylim=(0, 3800), xticks=range(0, 101, 10))
    labels(ax)
    comparison(fig, ax, shapes)
    save(fig, "transactions.png")

    fig, ax = plot("Recipient payments per block", "Stateless share of signatures",
                   "Payments, excluding change")
    # One input, k paid recipients, one further output for change.
    shapes = [(1, 100, orange, "--"), (1, 10, ink, "-."), (1, 1, green, "-")]
    for _, k, color, style in shapes:
        ys = [k * capacity(1, k, q) for q in qs]
        ax.plot(qs, ys, color=color, ls=style, lw=2.7)
        ax.text(97, ys[57] + 740, f"{k} recipient" + ("s" if k > 1 else "") +
                f" per tx   ·   {ys[-1]:,}", color=color, ha="right", weight="bold")
        ax.text(1, ys[0] + 800, f"{ys[0]:,}", color=color, weight="bold")
    ax.xaxis.set_major_formatter(PercentFormatter(100))
    ax.yaxis.set_major_formatter(StrMethodFormatter("{x:,.0f}"))
    ax.set(xlim=(0, 100), ylim=(0, 24500), xticks=range(0, 101, 10))
    comparison(fig, ax, shapes, payments=True)
    save(fig, "payments.png")

    fig, ax = plot("Spending 100 deposits per transaction",
                   "Per block, with 100 inputs per transaction", "")
    # Solid bars are paid recipients in a payout block. Light bars are
    # internal deposits consolidated in a separate, sweep-only block.
    cases = sweep_options(N)[:3]
    for offset, outputs, color, label in [
            (.18, 1, "#93AABB", "Deposits consolidated"),
            (-.18, N + 1, green, "Recipients paid")]:
        x = [N * (BUDGET // weight(N, w, outputs)) for _, w in cases]
        bars = ax.barh([i + offset for i in range(3)], x, .32, color=color, label=label)
        ax.bar_label(bars, labels=[f"{v:,}" for v in x], padding=6, fontsize=11)
    ax.set_yticks(range(3), labels=[name for name, _ in cases])
    ax.xaxis.set_major_formatter(StrMethodFormatter("{x:,.0f}"))
    ax.set(xlim=(0, 20600), xticks=range(0, 20001, 5000), ylim=(-.55, 2.7))
    ax.grid(False)
    ax.legend(loc="upper left", bbox_to_anchor=(-.02, 1.04), ncol=2,
              frameon=False, fontsize=11)
    save(fig, "delegation.png")


def check():
    """Regression checks on the article's fixed examples and prefix boundaries."""
    assert taproot_capacity(1, 1) == BUDGET // 616
    assert payment_deltas() == (1303, 5)
    assert BUDGET // weight(1, signed(sf(24)), 2) == 2618
    assert [sf(d) for d in (1, 8, 9, 20, 32, 255)] == [548, 660, 677, 854, 1047, 4615]
    assert (cs(252), cs(253), cs(65535), cs(65536)) == (1, 3, 3, 5)
    assert signed(SL, 8) - signed(SL, 7) == 34
    assert signed(sf(1)) == 606 and signed(SL, 9) == 6125
    assert delegated(100, SL) == 6125 + 99 * 53 == 11372
    assert vsize(100, 11372) == 6997
    assert [delta(n, 100, n - 90) for n in (1000, 200, 190, 109)] == [-13710, -110, 60, 1437]
    assert weight(1, signed(sf(1)), 2) == 1156
    assert weight(1, signed(SL), 2) == 6385
    assert signed(SL, 0, 64) == signed(RAW, 1, SHORT_KEY) + 1 == 5851
    assert BUDGET // weight(1, signed(RAW, key=SHORT_KEY), 2) == 627
    assert (one_leaf(sf(1), False), one_leaf(RAW, True)) == (628, 5857)
    assert [capacity(1, 1, q) for q in (0, 10, 100)] == [3456, 2380, 625]
    assert 10 * capacity(1, 10, 10) == 12380
    for i, k in [(1, 1), (2, 1), (1, 10), (1, 100)]:
        for q in range(101):
            n = capacity(i, k, q)
            assert block_weight(n, i, k, q) <= BUDGET < block_weight(n + 1, i, k, q)
    for key, k in [(KEY, 11), (SHORT_KEY, 12)]:
        assert crossover(key) == k
        unit = signed(sf(1), key=key)
        assert delegated(k - 1, SL) >= (k - 1) * unit and delegated(k, SL) < k * unit


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--out", type=Path, default=Path("results"))
    parser.add_argument("--tables-only", action="store_true")
    args = parser.parse_args()
    check()
    args.out.mkdir(parents=True, exist_ok=True)
    blocks = []
    for name, headers, rows in tables():
        with (args.out / (name + ".csv")).open("w", newline="", encoding="utf-8") as f:
            csv.writer(f).writerows([headers, *rows])
        lines = [headers, ["---"] + ["---:"] * (len(headers) - 1), *rows]
        table = "\n".join("| " + " | ".join(map(str, line)) + " |" for line in lines)
        blocks.append("## " + name + "\n\n" + table)
    (args.out / "tables.md").write_text("\n\n".join(blocks) + "\n", encoding="utf-8")
    # Raw chart points, including each transaction count before multiplying.
    with (args.out / "capacity-curves.csv").open("w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(["sl_percent", "inputs", "recipients", "transactions", "payments"])
        for q in range(101):
            for i, k in [(1, 1), (2, 1), (1, 10), (1, 100)]:
                n = capacity(i, k, q)
                writer.writerow([q, i, k, n, n * k])
    gap = SL - sf(1)
    print("SF break-even vs standalone SL:", pct(PREMIUM, gap, 4))
    print("Largest SF signature break-even:", pct(PREMIUM, SL - sf(255), 4))
    print("Depth-24 SF transactions per block:", BUDGET // weight(1, signed(sf(24)), 2))
    print("SF share for half the bytes saved:", pct(PREMIUM + BASE // 2, gap))
    sf_saved, sl_extra = payment_deltas()
    print("Break-even with SL at 10x the SF feerate:", pct(10 * sl_extra, sf_saved + 10 * sl_extra))
    print("Share of bytes when 10% sign SL:", pct(KEY + SL, 9 * (KEY + sf(1)) + KEY + SL))
    print("SL share for half the bytes consumed:", pct(KEY + sf(1), KEY + sf(1) + KEY + SL))
    print("First cheaper delegated SL sweep:", crossover(), "or", crossover(SHORT_KEY))
    print("Bytes saved per SL signature replaced at depth 24:", SL - sf(24))
    print("Short SF keys save on a two-key close:", 2 * (KEY - SHORT_KEY))
    # c percent cooperative closes each use 2 SF, the remainder use 1 SF.
    for c in (0, 50, 80, 100):
        print(f"{c}% cooperative closes, SF share:", pct(2 * c + (100 - c), 200))
    if not args.tables_only:
        figures(args.out)
    print("Wrote", args.out.resolve())


if __name__ == "__main__":
    main()
```

[/details]

-------------------------

moonsettler | 2026-12-18 19:34:05 UTC | #3

I would add that ~1 trillion signatures budget for SL as the only option sounds like insanity to me. I believe a ~1 million option should also exist which could cut the signature size further down by over 40%.

Even signing 10 million times with a 20 bit budget would still be secure enough in practical terms (afaik), this is not a binary switch between safe and unsafe.

-------------------------

JeremyRubin | 2026-12-18 19:42:01 UTC | #4

if you know that you're doing stateless and on consumer "hand-cranked" hardware, assuming 24 hours a day and 30 seconds per signature generated, it's about a year of signing to exhaust.

Extending this by a 2^5 factor means like 30 years of straight clicking... budgeting in 8 hours for sleep, 8 hours for play... yeah for consumer click-through wallets you probably don't need that big of a budget.

-------------------------

moonsettler | 2026-12-18 19:46:41 UTC | #5

[quote="JeremyRubin, post:4, topic:3808"]
yeah for consumer click-through wallets you probably don’t need that big of a budget.
[/quote]

Which is not an argument against having the extreme option as well! But come on...

-------------------------

sanket1729 | 2026-12-20 07:13:07 UTC | #6

I wouldn’t assume high-volume custodians will default to stateless signing just because their signers replicate and fail over. In a typical enterprise Kubernetes setup, pods are replaceable, while a shared database holds durable counters and leases coordinate workers. Custodians already face the same non-reuse requirement when allocating deposit addresses, along with several standard issues that come with distributed systems at scale, which require synchronizing counters across multiple online entities via a shared database. If a failover causes the same address to be issued to two customers, the transaction alone can’t tell you whom to credit.

The same rule applies to a SHRINCS signing slot. Reserve it durably before use, and never reissue it after a crash, failover, or restore. Custodians that can enforce that across their signing fleet could use SF. 

SL-only seems like a natural fit for cold wallets that sign infrequently and expect to replace or restore an offline HSM from a static backup.

-------------------------

jonasnick | 2026-12-21 11:15:52 UTC | #7

Let me try to summarize your suggestions as I understand them:

- Keep the 48-byte SHRINCS public key, which allows the signer to choose between stateful (SF) and stateless (SL) signing at signing time.
- Additionally support a 32-byte SL-only public key, saving 17 witness bytes per spend.
- Consider a 32-byte SF-only public key, allowing protocols to restrict the permitted signing methods and associated transaction weights.
- Consider a 64-byte public key combining independently generated SF and SL keys, potentially from different wallets.
- Independently of the signature scheme, consider Scoped Authorization Delegation to amortize a single signature over multiple transaction inputs.

I understand you're particularly interested in the second suggestion.

I agree that the argument for bundling a stateless recovery path with every stateful key doesn't imply that every stateless key should come with a stateful component. We should update the BIP's rationale to cover that.

I think there's a good case for specifying a stateless-only key generation algorithm.
I'd like wallet developers to opt into the stateful optimization only after carefully considering the state management requirements.

The question of how to generate and import SL-only keys also came up in the BIP pull request ([jaromil](https://github.com/bitcoin/bips/pull/2407#issuecomment-7638434923), [ChiliChilton](https://github.com/bitcoin/bips/pull/2407#issuecomment-7821902416), [00xJS](https://github.com/bitcoin/bips/pull/2407#issuecomment-7877738757)).
BIP 363 [describes how to disable a signing component](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#disabling-a-signing-component), but leaves key derivation and import for these variants unspecified.

I see two ways to address this.

1. Specify how to generate and import 48-byte SL-only keys by deriving a pseudorandom value from the seed in place of `sf_root`.
2. Introduce a 32-byte SL-only key type as you suggest.

The advantage of (1) is that someone observing a stateless spend needn't learn whether the wallet supports stateful signing.
Using a public constant for `sf_root` would give that up.
Adoption of (2) would split the anonymity set of stateless spends, affecting even users who stick with ordinary SHRINCS.

With (2), the key type itself tells you that only SL signatures are accepted.
But as @conduition [pointed out previously](https://delvingbitcoin.org/t/handling-pq-signatures-on-the-stack/3128/3), if Script permits `OP_SIZE` on large stack elements, you can distinguish SF and SL signatures by length.
For example, this script would require an SL signature under an ordinary 48-byte SHRINCS key.
In your example of immediate SF spending and timelocked SL recovery, you could use the same comparison to apply the relative timelock only to SL signatures.

So (2) would let you express an SL-only policy directly in the key type and save the extra script bytes.
I'm skeptical that the 17-byte saving alone warrants an additional key type, given that it amounts to less than 0.3% of the combined public key and signature size.

-------------------------

JeremyRubin | 2026-12-22 00:19:57 UTC | #8

how about it's just 32 bytes, without a key type, and allow validation under either?

This allows for also in theory a motivated party to make keys that are ambiguous, if you want to do a bunch of hash grinding to find a "Hermaphroditic" key.

But for regular users it will be either one or the other.

If you're doing a protocol, you can just open the commitments one layer to show what you got or do the size trick if really needed, we could also just allow an explicit key byte in this case.


edit: without a key type meaning a unique key type, which depending on how the proposal is put together could be either no byte or a shared marker.

-------------------------

conduition | 2026-12-28 23:15:39 UTC | #9

Hey @JeremyRubin, thank you for the investigation, Interesting and very encouraging break-even numbers. Regarding your suggestions:

[quote="JeremyRubin, post:1, topic:3808"]
### An SL-only key alongside SHRINCS

One of the [arguments for bundling](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#why-combine-stateful-and-stateless-signatures) is that I can’t accidentally give myself an SF key with no way to recover. Ordinary `shrincs_keygen` gives me that protection. But the draft also [allows a key-generation variant to disable either component](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md#disabling-a-signing-component). I can set `sl_root` to 16 zero bytes and give myself exactly the footgun we were trying to avoid. Requiring 48 bytes in Script doesn’t force me to have a working SL key.

Now turn that around. If I’ve deliberately disabled SF by setting `sf_root` to 16 zero bytes, why do I have to send you the zeroes?
[/quote]

This would create complexities for the spec. Specifically this part:

[quote="JeremyRubin, post:1, topic:3808"]
For the short form I’d reject SF signatures and reconstruct the omitted SF root as a specified constant for message binding.
[/quote]

This would mean every stateless signature is valid under two distinct pubkeys: The regular SHRINCS key with `sf_root = zeros(16)`, and the 32-byte short form you propose. This breaks exclusive ownership (albeit, in a very trivial way). Fixing this ambiguity would demand some very awkward changes in the reference code and the security proof that I think would be best to avoid.

I have a less complex suggestion. Removing the `sf_root` from the pubkey and replacing it in-code with `zeros(16)` makes SHRINCS signers and verifiers effectively identical to stock SLH-DSA, just with different parameters, and every message prefixed with 16 zero bytes. That seems out of scope as a modification to SHRINCS. We'd be better off deploying this modified form of SLH-DSA as a distinct standalone scheme, via CHECKSIGMUX, or a new opcode, etc. There's no need to fold this under the umbrella of SHRINCS, because SLH-DSA is already a separate standardized algorithm.

[quote="JeremyRubin, post:1, topic:3808"]
### One script path, two wallets

Suppose I buy a hardware wallet A for stateful signing. I already have a perfectly good stateless wallet B which I’d like to use for recovery. I’d like to take a pubkey from each wallet and put them in *one* script path. Why should I have to set them up together?
[/quote]

I'm not sure i understand the point of this design. What you have here is a device (A) that can manage state, and a device (B) that cannot. Both bring their own keys to the party, and you want to marry the two sets of keys in a 1-of-2 multisig. Seems like that would be easy to do in a very privacy friendly way, using distinct leaves in P2MR, one for each SHRINCS key. This would be indistinguishable from a regular 1-of-1 wallet to on-chain observers. I think your table shows this as an option. 

I don't see why merging two SHRINCS pubkeys keys together inside the SHRINCS scheme would have any benefit over this, or over the explicit scripted OP_IF design that you also mentioned. Indeed merging the keys seems worse, because if you lose both devices then the only way to recover is with the seed for device B. The stateless path for device A is disabled, so state loss is tantamount to a complete destruction of device A's signing path. With separate keys, both devices A and B can always sign statelessly (and the SL path can always be disabled if you want it to be for some odd reason). 

[quote="JeremyRubin, post:1, topic:3808"]
### Scoped Authorization Delegation

I’d also propose we consider [Scoped Authorization Delegation](https://jeremyrubin.github.io/regscript/guide/text/scoped-authorization-delegation.html) independently of which signature schemes we adopt. This doesn’t require RegScript.

Suppose I’m an exchange. I’d like to give every customer a different deposit address and sweep a bunch of them with one signature. I can make deposit i pay to

```plaintext
TapBranch(B, Delegate(0x00 || tag_i))

```

where `tag_i` is a fresh opaque 16-byte value. The selector requests the immediate sibling. The remaining bytes are committed to by the leaf and ignored by the selector.

I spend the first deposit through B with a signature committing to all the inputs and outputs. Every subsequent deposit takes the delegation leaf and proves that its sibling is B. The earlier input actually has to have spent through B. Merely revealing B as a sibling somewhere else doesn’t cut it.
[/quote]

Neat idea, similar to this thread: https://groups.google.com/g/bitcoindev/c/oFbEQb_DB3I

I like it for the throughput gains but am against it on privacy grounds. Aggregating/delegating in this way necessarily associates coins together on-chain as belonging to a common owner making chainalysis' job easier and worsening privacy for everyone. 

Users can already do this by negligence today (reusing addresses), but there is no incentive to do so besides minor convenience. Going forward, address reuse will actually be _disincentivized_ when using the stateful component of SHRINCS, because of how UXMSS signatures grow with key reuse. Delegation would break this by strongly incentivizing users to reuse scripts, moving everyone closer to an ethereum-like account model where most transactions are easily linked.

-------------------------

jonasnick | 2026-12-29 14:51:39 UTC | #10

I share @conduition's privacy concerns.
That's also why I haven't pursued similar ideas when they've come up in the past.

I wouldn't call this cross-input signature aggregation (CISA), as the subject of your mailing list post (https://groups.google.com/g/bitcoindev/c/56J0xa4Ly20) suggests, since no signatures are aggregated.
Perhaps something like cross-input authorization reuse (CIAR) would be more appropriate.
Unlike CISA as we typically use the term, it requires the inputs to share a spending condition and therefore doesn't work for coinjoins.

-------------------------

JeremyRubin | 2026-12-29 17:47:32 UTC | #11

Agreed on terminology being misapplied wrt CISA, let's call it Cross Input Grouped Authentication Reuse  (CIGAR)... as a way to roll-up groups of cig-natures. This also hints that there are some undesirable side effects[^1]. 

It's provable that you can't aggregate hash based sigs without a-priori setup (e.g. a shared mpc key) or breaking the black-box model of the hash (and doing a ZK-verifier). Assuming those are out of scope for the time being in Bitcoin consensus, CIGAR is as good as it gets.

Will reply on the technical points later. Thanks for your replies!

[^1]: smoking kills...

-------------------------

JeremyRubin | 2026-12-29 18:57:47 UTC | #12

[quote="conduition, post:9, topic:3808"]
This would mean every stateless signature is valid under two distinct pubkeys: The regular SHRINCS key with sf_root = zeros(16), and the 32-byte short form you propose. This breaks exclusive ownership (albeit, in a very trivial way). Fixing this ambiguity would demand some very awkward changes in the reference code and the security proof that I think would be best to avoid.
I have a less complex suggestion. Removing the sf_root from the pubkey and replacing it in-code with zeros(16) makes SHRINCS signers and verifiers effectively identical to stock SLH-DSA, just with different parameters, and every message prefixed with 16 zero bytes. That seems out of scope as a modification to SHRINCS. We’d be better off deploying this modified form of SLH-DSA as a distinct standalone scheme, via CHECKSIGMUX, or a new opcode, etc. There’s no need to fold this under the umbrella of SHRINCS, because SLH-DSA is already a separate standardized algorithm.

    
  

 JeremyRubin:
[/quote]
I think we're talking past each other. This doesn't really need to be a part of the spec, it is a part of the opcode integration.

In script, a short pk always canonicalizes, for verification to a 48 byte form. You can just give a SL-only form if desired, which sets sf_root = 0.

Would not impact the SHRINCs library at all, this is just a script detail?

-------------------------

conduition | 2026-12-30 23:00:42 UTC | #13

[quote="JeremyRubin, post:12, topic:3808"]
I think we’re talking past each other. This doesn’t really need to be a part of the spec, it is a part of the opcode integration.

In script, a short pk always canonicalizes, for verification to a 48 byte form. You can just give a SL-only form if desired, which sets sf_root = 0.

Would not impact the SHRINCs library at all, this is just a script detail?
[/quote]

Ah, my understanding was that you were suggesting to change the spec. Apologies, I was mistaken.

Still, how one uses a cryptosystem affects the cryptographic properties of that system. SHRINCS comes with certain prescribed usage invariants, among them is the public key format. Breaking those invariants (e.g. by modifying the pubkey encoding under some special situations) breaks properties of the cryptosystem, often in unexpected ways. I don't feel comfortable encouraging that.

-------------------------

