# Bitcoin Quantum Parachute (BQP): a dormant emergency plan for the quantum transition

Ali.Mizani | 2026-12-22 17:59:29 UTC | #1

What should happen to coins that haven't moved if Bitcoin's signatures are shown to be broken before Bitcoin's own post-quantum upgrade is finished? BQP is a proposal I've been working on for that case: a pre-written emergency rule set that stays switched off unless it happens. It doesn't compete with the consensus process. It's a fallback in case the break comes first.

This is a first public draft, not a protocol ready to deploy. The architecture, parameters and security mechanisms aren't final, every number in the paper is a starting point for review, and I'd like all of it picked apart. This post is a summary; the paper has the full design, the numbers, the limits and the sources.

- Paper (PDF): [BQP-v1.0.pdf](https://github.com/bqp-network/bqp/releases/download/v1.0/BQP-v1.0.pdf)
- GitHub: [github.com/bqp-network/bqp](https://github.com/bqp-network/bqp)
- Website: [bqp.network](https://bqp.network)

## The idea

Like a parachute, BQP is packed in advance in the hope that it's never used. Nobody wants a parachute in normal flight; when the plane is falling, the same passengers compete for one.

Packing it means registering: a wallet links each address to a second, post-quantum key. Registering locks no bitcoin and leaves every coin where it is, under its owner's keys. No coin moves, the holder pays no fee, and nothing about the owner is written to the chain. Registration alone protects no coin under today's rules. Protection begins only if the emergency rule is switched on, and if Bitcoin's own upgrade goes live before any break, the signers stand down and the emergency code is retired unused.

| Your coins | While the rule is switched off | If a break is shown first |
|---|---|---|
| Registered in time | Nothing changes | They move only with a second, post-quantum signature |
| Key never seen on the chain | Nothing changes | Still spendable by the owner through a commit route |
| Key exposed, not registered in time | Nothing changes | Locked in place to prevent theft: never confiscated, burned or handed to anyone else. The owner regains access by proving ownership with a quantum-resistant method accepted through Bitcoin's normal consensus process |
| Early pay-to-public-key, including coins attributed to Satoshi | Nothing changes | No known way out: no ownership proof exists for them today, so they stay locked unless they were registered in the window |

BQP issues no token and takes custody of nothing. Registration isn't open yet, and no one needs a seed phrase or private key to register.

## How it works

![One registration, three buttons, and signers who always step back|690x331](upload://hXN4hRb6CGiuhsVN8QvCMCAInoy.png)

**Registration.** A wallet derives a second key, SLH-DSA (FIPS 205), from the existing seed phrase by a route of its own that passes through none of its ordinary keys, so there are no new words to back up. The address's current key signs a short BIP-322 statement: "coins at this address also answer to this second key." Only a salted hash of that record is timestamped with OpenTimestamps, and the owner keeps an encrypted receipt. For a coin whose key has already been seen, the wallet first suggests moving it to a fresh hashed address and registering that one; the move costs a fee.

**The window.** It opens only after the audit and the public launch, once published readiness thresholds are met, and lasts twelve months, about 52,600 blocks. A trigger while it's open ends it at the Q-Day block. A registration anchored before its key is first seen on the chain, and before the Q-Day block, keeps full standing after the window.

**Switching it on.** Either a canary or a vote. The canary is bitcoin sent as an open bounty to public keys that nobody holds; it moves only if someone computes a private key from a public key, and every node checks that signature itself. The vote needs two-thirds of the emergency signers, on evidence anyone can check, and counts only once there are at least ten signers. It's provisional: the rule becomes permanent only through a second vote at least 144 blocks later, and without it the hold ends after 432 blocks.

**Once it's on.** Existing coins move only with a second, post-quantum signature; the table above shows what that means for each kind of coin. Nothing anchored after the Q-Day block counts as registered before the crisis. Every node computes that block the same way, 30 to 44 days before the trigger.

**The extra data.** Second signatures, receipts and timestamp proofs travel in a separate data area committed in each block's coinbase, so old nodes still receive a base block that's valid under today's rules. An SLH-DSA-128s signature is 7,856 bytes. The area's size cap isn't chosen yet; tests on a test network decide it.

**The signers.** They can trigger the rule but can't move, take or selectively lock coins, and validation never passes through them. Their emergency powers end for good once independent mining is back to strength, and after one year in any case. The protection stays.

Enforcement could come from mining pools (the preferred path), from economic nodes, with a chain split until pools follow, or, only if the protected chain can't keep going, from an emergency hard fork. BQP can be adopted without the third path, which is still a sketch.

## Prior work

The registration format is designed to follow the PACT construction (Paradigm, May 2026) and adds one field, the second key, so a spend needs two signatures and no proof system; compatibility still has to be shown in a prototype. Project Eleven's yellowpages links an address to new post-quantum keys in a registry; BQP anchors the same link in Bitcoin itself. The commit route and the canary come from Tadge Dryja's commit/reveal proposal and its proof of quantum computer, and the canary also from BitMEX Research's canary fund. The dormant-rule concept and the choice of a hash-based signature come from Matt Corallo. The protective lock follows the principle of BIP-361, made dormant and triggered by evidence instead of by date. BIP-360 and the Core contributors' Waystone design are where coins should go once they're active; BQP doesn't replace them.

If I've missed or misdescribed anyone's work, please say so.

## Objections I expect

**Why named signers at all?** A thief has no reason to announce a break by claiming a bounty, so the canary may stay silent, and a break that nobody demonstrates has to be carried by the vote on public evidence. Whether it could be recognised on the chain without named signers is open. The paper lists candidates (canaries a thief can't tell from ordinary coins, a temporary limit triggered by unusual movement of long-dormant exposed coins, and a signers' vote that only pauses while miner signalling makes the rule permanent) but designs none of them. If you see a way to drop the signers, I'd like to hear it.

**Isn't the freeze confiscation by another name?** The lock exists to prevent theft. A locked coin is never confiscated, burned or handed to anyone else, and the lock needs evidence before it starts, but it no longer expires. That makes the objection stronger, not weaker. The Core contributors dropped the Tripwire on 17 December after push-back, although it would only have disabled the elliptic-curve path of a new, optional output type. BQP goes further, because it locks coins that already exist.

**Why SLH-DSA?** Its security rests on hash functions alone, which Bitcoin already depends on, so the rule adds no new mathematical assumption. The cost is size. Once the SHRINCS specification is final and reviewed, BQP accepts it as a second signature.

## Questions for reviewers

1. Even if the whole design is rejected, is the registration format useful on its own? Should it be published and reviewed separately, as an Applications-layer standard?
2. Should the signers' vote exist at all, or only the canary?
3. How big can the second-signature area be, given that a delay on the commit route's waiting path can become a theft?
4. Is locking exposed coins with no end date acceptable while the proof of ownership that would release them is still research?
5. Should a dormant rule include an emergency hard fork at all?
6. What happens to Lightning channels, vaults and other pre-signed transactions?

"This can't work because..." is a useful answer too.

## Status

There's an early prototype: a registration tool with its draft standard, a model of the emergency rule with a table of scenarios, and a test harness. It hasn't been published or independently reviewed yet; it will be published at bqp.network for independent review and audit. Work on the node patch begins after this first round of feedback. There's no funder yet, and no written commitment from any wallet maker, mining pool or custodian.

The paper's Disclosure section describes how AI tools were used in the research and writing.

The full paper, with the details and sources: [BQP-v1.0.pdf](https://github.com/bqp-network/bqp/releases/download/v1.0/BQP-v1.0.pdf)

Any kind of feedback is welcome, short or long, friendly or not. If you'd like to work on any part of it, reply here or write to me; my address is in the paper and in the repository.

-------------------------

ChiliChilton | 2026-12-22 19:02:02 UTC | #2

Thanks for laying out the limits so plainly. A few questions on how BQP compares with the no-freeze alternatives:

1. For exposed coins that miss the window, BQP freezes them with no end date until a quantum-resistant ownership proof is adopted, and you note that proof isn't in v1. Evidence-graded settlement (thread 3615) instead escrows undefended spends, and its Dec 20 time-graded share would burn part of early claims. Did you weigh a delayed or graded settlement for unregistered exposed coins, rather than an open-ended lock?
2. Since a thief has no reason to spend the canary, the vote of named signers carries a silent break. With the minimum ten members, seven votes can switch on a rule that never lapses. Would you consider requiring miner signalling to make the rule permanent, which you list as a candidate?
3. The paper says a coin that only a forger registered inside the window doesn't freeze, and the first confirmed spend wins. Should version 1 say how many coins a hidden break before Q-Day could reach this way?
4. Lightning forced closes and vaults with deleted keys can lose funds at activation. Could the planned table of safe, locked and lost cases come before registration opens, so holders of those contracts know whether to register or unwind?

-------------------------

Ali.Mizani | 2026-12-22 20:02:31 UTC | #3

Thanks for reading it this closely. Taking the four in order:

1. Graded settlement instead of an open-ended lock. Only partly. The paper lists rate-limiting (Hourglass V2) among existing proposals and follows BIP-361's freeze. It does not weigh an escrow with a challenge window, and I have not modelled thread 3615, or its 20 December time-graded share, against BQP. I should. As I read it, the two designs agree wherever pre-break evidence exists: a BQP registration is evidence of the same kind, anchored on the chain before the break, and the spend goes through. They differ only for a coin with none. There, settlement pays whoever can sign after the window, a time-graded share burns part of it, and BQP locks it. Of those three outcomes the lock is the only one a later rule can still undo, though undoing it needs a consensus change. The price is the one you name: a live owner who missed the window waits for a proof that does not exist yet. If the evidence formats were aligned, a holder could prepare once and be covered under either rule. I would like to look at that with the author of 3615.

2. Miner signalling for permanence. Yes. Of the three candidates in the paper it is the one I find most promising, and on the pool path a rule that miners will not signal for is one they will not enforce anyway. Three things need solving first. The hold is 432 blocks, too short for signalling, so it would have to run for a retarget period or two, which raises the cost of a false alarm. Signalling is concentrated too: a handful of pools carry most of the hashrate. And a majority that withholds its signal can let the hold lapse during a real break, which leaves the canary as the only unconditional trigger. I will write this variant up for review as an alternative, in the version 2.

3. How many coins a hidden break could reach. Yes, v1 should say it. Today it only says that the window limits when a forgery can be made, not how many coins it covers. Two bounds apply. By value, it is every exposed coin whose owner has not moved it or announced a registration first: at most the roughly 6.8 million BTC with a visible key as of March 2026. By work, each forged registration costs one key break, so the count is the machine time inside the window divided by the time per key. Even at ten minutes a key, one machine forges about 52,000 in twelve months. Since the largest exposed coins would be taken first, the value bound is the one that matters. The same machine could also spend those coins directly before activation. What forging adds is that it is invisible, and that the forger's coin does not freeze afterwards. I will add this to the limits.

4. The safe, locked and lost table. Yes. The window is twelve months and cannot be extended, so holders of channels and vaults need that table before the clock starts, not during it. In v1 it is a next step and not a launch condition. I will make it one: no launch block is named until the table is published and reviewed by Lightning and vault implementers. What is already clear is in the limits: a unilateral close pre-signed with the old signature is invalid after activation, a vault whose key was deleted stays locked unless it is unwound first, and no exemption is possible because a thief would use it.

If you have a view on the pause length in 2, or on a fair ramp in 1, I would like to hear it.

-------------------------

