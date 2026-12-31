# Reducing the stateless SHRINCS signature size: constructions, trade-offs, and open research

Faycal | 2026-12-14 19:22:10 UTC | #1

Bitcoin rarely changes its cryptography. When it does, the choice must be judged not only by the security it provides, but also by the cost of using it. Every additional byte of witness data competes for scarce block space, and every signature adds to the computational work of validating the chain.

The [proposal for a cryptography upgrade](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) responds to recent concerns about the security of 256-bit elliptic curves and the longer-term threat of quantum computing with deliberately conservative cryptographic choices. That conservatism is understandable, but it raises a question worth contemplating: which costs are inherent to the security guarantees being sought, and which are consequences of the particular constructions chosen to provide them? The most desirable improvements would be Pareto ones: fewer bytes, without compromising security or increasing computational costs.

The proposal, briefly described, introduces an output type that commits to a tree of scripts, supporting post-quantum and elliptic-curve spending conditions, including hybrid signature combinations and the possibility of disabling elliptic-curve spending later.

At its core is SHRINCS, a hash-based signature scheme whose cryptographic security relies on SHA-256. It offers two paths: a stateful one, with signatures as small as 548 bytes, for signers that can reliably maintain state, and a stateless fallback with signatures of 5,777 bytes.

The stateless path follows the SLH-DSA algorithms specified in FIPS 205, using a nonstandard parameter set with a lifetime budget of 2^40 signatures. This choice allows the specification to draw on existing implementations and security analysis, although it acknowledges that known variants could yield signatures approximately 15% smaller. The economic implications are not negligible: one estimate in the proposal's discussion puts the cost of a stateless spend at roughly ten times that of today's key-path spend.

The stateless path therefore presents a particularly interesting optimization problem. How much of its 5,777-byte signature can be eliminated, and at what price?

To answer this question, we evaluated a range of changes against the draft in five studies, all reproducible from the [following public repository](https://github.com/FF-GardenFn/shrincs-plus-research). Two hold up at the draft's own costs: a rearrangement of the stateless layers that is smaller and lower on every measured cost, and a way for several inputs signed with the same key to share part of their signatures. Part 1 presents them, together with a question about future upgrades; Part 2 describes the challenge work that led to these studies.

## Part 1. Two changes, measured according to the draft's own costs

For the comparison to be meaningful, the two studies behind these changes work within the specification's own budget and computational model: 2^40 signatures per key, 16-byte hash values, and costs measured in SHA-256 compressions. Each study first reproduces the specification's published figures before evaluating the proposed changes.<sup>1</sup>

The accompanying reports, reproduction scripts and test signatures are available in the [`proposal/`](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal) directory of the research repository.

### 1.1. Mixed layers: 646 bytes smaller and lower across all measured costs.<sup>2</sup>

| | Bytes | Verify, average / maximum | Sign, average | Key generation |
|---|---:|---:|---:|---:|
| Draft | 5,777 | 1,577.6 / 2,792 | 1,707,229 | 292,351 |
| Mixed layers | 5,131 | 1,571 / 1,571 | 1,632,585 | 267,263 |

<sup>2</sup> The costs measured are average and maximum verification, mean and 99th-percentile signing, and key generation, counted in SHA-256 compressions; the design is lower than the draft on all five. Definitions and the full table: [section 1 of the repository's proposal page](https://github.com/FF-GardenFn/shrincs-plus-research/blob/6779a1825a6e96f4cb35b2540c5318064405ee48/proposal/README.md#1-mixed-layers).

The construction uses the fixed-sum one-time signature that the draft already employs on its stateful path: radix 32 in the three lower layers, radix 16 in the two upper ones, with nine FORS trees of height 14 and an 11-bit message filter.

The FORS reuse term comes out slightly above the draft's (130.34 against 130.24 bits). On the measured size and cost dimensions, this is a Pareto improvement. Whether it remains one when security is included is an open question: the construction departs from the FIPS 205 algorithm, and its complete security analysis remains outstanding.

### 1.2. A shared top certificate for inputs signed with one key.

If two stateless signatures under the same key agree on the top nine bits of the tree number, the top one-time signature and its nine siblings (704 bytes) are byte-identical.

A signer can arrange this by testing randomizers before signing: 512 trials on average per additional input, costing about 0.2% of one signature's work. Twenty inputs under one static backup key save 13,293 bytes, net of framing. Each signature remains an ordinary stateless signature; realizing the saving on-chain requires a grouped witness format.

The signing rule determines the security implications. The ordered group must be fixed before prefix selection, its capacity charged against the key's lifetime signing budget before the prefix becomes observable, and the signatures released atomically, subject to a group-size cap.

Under the study's security model, this rule preserves the reuse term. Without it, the term can fall below 128 bits: to 123.9 with groups of 20 if a host may add inputs after seeing the prefix.

The repository contains nine full-size test signatures produced by an independent implementation.<sup>3</sup>

### 1.3. A question about future upgrades.

The current signature encoding dedicates its entire indicator-byte space to the existing signature forms. Would it be worthwhile to define an explicit algorithm-versioning mechanism, an upgradeable leaf version, or a key type before deployment, so that future signature improvements can be introduced without unnecessarily repeating the migration process?

A complete response to this question is twofold: it must account for the philosophical, economic and ontological nature of Bitcoin, as well as its engineering constraints. The two are inseparable, because the mechanisms through which Bitcoin evolves must remain consistent with the properties that define it. This post focuses on the engineering side; the broader question will be treated in a topic of its own.

On the engineering side, the concern is that without an appropriate extension mechanism, introducing a subsequent signature scheme could require a new output type or additional consensus changes.

<sup>1</sup> Currently, both studies' security figures are those of a classical accounting. Neither study addresses a quantum attacker yet.

<sup>3</sup> These test signatures are accepted by the draft's reference code (revisions ab78e53 to b9464f9), and its signer reproduces them byte for byte.Footnote edited on December 11, 2026.


## Part 2. SHRINCS+ size challenge

I recently took part in the public SHRINCS+ signature-size challenge ([Layr-Labs/shrincs.golf](https://github.com/Layr-Labs/shrincs.golf)). The challenge uses the same lifetime budget of 2^40 signatures and requires a classical forgery bound of Q/2^127, with correctness, security and resource bounds proved in Lean 4 for the submitted RISC-V programs.

As of December 8, verified entries have reached 2,803 bytes. However, the challenge measures computational work in 64-byte blocks of an idealized oracle and permits a larger signing budget. Its signature sizes are therefore not directly comparable with those of the SHRINCS draft.

The challenge nevertheless provides a useful environment for investigating alternative constructions, encodings and authentication structures, some of which may inform the development of the actual proposal.

### 2.1. Combinatorial encoding through ranking

The principal idea is to interpret the WOTS+C layer digest as a single integer encoding both the layer label and the rank of a fixed-sum digit tuple, rather than restricting the encoding to a rectangular subset of the digit space.

The decoder uses exact combinatorial counting: it splits the digit sequence into two halves and reconstructs the corresponding fixed-sum tuple without enumerating every admissible combination. This allows more efficient use of the available encoding space.

Four entries incorporating this construction were accepted by the challenge's verifier, with signature sizes ranging from 2,852 to 2,844 bytes. Subsequent leading entries adopted and credited the decoder.

### 2.2. Independence from the few-time signature construction

An important property of the ranking decoder is that it is not tied to a particular few-time signature construction. In the challenge, for example, it has been used throughout with a forest of linked rounds in place of FORS.

The SHRINCS specification considers two smaller variants, SPHINCS+C and PORS+FP, but does not consider a forest of this kind. This raises the question of whether some of the constructions explored during the challenge remain advantageous under the draft's own computational constraints.

When we evaluated forest-based designs using the draft's signing and verification cost model, the ranked one-time signature was selected in each of the best configurations found, yielding projected signature sizes of approximately 3,300 to 3,600 bytes.

These figures establish a direction worth investigating, not a security result: the security of these constructions in the draft's setting remains unproven.

### 2.3. Further constructions and negative results

The repository also contains:

- A subtree-search technique developed during the challenge and first published in this repository. A search over unused subtrees makes two half-roots agree on a residue, allowing the signature to omit information that the verifier can reconstruct. A 2,831-byte construction was certified through our own local build, and a 2,822-byte construction is specified with partial proofs.
- Three structural approaches ruled out under their stated security and resource constraints, accompanied by reproduction scripts.
- A conditional lower bound for the design family investigated, together with the assumptions under which that bound holds.
- Earlier constructions, incomplete proofs, parameter studies and known issues.

The entries currently leading the challenge are the work of other participants. The material published here is research material and has not undergone an independent security audit.

### Closing remarks

I have made the research material publicly available, including both the approaches that worked and those that did not. My aim is for others to build upon the former without having to repeat the latter.

Anyone wishing to examine, correct, reuse or extend this work is welcome to do so, including the current participants in the challenge.

-------------------------

Faycal | 2026-12-10 19:41:37 UTC | #2

December 10, 2026 

Update: 3 results since the initial post.

**1. The shared-certificate test signatures pass the draft's reference code.** All nine are accepted by shrincs-bip at four revisions (ab78e53, the one the studies used, through b9464f9), every altered copy is rejected, and its signer reproduces the nine byte for byte. [Details](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/shared-certificate/reference-check)

**2. Mixed layers now has a working implementation.** Every signature is 5,131 bytes; verification costs 1,571 compressions on every valid signature (message plus context of at most 53 bytes); stateless key generation 267,263; the mean signing work of 20 signatures is within one standard error of the model's 1,632,585. With the draft's parameters, the same code produces the draft's signatures byte for byte. Two choices would need a sentence in a specification: the mixed key's seed material is derived from the caller's seed under its own label, so one seed never gives two suites shared one-time keys; and stateless signing can fail, with probability about 2^-140 over a key's lifetime. The test vectors include negative cases, one rejected only by the fixed-sum check, so a port that drops a check fails its tests. [Code and vectors](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/mixed-layers/impl)

**3. Bytes against signing work.** The [benchmark thread](https://delvingbitcoin.org/t/empirical-block-space-latency-benchmarks-for-post-quantum-signatures-under-bip-360-depth-1-p2mr-reproducible-offline-rust-cli/3446) made the point that a witness already pays for its own verification. Here is the stateless signature's size under three rules for verification, at each multiple of the draft's signing work, keeping the draft's reuse margin:

| Signing work | Draft's verification limits | A block of these payments checks no slower than P2TR | Each input's witness pays its verification |
|---|---:|---:|---:|
| 1x | 5,131 | 5,099 | 4,925 |
| 2x | 4,809 | 4,809 | 4,539 |
| 4x | 4,505 | 4,505 | 4,265 |

The middle column keeps a full block no slower to check than today's. The right column trades node time for bytes: without SHA-NI, a full block of its 1x design takes 2.8 times as long to check as a block of P2TR payments. Signing work binds throughout, through its 99th percentile. Allowing twice the draft's signing work means up to about 3.9 s per stateless signature instead of 1.9 s on a Pi Zero 2 W, and 15 s instead of 7.7 s on an RP2350, scaled from [kdmukai's measurements](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/119). [Tables and scripts](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/signing-frontier)

This is  still classical accounting, not yet  security proof. Issues and pull requests are welcome.

-------------------------

moonsettler | 2026-12-11 12:16:59 UTC | #3

I'm going to put it in here too: The stateless fallback block space cost should be cut in half the very least! 2^20 signature budget is enough for a thousand lifetimes for the vast majority of bitcoin users. It's not a super bad idea to keep a 2^40 option open, in case anyone needs it. People like to scream "Don't cook your own crypto!" But Bitcoin has very specific needs and resource constraints, schemes developed for the world wide web, don't necessarily make sense to adopt straight up. I think optimized structures for the 20 and 40 bits sig budgets make total sense.

Additionally decoupling the stateful and stateless components of SHRINCS will also help marginally reduce the size. The Script tree is a perfectly fine substitute to the stateful part given a simple WOTS+C primitive in script.

-------------------------

Faycal | 2026-12-11 15:21:12 UTC | #4

Thanks, that is measurable, so I ran it: the same searches as in the post, with the signature budget as a parameter, the draft's cost model, the same accounting of the reuse term, and every design held to "no worse than today's draft on every cost".


| Signatures per key | The draft's construction, re-tuned | Mixed layers |
|---|---|---|
| 2^20 | 4,001 B | 3,607 B |
| 2^25 | 4,401 B | 3,911 B |
| 2^30 | 5,057 B | 4,313 B |
| 2^35 | 5,345 B | 4,745 B |
| 2^40 | 5,777 B | 5,131 B |

So a 2^20 budget is worth a lot: 31% off with the draft's own algorithms, 38% with the mixed design, and 41% (3,397 B) if signing may cost twice as much. It does not reach half (2,888 B) in the families we search: even if verification only has to fit what the witness pays for and signing may take eight times as long (about 11 s on a Pi Zero 2 W), the smallest we find is 3,029 B, and at 2,888 B the reuse term tops out at about 120.7 bits. Other few-time schemes or shorter hash nodes are outside that search.

One thing to weigh with a small budget: it is a hard limit. A 2^20 key that signs 2^21 times is already below its target on this term (about 125 to 128 bits), and at 2^25 it is at 95 to 113. Every use of the key counts, including signatures that were never broadcast and those made from a restored backup, so the signer has to be sure of its count, which is a weaker form of the state the stateless path exists to avoid.

On decoupling the stateful and stateless parts I have no numbers yet.

Tables, parameters and scripts: \[signature budget\]( https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/signature-budget )

-------------------------

moonsettler | 2026-12-11 16:45:16 UTC | #5

[quote="Faycal, post:4, topic:3454"]
So a 2^20 budget is worth a lot: 31%
[/quote]

Hmm. I would have thought it would be closer to 50%. 40 something...

On keeping track of the number of signatures: In practice for the typical user this is a complete non-issue. The vast majority of bitcoin users won't sign a 100 times in their lives. And we are talking about a general context, where EC only spend with no address reuse is permitted and likely will be the widespread behavior unless new information emerges.

Some applications/protocols may feel the need to keep track of it, but I would suggest to opt for a 40 bit budget instead if you sign a lot and sign automated for the same address/keys.

What is the best case **without** the stateful super structure for 2^20 (~3.5K?) compared to 2^40 mixed with the current proposal (5,777)?

-------------------------

Faycal | 2026-12-11 23:26:22 UTC | #6

Regarding the "40 something" , it is present once signing may cost more. 

At 2^20 the mixed design is 38% smaller at the draft's signing cost (3,607 B), 41% at twice (3,397 B), 44% at four times (3,221 B) and
47% at eight times (3,077 B). The 31% was the draft's own construction re-tuned.

On your question: those figures already are the stateless construction on its own. In the draft's reference code the stateful part costs the stateless path one tag byte in the signature and
16 bytes in the public key (its root), nothing more. So a decoupled 2^20 key is about 3.4 to 3.6 KB, against 5,131 B for the mixed design at 2^40 and 5,777 B for the draft. Your \~3.5K is
right.

Your point that most people will never sign a hundred times argues for going below 2^20, so I ran that too (same search and costs, the draft's reuse margin):

| Signatures per key | Draft's signing cost | Twice the signing cost |
|----|----|----|
| 2^20 | 3,607 B | 3,397 B |
| 2^16 | 3,285 B | 3,125 B |
| 2^14 | 3,125 B | 3,029 B |
| 2^12 | 3,013 B | 2,901 B |
| 2^11 | 2,981 B | 2,885 B |

Half of today's size (2,888 B) is reached at about two thousand signatures per key, with twice the signing work; at the draft's signing cost it stops at 48%.

On counting I agree for a person, and the numbers support you: a small-budget key degrades slowly. The 2^11 design that signs 2^16 times is still at about 117 bits on this term. Offering a
small budget next to 2^40 would mean more than one parameter set in consensus: the same verification code with different constants.


Concerning your decoupling idea: if one stateless key is reused across all of a wallet's addresses, the budget counts the wallet's whole life. What number would you be comfortable 
with for a personal wallet: 2^12, 2^16, 2^20?


Tables and script:

https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/signature-budget/small-budgets

-------------------------

moonsettler | 2026-12-12 00:41:34 UTC | #7

[quote="Faycal, post:6, topic:3454"]
Concerning your decoupling idea: if one stateless key is reused across all of a wallet’s addresses, the budget counts the wallet’s whole life. What number would you be comfortable with for a personal wallet: 2^12, 2^16, 2^20?
[/quote]

I think 2^20 is still absolute overkill for the average user as a budget, but can't discount that an absurd number would be reassuring psychologically (and also makes counting signatures in typical usage like cold storage a non-issue).

On the other hand it feels kinda like just doing the same thing the authors did with the 40 bits. Ideally the wallet developers would pick parameters based on the intended UX and users would pick a wallet based on their expectations of it. While I'm personally hesitant to go below 2^20, maybe someone else would.

[quote="Faycal, post:6, topic:3454"]
The 2^11 design that signs 2^16 times is still at about 117 bits on this term.
[/quote]
Makes me feel even worse about the 40 bits budget choice. Gonna have to think some more about this.

-------------------------

conduition | 2026-12-13 16:14:06 UTC | #8

i will say that the SHRINCS working group was once heavily invested in the potential of rejigging the stateless path to ditch SLH-DSA and pursue smaller signatures, using novel FTS schemes like BGS-CC, BPORS+FP, or more recently, constructions inspired by submissions to the https://shrincspl.us/ competition. Jonas even managed to convince me of dropping SLH-DSA a month or two ago, and we started research for how to do it: https://github.com/SHRINCS/shrincs-bip/issues/74. 

But then we realized that none of the novel FTS constructions that admit these smaller signatures have robust security proofs. We were not interested in submitting a proposal for a scheme without a thorough, human-readable QROM security proof. Producing one would delay the proposal by at least 6 months, and would delay implementation even more so (because implementors could not pull in existing SLH-DSA code). 

I am still personally hoping to pursue a SHRINCS+ at some point, and potentially combine it with SNARK-based aggregation. However I expect this will be a multi-year endeavor and not something we can or should vibe code our way through and push out the door in a hurry.

-------------------------

Faycal | 2026-12-14 19:21:41 UTC | #9

@conduition Thank you for writing this up here.
That history is useful, and it agrees with the opening post, which presents these constructions as a direction worth investigating, with their security analysis still outstanding. They are offered for study, not for the BIP's timeline.

What your account adds is where the obstacle lies. The working group wanted the smaller stateless path and [started research on it](https://github.com/SHRINCS/shrincs-bip/issues/74), and it stopped for want of a proof and of time, not because the constructions failed on size or cost. That makes the proof the work to be done, and it is the part I am most interested in. Which part did the group find hardest to prove: the newer few-time constructions, or the fixed-sum chains, for which SPHINCS+C has a [published analysis](https://eprint.iacr.org/2022/778)? If someone is already working on it, I would like to know where.

One item in this topic does not wait on that proof. In the shared certificate each signature remains an ordinary stateless signature of the draft; what changes is how the signer chooses randomizers and how a grouped witness is encoded. Its open part is the reuse accounting for grouped signing, which I wrote up as [an extension of your closed form](https://github.com/conduition/sphincs-security-formula-note/pull/1).

Your timeline also gives the question of section 1.3 its weight. If a SHRINCS+ is to follow SHRINCS by several years, what in the output type would let it be added without a second migration: a leaf version, a key type, room in the indicator byte? That is the one part of a multi-year effort that has to be decided before deployment.

At any rate, I am looking to get an effort organized around the proof.

-------------------------

moonsettler | 2026-12-15 13:59:25 UTC | #10

A close-knit group worked on this proposal way too much. This is what worries me most. Not the security, but that this led to absolutely bonkers parameter selections and assumptions that are not in touch with reality.

Hope you understand that this is not personal, nor really against the general structure of the proposal, but i think we absolutely need to publicly second-guess every decision you made along the way now.

-------------------------

conduition | 2026-12-15 15:58:02 UTC | #11

@Faycal At the moment nobody that i know of is working on it, but i'm just one person. Our hope was to beg and plead with some grad students that they make a thesis project out of proving security of SPHINCS constructed with WOTS+C and a modern FTS scheme like BPORS+FP, or perhaps now, Bram's [layered ring signatures](https://github.com/bramcohen/layered-ring-hash-signatures/blob/f879f214997e0a8a33397d1c5a510745e28b4f25/paper/ring-fts.pdf), that would be very interesting. I would talk to @MikKud, he may know.

-------------------------

conduition | 2026-12-15 15:58:57 UTC | #12

[quote="moonsettler, post:10, topic:3454"]
A close-knit group worked on this proposal way too much. This is what worries me most. Not the security, but that this led to absolutely bonkers parameter selections and assumptions that are not in touch with reality.
[/quote]

@moonsettler You'd prefer the proposal be authored by a single person? Or by people who dislike each other? 

I had never met or even spoken to any of other the folks working on SHRINCS until spring 2026. I'd chatted briefly on signal with Ethan last year. I don't see how strangers collaborating to write a BIP is worthy of concern - almost every BIP has been written this way.

The params have been carefully selected to provide sufficient security for all known bitcoin use-cases. if you believe you can find better ones, we would all love to hear them - provided they can be justified.

-------------------------

moonsettler | 2026-12-15 16:31:18 UTC | #13

[quote="conduition, post:12, topic:3454"]
You’d prefer the proposal be authored by a single person? Or by people who dislike each other?
[/quote]

I would prefer if design choices and parameter selection came from a wider more public discussion. What I see now is scary as hell: canonizing a new signature scheme by dozens of implementations for demo purposes (but even activation software is out there) while people are killing each other over mostly irrelevant details like which tapleaf version this goes in?.

One day you had a really cool research project we could have used as reference, next day you had a de facto standard that already ossified. And I can't wrap my mind around this.

-------------------------

conduition | 2026-12-15 17:41:00 UTC | #14

We published the initial draft of the SHRINCS spec back in [august](https://groups.google.com/g/bitcoindev/c/HbVboXIFiG8), and jonas & mikhail proposed the first version [a year ago](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158)...

There has been plenty of time for people to pick it apart and give feedback, suggest changes, etc, on Delving, twitter, the mailing list, etc. Many of those discussions informed and changed our design plans. I agree it does feel like the ecosystem is changing rapidly. Sudden vague threats to core cryptography are probably the explanation. 

We obviously cannot control what code other people write - I personally take it as a compliment and a sign that folks are excited about building on SHRINCS.

-------------------------

MikKud | 2026-12-16 14:47:19 UTC | #15

Soo
Regarding the fancy stateless part for SHRINCS. I am not sure any one is working on that at this specific moment. Since the idea of investigating the fancier options came to out minds, the state of the art has moved several times. Initially this was just PORS+FP, and then multiple new construction have arrived (such as BPORS+FP, HG-WOTS based, BGS-CC, and I think something new). As @conduition mentioned we think that the SLH-DSA compatible path allows a smoother adoption at the moment. 

We also hope to get some interesting results from the shrincspl.us competition (although some optimizations from there might be too much :slight_smile:). The shrincspl.us competition does require to submit a security proof, but that one is in ROM directly. The submitted proof is also just a Lean code and we might want to understand the proof itself as well. Moreover, for a proper security analysis we want at least QROM, but even preferably a reduction to some specified set of properties. With the new schemes we have not identified any specific difficulty in obtaining those, the problem is rather that the work needs to be done. Maybe it is easy to construct such proof for the new schemes, maybe it is hard. Probably AI can generate smth, but I think it would still need to be carefully evaluated by humans.

-------------------------

Faycal | 2026-12-16 19:38:04 UTC | #16

@MikKud Hello, and thank you.

Your observation about how often the state of the art has changed is particularly interesting to me. I have been approaching a related problem from the opposite direction in my work on §1.2.

There, I kept the underlying construction fixed and changed the distribution of address selection. Each signature remains marginally uniform, and the expected reuse count is preserved, yet the joint distribution changes considerably. What initially surprised me was how little this affected the FORS reuse term at the draft's parameters.

I have since been investigating how much of that behaviour is attributable to the signing policy and how much is intrinsic to the structure of FORS. There appears to be a clean mathematical separation between the two. If $C(r)$ is the probability that a fresh target is covered after $r$ earlier signatures at its address, then moving from independent to grouped signing changes the expected coverage by a sum of nonnegative weights, which depend only on the signing policy, times the second differences $C(r+2)-2C(r+1)+C(r)$, which depend only on the few-time construction. The second difference has a direct meaning: the chance that two further signatures cover the target only together, minus the chance that each would have covered it alone. I am now exploring this across other few-time constructions. I will push what I have to the repository and post the link to the directory here.

That leads to my question. With the hypertree held fixed, what properties would you require of a replacement for FORS, including its digest sampling and address-selection procedure, for the surrounding reduction to carry over without a material loss in tightness?

As I said in the opening post, the philosophical side deserved a topic of its own, and [the migration topic](https://delvingbitcoin.org/t/3637) is a first attempt at it. I think its crux, seen from several perspectives, is this: how much cryptographic innovation can Bitcoin accommodate without requiring its users to repeatedly renegotiate the conditions under which they own their money?

At any rate, I am looking to organize a formal effort around this, with an academic lead and proper funding.

@conduition Thank you for the pointer.

-------------------------

Faycal | 2026-12-19 12:45:00 UTC | #17

As promised, here is the directory: [the note on second differences](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/shared-certificate/second-difference), and around it [a first attempt at one accounting for the few-time term](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/coverage-accounting): the property a proof would use when the signer or the scheme selects, the weights a routing policy contributes, and the coverage curves of FORS, PORS+FP, BPORS+FP, guarded sharing and the hash-chain variant, each priced under the same change of routing. The results page lists every statement with its status, and the program page lists what is not yet established. One command reruns every number.

@MikKud, let me know what you think when you have the time.

@conduition, have a look as well when you get a moment.

(I know you all love standalone repos. I love monorepos. ¯\\\_(ツ)\_/¯)

-------------------------

moonsettler | 2026-12-19 17:56:43 UTC | #18

[quote="conduition, post:14, topic:3454"]
There has been plenty of time for people to pick it apart and give feedback, suggest changes, etc
[/quote]

I think you also know that time was different from this time. Almost nobody had a serious motivation to dig into a research project that looked like a far far away thing that might go through a long evolution still.

And that all changed in a couple of days. And suddenly there is no time to provide feedback, because the spec is suddenly finalized and fast-tracked.

People ofc can still provide [feedback](https://delvingbitcoin.org/t/shrincs-sf-sl-key-review/3808/5), but I think we both know it will be ignored and SHRINCS will just go on like a juggernaut due to a misguided sense of urgency.

-------------------------

Faycal | 2026-12-30 20:17:00 UTC | #19

@MikKud, I read the ITSR study and the reprogramming note in your 23 December release. I compared them against the coverage pages I had pushed on the 19th, and corrected those pages on the 25th. They now cite the study and say where we overlap. Notably, your Section 3.4 and my statement 9 are the same fact in two games, and your Theorem 2 is sharper than my statement 10 in the randomizer term.

You ask whether the loss in $|\mathcal K|$ is inherent or an artifact of reprogramming. I claim it is an artifact, at every parameter set I have computed. For the game of your Definition 4 with quantum access, [the proofs page](https://github.com/FF-GardenFn/shrincs-plus-research/blob/497d30c7ec004aab43a741afcae91d0e02ea5be9/proposal/coverage-accounting/property/quantum/PROOFS.md) has a draft proof of

$$P\le(2q+1)^2\,\bigl(1+2q/\sqrt{|\mathcal K|}\bigr)^{2k}\,\frac{\mathbb E[R^k]}{t^k},$$

its equation (6), with $R$ binomial with $r$ trials and parameter $2^{-h}$, where the randomizer space enters as a factor and not as an added term. A recurrence over first matches, on [the page beside it](https://github.com/FF-GardenFn/shrincs-plus-research/blob/497d30c7ec004aab43a741afcae91d0e02ea5be9/proposal/coverage-accounting/property/quantum/DETAILS.md), then gives

$$P\le c\,(2q+1)^2\,\Gamma_k(r)\quad\text{for every }q,$$

with $c\le1.012$ at $h=45$, $k=10$, $t=2^{13}$, $r=2^{40}$, and $c\le1.85$, $1.09$ and $1.00012$ at SLH-DSA-128s, 128f and the four larger sets, with $r=2^{64}$ and a randomizer of the hash length.

The difference is largest at the standard's small sets. At SLH-DSA-128s, Theorem 3 gives $2^{-41}$ at $2^{20}$ queries and is below 1 only up to $2^{61.9}$ queries, as you note. This gives $2^{-90.9}$ there and stays below 1 up to $2^{65.4}$. If the two steps hold, the conjectured order $(q+1)^2\Gamma$ is reached within a factor of 8 at every set of the standard.

It is a draft and is not machine-checked. I would like your insight on equation (6), in sections 5 and 6 of the first page, and the recurrence, equations (10) to (13) of the second. What it does not give yet is a constant independent of the forest, or a matching lower bound.

-------------------------

