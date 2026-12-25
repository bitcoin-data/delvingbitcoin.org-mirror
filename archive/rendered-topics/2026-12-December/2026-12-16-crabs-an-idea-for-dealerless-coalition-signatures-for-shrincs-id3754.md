# CRABS: An idea for dealerless coalition signatures for SHRINCS

arbedout | 2026-12-16 19:13:57 UTC | #1

# CRABS: An idea for dealerless coalition signatures for SHRINCS

# Preamble:

After my presentation at OP_NEXT in April on the idea of 'oblivious signing' (using zero-knowledge proofs to convince a cosigner that a spending policy has been satisfied), I received quite a bit of feedback.


The most repeated ask was 'what are you doing about quantum computing?' The ZK proof system we landed on - Google's libZK - is post-quantum, but the underlying signature scheme is very firmly reliant on Taproot and MuSig2.

As I underlined during my presentation, any post-quantum signature scheme that allows for some form of signature aggregation would allow the underlying construction to be useful. With that in mind, and after seeing Jonas Nick's talk on OP_CHECKSHRINCS, SHRINCS and SHRIMPS at the same conference, I began looking into how exactly we can retain the privacy-preserving qualities of MuSig2 (multiple signers sharing a single key and producing a single signature, in particular) without inventing any new cryptographic primitives or signature schemes.

That work has accelerated considerably in light of *waves hands* everything going on, to the point that I'd like to start asking others to provide feedback on the underlying concept (because of course no one is busy with anything else right now... :slight_smile: ) .

## Revisiting Kelsey, Lang and Lucks

In Section 15.2 of their paper, *[Hash-based Signature Schemes for Bitcoin](https://eprint.iacr.org/2025/2203)*, Kudinov and Nick discuss a construction in another paper by Kelsey, Lang and Lucks (from here on I'll refer to it as KLL), described in *[Turning Hash-Based Signatures into Distributed Signatures and Threshold Signatures](https://doi.org/10.62056/a6ksudy6b)*.

Despite the absence of the algebraic properties that make key aggregation so natural with Schnorr, KLL affords us a number of other qualities we associate with MuSig2 and threshold Schnorr:

* A single public key.
* A single, ordinary hash-based signature, irrespective of the number of participating signers.
* Support for both threshold signatures and more interesting signing coalitions (more on that in a bit!).
* An unchanged verification algorithm - same old SHRINCS, no new opcodes
* Relatively inexpensive signing, requiring two round trips between signers and an untrusted aggregator.

Sounds great, right?  There is just one (completely devastating) flaw: KLL relies upon a trusted dealer to generate and distribute secret material. This sort of defeats the point of Bitcoin multisignatures in practice, and so Kudinov and Nick (rightly, IMO), dismiss it's suitability for multisig.

In the very next section of the paper they discuss general MPC techniques for realizing multisignatures; citing a different paper, it seems that generating single signatures for SPHINCS+ would take nearly 90 minutes using MPC via garbled circuits.

Reading these two sections back-to-back naturally leads to the question: *instead of using MPC to distribute signatures, can we use MPC to dispense with the need for KLL's trusted dealer in the first place?*

I suspect this is possible, albeit with a few caveats. In the tradition of SHRIMPS and PRAWNS, I've been calling this skunkworks project **CRABS** (for **C**ompact **R**otatable **A**ggregate **B**oolean **S**ignatures).

I want to be as explicit as possible here, for those who won't read the KLL paper: **this is not a new technique for aggregating hash-based signing keys**. We inherit that property by implementing KLL. Nor is this a new signature scheme meant to compete with SHRINCS; it's instead meant to maintain full compatibility ("let SHRINCS be SHRINCS"). What we're attempting to do is implement the functionality of KLL's dealer as a distributed computation, specialising the construction for SHRINCS.

## Moving the expensive computation to key generation

In KLL, the dealer generates the underlying hash-based key pair, distributes secret material to the trustees and constructs a set of public correction values (the CRV). At signing time, the contributions of an authorised coalition, combined with the appropriate corrections, yield the elements of an ordinary hash-based signature.

This means, if we want to replace the trusted dealer, we'll need to perform MPC at provisioning time, rather than every time we want to sign a transaction through the stateful path.

Broadly speaking, the division of labour looks like this:

| Operation | Mechanism |
|----|----|
| Distributed key generation | MPC |
| Generation of coalition-specific signing material | MPC |
| Routine stateful signing | KLL |
| Signature verification | Unmodified SHRINCS |

The economics of this are quite different. A custodian might reasonably tolerate an expensive, infrequent provisioning ceremony in a way that they wouldn't tolerate an equivalently expensive signing operation.


As conduition points out in discussing flexible XMSS trees, SHRINCS affords us considerable flexibility in the size and geometry of the stateful signing tree. 

Given that KLL's provisioning costs scale with the number of one-time signing keys we manufacture, being able to provision relatively modest signing budgets makes the prospect of replacing the dealer with MPC considerably more tractable.

Our current work uses honest-majority MPC,  together with a specialised binary SHA-256 evaluator. This introduces a more restrictive trust assumption at provisioning time than one finds in MuSig2 that is worth making explicit. Our initial objective is active security against one corrupt participant in a three-party provisioning ceremony, rather than security against a malicious majority. All-but-one malicious safety is a stretch goal. We can scale up from 3 parties to arbitrarily many, as long as we wave away performance and storage concerns :wink: - but 3 is minimum for honest-majority, so right now 2-of-2 provisioning is not covered (but you could have three parties provision and a two-of-two of signers!).

## Coalitions are more interesting than thresholds

One of the neat bits of KLL is that an *m*-of-*n* threshold is really just a special case of a more general construction involving signing coalitions. The paper already makes provision for assigning one-time signing keys to different coalitions.

We've been exploring what happens if we take this notion a little further and treat the specification of those coalitions as a compilation problem, using Sigbash's original idea of logic gates compiled into Boolean abstract syntax trees.

Consider, for example , the following policy:

```
(Alice AND Bob) OR (Carol AND David AND Eve)
```

Rather than representing this policy in Bitcoin Script, we can compile it into a set of coalitions and manufacture the appropriate signing capabilities for each of them, under a single SHRINCS public key.

This means we can decide at provisioning time which combinations of people ought to be able to exercise the signing authority associated with that key, and how many signatures each combination ought to be able to produce.

Our alpha implementation compiles Boolean expressions into canonical sets of coalitions, allocates finite signing budgets to those coalitions, and places their one-time signing capabilities in a common, uniform-depth tree. (Open research question: do we leave this entirely out of Script, or do we take advantage of the XMSS tree to insert different coalition types at different depths and enforce them with OP_SIZE?)

From the perspective of the verifier, a signature produced by Alice and Bob needn't look any different from one produced by Carol, David and Eve.

There are some interesting implications for custodians - a Boolean coalition is much more flexible than simple threshold signatures, and if we're going to use OP_SIZE to enforce them, maybe we can even use OP_CHECKSEQUENCEVERIFY to build something more expressive than decaying timelocks. The really neat thing (IMO): none of this requires that Bitcoin's consensus rules anticipate the sorts of signing policies that people might wish to construct in the future.

The compiler currently supports 14 operators (AND, OR, NOT, XOR, NAND, NOR, IFF, IMPLIES, THRESHOLD, WEIGHTED_THRESHOLD, EXACTLY, AT_MOST, MAJORITY and VETO), so we can do things like

```
AND(WEIGHTED_THRESHOLD(3; Alice:2, Bob:1, Carol:1), EXACTLY(1, David, Eve))
```

to select coalitions satisfying a weighted threshold alongside a choice of one of two other signers.

Two caveats:

There is an important subtlety when it comes non-monotone Boolean expressions (Oleksandr Kurbatov's work on BLISK runs into this as well): we can use a predicate containing a NOT or XOR to determine which coalitions receive signing material; we cannot, by doing so, prove the *absence* of a participant from a signing ceremony. Once a coalition possesses a sufficient set of signing capabilities, the presence of additional people cannot invalidate those capabilities.

There are also fairly obvious combinatorial limits to the coalitions we can manufacture that KLL discusses. An arbitrary policy may entail a great many coalitions, and that complexity has to be borne somewhere. In this case it is borne off-chain, principally in provisioning costs, storage and the allocation of one-time signing keys. KLL goes into this, but it's a bit non-intuitive; e.g. a 10-of-20 policy has 184,756 minimal authorized coalitions; a 20-of-20 policy has exactly one coalition.

## What about recovery?

One of the appealing things about SHRINCS is that it affords the efficiency of stateful signatures without making the continued availability of signing state a prerequisite for recovering one's funds.  It would be a shame to lose that property in the process of thresholdising it.

KLL's stateful construction does not simply carry over to SHRINCS' stateless path. Consequently we've been working on both prepared and unprepared recovery, as well as the possibility of re-dealing signing material without changing the underlying public key.

These are substantially more difficult problems than routine stateful signing, and I wouldn't characterise them as solved. In particular, the ability to re-deal credentials shouldn't be conflated with the ability to revoke signing material that an adversary has previously obtained.

Another property of KLL that I'm hoping to build on is the ability to exclude trustees without changing the public key or having to move funds on-chain. Worried a device has been compromised? Want to change a member of a coalition? I'm exploring how far we can extend that functionality by re-dealing signing material amongst trustees (this is the "Rotatable" in CRABS - though I suppose if we don't pull it off we can retcon it to Recoverable).

## Relationship to FAEST and NAEST

I got some early feedback about how this might relate to the work being done by Localhost Research, particularly their recent [post on NAEST](https://delvingbitcoin.org/t/introducing-naest-watch-only-wallets-and-stealth-addresses-for-post-quantum-bitcoin/3139).

I think we're approaching somewhat different facets of the same problem: how much of the functionality we've come to take for granted in Bitcoin can we preserve while staying as conservative as possible.

FAEST's underlying proof system affords quite a bit of flexibility. Conversely, what makes the KLL approach so appealing to me is the possibility of recovering substantial off-chain functionality from a relatively inflexible signature verifier.

I'd be particularly interested in comparing notes with the Localhost team on their work on distributed key generation and threshold FAEST, as well as on the extent to which reusable addresses and credential rotation might be achievable in either family of schemes.

## Where things stand

I have a fairly extensive (read: sprawling) POC, encompassing an MPC backend, native SHRINCS signing and verification with libshrincs, coalition compilation, and the requisite lifecycle machinery. There's enough now to convince me that the concept is workable, though performance is a moving target.

The component bits and bobs are at various stages of implementation and validation. In particular, the composition of the dealerless provisioning protocol with the complete native signing and recovery lifecycle is in flux and may change; I'm working off of other implementations as a guide and am trying to be careful not to introduce new cryptographic hardness assumptions.

The eventual objective is a small, independently auditable library that implements this functionality against the existing SHRINCS specification.

I'd appreciate thoughts of anyone working on SHRINCS (which is everyone right now, I imagine :), and of anyone who has spent time with the KLL paper, on a few questions:

* Is there anything about the SHRINCS construction that makes the substitution of KLL's dealer with actively secure honest-majority MPC problematic?

* Is there anything about the proposed SHRINCS spec that might complicate coalition signing?

* Are there more elegant approaches to preserving the stateless recovery path in a distributed setting?

* Has anyone else been pursuing dealerless variants of KLL for SHRINCS specifically?

If nothing else, I'd like for us to establish what can and cannot be achieved with hash-based signatures before we make decisions about what Bitcoin needs to support at the consensus layer.

-------------------------

jonasnick | 2026-12-17 07:21:48 UTC | #2

Have you seen [Paul Gerhart's SHRINCS-MPC implementation](https://github.com/pGerhart/Shrincs-MPC)? I was quite surprised by the performance numbers. I think we may have been overly pessimistic about the practicality of general-purpose MPC in our paper.

-------------------------

arbedout | 2026-12-17 12:03:50 UTC | #3

Thanks for the link, Jonas! I hadn't seen it before. The results in the README.md in that repository are extremely encouraging, particularly for the stateless recovery path. The WAN performance and bandwidth figures in particular are quite impressive. 

I'm taking a radically different approach (with different goals, IIUC), but hopefully some of the techniques Gerhart has employed can carry over to the work I'm doing.

-------------------------

nazirk | 2026-12-17 17:37:40 UTC | #4

Thanks for the interesting writeup! I think our work on [PRAWNS](https://eprint.iacr.org/2026/2142) might also be relevant to CRABS. While KLL allocates separate sets of OTS keys to different coalitions, PRAWNS uses a context-aware threshold PRF to allow any authorized quorum to sign using the same set of OTS keys. This avoids the combinatorial blowup in the number of precomputed OTS keys, at the expense of requiring \(2t>n+f\) to prevent OTS reuse, where \(f\) is the maximum number of corrupt parties.

Regarding credential rotation, our threshold PRF relies on Shamir secret sharing, so standard resharing protocols allow us to change the committee or threshold without changing the underlying master PRF key, and consequently without changing the public key or the masked WOTS table.

Regarding the connection to NAEST, I think the two approaches recover different functionalities. KLL enables distributed signing under an existing public key, whereas NAEST enables the derivation of new public keys without access to the signing key. I don't immediately see how the KLL construction could be extended to support unhardened key derivation or stealth addresses, so I would be interested to hear more about your ideas on this.

-------------------------

arbedout | 2026-12-17 18:21:24 UTC | #5

Thanks nazirk! I think PRAWNS is very cool. I got a bit hung up on the quorum intersection requirement as I'm interested in exploring disjoint coalitions. I do wonder if there’s a middle ground between the two constructions in which OTS keys are shared amongst coalitions with large enough intersections instead of allocating separate keys to every coalition... I'm focused on MPC performance for now but will hopefully have a chance to revisit this.

Re: credential rotation, I think I follow from your explanation and the PRAWNS paper; I guess I was wondering if there's any way to prevent an adversary from accumulating a quorum of rotated shares from a previous epoch and eventually using them for signing. (Intuitively it seems not, since you can't compel a signer to "forget" a secret, but maybe I've missed something.)

And agreed re:  the different approaches and NAEST. I didn’t mean to suggest that KLL offers a path to unhardened key derivation or stealth addresses (at least if it does, then I don't see how). My interest was more narrowly in the extent to which we can change the makeup of a signing coalition over the lifetime of a single Bitcoin address, as in theory Bitcoin custodians shouldn't re-use addresses but in practice they seem determined to do so.

-------------------------

nazirk | 2026-12-17 19:01:16 UTC | #6

That is actually a very interesting idea! We could think of partitioning the authorized coalitions into groups such that any two coalitions within a group intersect in more than \(f\) parties, and allocate a common pool of OTS keys to each group. KLL and PRAWNS would then essentially represent two extremes of this approach. We would need to think a bit more carefully about how to adapt the context-aware PRF to support more general access structures.

You are totally right about credential rotation. Standard proactive resharing relies on secure erasure and a bound on the number of corruptions per epoch.

-------------------------

arbedout | 2026-12-24 15:38:14 UTC | #7

Update: I've had a clanker import the original Sigbash boolean AST logic into a web UI in order to explore what sort of KLL coalition signature combinations can be expressed. 

The UI is available here: https://www.sigbash.com/coalitions/ 

![2026-12-24-091130_648x537_scrot|603x500](upload://zslFevEhO97taw7h4LWFmgGSe2g.png)

As a steelman I tried to implement just a tinker toy set of coalition signatures without SHRINCS; after all, a coalition is just 'a set of signers'. In practice, I think trying to implement on Segwit, Taproot with MiniTapScript, and even Taproot+MuSig2 runs into two issues: combinatorial explosion (massive descriptors, script trees, many MuSig2 ceremonies, etc.) and near-total privacy loss. 

The combinatorial explosion issue is still a problem in the construction I've proposed, but at least it happens off-chain :slight_smile: Finding ways to limit the blowup is my focus for the next few weeks.

I suspect that this same boolean construction can be accomplished with a generalized threshold scheme (not quite FROST but something close - maybe @nkohen's proposed Arctic2?), as if you can nest threshold signatures then you can express most boolean logic (1-of-n is an OR, n-of-n is an AND, and the remaining operators should just be syntactic sugar).

-------------------------

