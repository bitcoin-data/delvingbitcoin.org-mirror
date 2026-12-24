# Bitcoin's Cryptographic Future: Preserving Cypherpunk Principles in an Age of Uncertainty Preparing for threats without sacrificing privacy, sovereignty or independent verification

SatsScholar | 2026-12-23 18:25:06 UTC | #1

Hi all,

I've been a longtime lurker on Delving and have always been hesitant to post. But I thought maybe this was a good time to introduce myself and finally contribute something meaningful. I put together an article, so to speak, examining some of the technical and philosophical trade offs involved in upgrading Bitcoin's cryptography. I had originally posted it on X, but I had to fragment it into a thread. In doing so I felt that much of the flow and some of the larger ideas in the write up got lost in the thread format. So I thought, hey, maybe Delving might be a better place to preserve the original intent and maybe spark some meaningful discussions.

I'm mostly putting this out there as a discussion piece. Something to ponder over. Not necessarily to change anyone's mind or influence decisions or protocol direction. Nor is my intent to dismiss the threats these proposals seek to address, but rather to examine whether some of the proposed restrictions are necessary and what their unintended consequences might be.

I welcome technical criticism and corrections. They help me grow as a person and deepen my understanding of Bitcoin.

So, take a look. Rip it to shreds. I can take it.

Thanks in advance.

---

Over the past several days, I have participated in and witnessed numerous conversations surrounding the proposed changes to Bitcoin's cryptography. Those conversations have challenged some of my assumptions, reinforced others, and encouraged me to examine the competing proposals more closely.

After examining both Waystone and Hashstone, I find myself considerably more aligned with the latter.

Not because I think the current cryptography is invulnerable, and not because I dismiss the possibility of future breakthroughs. I am aligned with it because the way we prepare for those threats matters just as much as those threats themselves.

Waystone and Hashstone both try to give users ways to protect themselves. The difference is in how much choice they leave open. At the moment, Hashstone preserves the ability to keep using existing cryptography while adding new options. Waystone moves more aggressively toward a narrower set of assumptions and effectively drops standalone secp256k1 from its new rules. (at least at the time of this writing)

Neither proposal is activated, and neither forces existing holders to migrate. The philosophical difference still matters. Hashstone, as it stands, places more weight on individual choice and cryptographic optionality. That is the standard I think Bitcoin should continue to apply.

## **The Cypherpunk Foundation**

In 1993, Eric Hughes wrote in *A Cypherpunk’s Manifesto*:

“Privacy is the power to selectively reveal oneself to the world.”

The cypherpunk approach was to give people the tools to protect themselves rather than waiting for institutions to do it for them. It focused on reducing or eliminating the need to trust governments, corporations, or other intermediaries.

Bitcoin is one of the clearest practical results of that approach. Its rules are publicly verifiable, its software is open source, and no one needs permission to hold or transfer value on it.

## **Two Proposals, Two Philosophies**

At the time of this writing, Waystone proposes Pay-to-Merkle-Root (P2MR) outputs together with additional signature schemes: secp521r1 (NIST P-521) and the hash-based scheme SHRINCS. It allows hybrid arrangements that include Bitcoin’s existing secp256k1 curve, but standalone secp256k1 appears to be excluded from the new rules.

Hashstone introduces P2MR, SHRINCS verification, and support for secp521r1. Unlike Waystone, it preserves standalone secp256k1 within the new output type, leaving the selection and combination of cryptographic primitives to the user.

I do not consider Waystone anti-cypherpunk. Its developers are legitimately trying to protect Bitcoin against potentially powerful future adversaries, and their willingness to revise the original proposal (removing Tripwire) shows openness to feedback. The remaining difference is how much cryptographic choice each proposal leaves with the user.

## **The Impossibility of Certainty**

During one of the discussions, someone suggested that standalone secp256k1 should only be included in a new output type if we could be absolutely certain it would remain secure for the next 100 years.

No cryptographic primitive can meet that standard. We cannot make that guarantee about P-521, SHRINCS, or SHA-256. We cannot even guarantee what the world will look like in 100 years.

Digital security is an exercise in managing uncertainty, not eliminating it. A weakened primitive is not automatically a catastrophic failure, and an attack that requires enormous resources is different from one that can be performed cheaply and quickly.

Possibility is not probability.
Probability is not inevitability.
And fear is not evidence.

## **What's It Cost to Flip a Bit?**

In October 2025 I wrote a thread titled *Energy, Entropy, and the Discovery of Satoshis*. At the center of it was a simple question: what’s it cost to flip a bit?

In his 1961 paper, Rolf Landauer showed that erasing one bit of information has a minimum thermodynamic cost:  E = kB \* T \* ln(2).  At room temperature that is roughly 2.87e-21  joules per bit. The number is tiny, but it becomes relevant when the number of operations is enormous. And information is not divorced from physical reality.

Michael Saylor recently applied related constraints to the resources required to attack Bitcoin’s existing elliptic-curve cryptography. An algorithm’s existence does not mean a machine capable of running it at scale can be built. The ability to build such a machine does not mean running it would be economically rational. And the possibility of a future breakthrough does not mean one has already occurred.

These limits are not absolute. Landauer’s principle applies to irreversible erasure, and research on reversible computing shows that not every operation must pay that cost. None of this proves that future discoveries cannot reduce the difficulty of attacking the curve. It does mean there is a meaningful gap between a mathematical possibility and a practical attack.

## **Fear Should Never Lower the Burden of Proof**

The mathematical threat that sufficiently capable quantum computers pose to elliptic-curve cryptography is real. Advances in artificial intelligence may also accelerate other discoveries in ways that are hard to predict. As of this writing, however, there has been no publicly demonstrated practical break of Bitcoin’s secp256k1 cryptography.

The December 2026 joint announcement from OpenAI and Anthropic acknowledged some cryptographic findings while withholding important technical details. The companies also stated that their results did not present an immediate threat to the public. We are therefore discussing significant protocol changes in an environment of incomplete information, institutional concern, and market anxiety.

Market sentiment is not mathematical evidence, and institutional concern is not independent verification. Anxiety can justify more research, development, and review. It does not by itself establish the necessity of a consensus change.

Preparing is not the same as restricting. Developing and reviewing new cryptography takes time, and so does any later migration. That is a reason to start the work. It is not a reason to lower the standard for changing the rules or for removing existing options.

**Fear should never lower the burden of proof.**

## **The Question of Institutional Trust**

I have reservations about introducing an elliptic curve with NSA provenance while restricting standalone use of the curve Bitcoin has used since its inception. This is not an allegation that P-521 contains a backdoor. Recent research on the seeds used to generate several NIST curves deserves consideration, as does the extensive cryptanalysis those curves have received.

Waystone’s developers have offered legitimate engineering reasons for selecting P-521, including its larger classical security margin, standardization, and existing library support. Even so, P-521 remains elliptic-curve cryptography. It addresses concerns about the security margins of smaller curves; it does not independently solve the quantum-computing problem.

Bitcoin’s trust-minimization approach does not require rejecting cryptography simply because a government agency participated in its development. It does require that we evaluate it on independently verifiable technical grounds rather than institutional assurances. We do not need to prove that P-521 is compromised to ask whether its introduction must be bundled with the removal of standalone secp256k1.

I would rather see hash-based signatures introduced first, with additional elliptic curves evaluated on their own merits, implementation risks, and migration costs.

## **Voluntary Does Not Always Mean Equivalent**

One common response is that users who prefer standalone secp256k1 can simply continue using existing SegWit outputs. Technically that is true. Waystone does not prohibit older output types or prevent users from moving coins back to them.

Remaining on those outputs is not the same as adopting P2MR. P2MR offers benefits independent of post-quantum signatures. It retains Taproot's Merkle-based scripting capabilities while eliminating the exposed key-path public key. Users who remain on SegWit v0 forego those advanced scripting capabilities, while users who remain on Taproot retain the exposure of the output public key. Both may also miss future scripting improvements introduced through newer output types.

An upgrade can remain voluntary at the consensus level while still creating practical incentives for users, wallet developers, and institutions to migrate. That does not make it coercive. It does mean that calling it voluntary does not answer every concern about its longer-term effects.

I would rather see a design that lets people adopt improvements to Bitcoin’s scripting without prescribing which signature schemes they must use.

## **Protocol Primitives, Application Policies**

During another discussion someone asked whether the design of how people use Bitcoin should live at the protocol level or the application level. My view has long been that it should generally stay at the application level.

Application developers should work with the protocol rather than shape the protocol around their preferences. Consensus should provide the necessary cryptographic primitives and enforce the rules required for security, monetary integrity, and reliable operation. Applications can then decide how to use those primitives according to their users’ needs and risk tolerances.

One wallet might default to hybrid signatures. Another might discourage standalone secp256k1. A third might give advanced users more flexibility in constructing spending conditions. Those choices can coexist without requiring consensus changes.

The application layer is also where recommendations can be revised as new information appears. Consensus changes are harder to reverse and affect the whole network. Where a user’s choice does not materially compromise the broader system, there is little justification for elevating an application-level preference into a consensus-level restriction.

## **Privacy, Observability and Cryptographic Sovereignty**

*P2MR commits to spending conditions through a Merkle root. An observer looking at an unspent output does not see the full set of scripts or signature schemes that can spend it; when the output is spent, unused branches can remain concealed.*

Under a flexible implementation of P2MR, users with different cryptographic arrangements can share the same publicly visible output format. One person might use standalone secp256k1. Another might require both secp256k1 and SHRINCS. A third might rely only on hash-based signatures. Those differences need not be immediately apparent to an outside observer.

Waystone’s authors explicitly identify the ability to observe migration away from secp256k1 as a desirable property. Quantifying that migration could be useful when assessing exposure. It also has a cost. Restricting the signature options tied to an identifiable output type makes certain characteristics of its spending policy easier to infer. It does not reveal every condition, but it reduces some of the ambiguity a more flexible design could preserve.

Adoption of the new output type would not even reliably show that the funds are protected against quantum attacks, because Waystone still permits standalone P-521. A migration statistic is only as meaningful as the properties it actually measures.

There have been suggestions that another output type could accommodate users who prefer standalone secp256k1 inside a Merkle-based environment. That would fragment users into publicly distinguishable groups based on their cryptographic preferences and give observers additional information about those choices. A common output format that can accommodate the differences avoids that.

Bitcoin requires sufficient transparency to verify transaction validity, enforce consensus and preserve monetary integrity. It does not necessarily require every detail of an individual's security preferences to be publicly classifiable. **Public verifiability does not require maximum public observability.**

## **When Restriction Becomes a Security Risk**

Cryptographic optionality is not only a philosophical preference. Under the right conditions it can also improve practical readiness.

Consider a P2MR output with two independent spending conditions. The first requires a conventional secp256k1 signature. The second requires a SHRINCS signature. Under normal circumstances the owner uses the cheaper path. If a practical vulnerability in secp256k1 appeared, they could spend through the SHRINCS path without revealing the public key tied to the other branch.

This arrangement has some limitations. If an attacker already has the relevant public key and can reconstruct the vulnerable script, confidentiality does not help. Extended public keys, descriptors, key reuse, and existing wallet infrastructure can expose information that is not visible on-chain. Permitting either signature is also not the same as requiring both.

Those limitations do not mean the model has no use. If some users are discouraged from adopting P2MR because their preferred arrangements are unsupported, they may remain on older outputs that lack an independently secured alternative path. In a later emergency they would then have to compete for blockspace while spending through potentially vulnerable conditions.

A restriction intended to improve collective security can therefore reduce adoption of functionality that would otherwise provide useful protection. Consensus changes have to account for those second-order effects, not only the immediate technical properties of the proposal.

## **Bitcoin's Social Attack Surface**

**Bitcoin is designed to operate in an adversarial environment. We assume miners may behave dishonestly, that participants may try to manipulate information, and that powerful institutions may seek to undermine the system. The process through which its consensus rules evolve deserves the same assumption.**

If perceived threats and market reactions become sufficient grounds for accelerating consensus changes without independently verifiable justification, that process itself becomes an attack surface. An adversary would not need to break Bitcoin’s cryptography if they could influence the process that changes it. This is not a claim that the current threat has been fabricated or that the developers involved are acting maliciously. Panic and incomplete information are real, and they can lead people to decisions they would not otherwise make.

Bitcoin is not a corporation. It has no marketing department or central authority responsible for protecting its public image. Its reputation should come from its demonstrated security, monetary integrity, and resistance to institutional influence. It should not become a reason to modify the consensus rules. Public confidence can be damaged without any cryptographic primitive being compromised, and rumors or exaggerated threat assessments can shape perceptions without changing the underlying properties of the protocol.

If protecting Bitcoin’s brand becomes sufficient justification for consensus changes, manipulating that brand becomes a potential avenue of influence. Institutional interests in maintaining market confidence do not necessarily align with those of individuals running their own nodes and securing their own coins.

The development process should be as adversarially resilient as the cryptography. Bitcoin’s reputation should be derived from the integrity of its protocol, not the other way around.

## **The Difficult Question of Existing Spending Rights**

There is a separate debate about what should happen to existing Bitcoin if its cryptography becomes sufficiently compromised. Proposals that involve mandatory migration, signature expiration, or the potential freezing of vulnerable coins raise questions that go beyond implementation and into ownership itself.

If an attacker can produce proofs that are indistinguishable from those of the legitimate owner, simply preserving the existing rules may no longer be enough to preserve actual ownership. The economic consequences of widespread theft could also extend well beyond the directly affected coins. These are serious considerations.

Introducing additional cryptographic functionality and invalidating existing spending rights are still fundamentally different decisions. People hold Bitcoin under arrangements meant to last for years or decades. Some may be unable to migrate quickly. A migration strategy should seek to preserve legitimate ownership wherever it is technically possible.

Research into advance commitments, alternative migration mechanisms, and ways to distinguish original holders from later attackers deserves attention. The decision to give people new tools for securing their property should remain separate from the decision to invalidate the tools through which they currently exercise ownership of it.

The possibility of a future cryptographic failure should not become a blank check for predetermined deprecation.

## **Defending What Makes Bitcoin Worth Defending**

Bitcoin will face challenges its creator could not have fully anticipated. We cannot remove uncertainty. We can still decide what standard we apply when we respond to it.

The practical question is whether the evidence we have justifies the specific restrictions being proposed. Adding new tools is one decision. Requiring people to abandon existing ones, or making certain choices more visible on-chain, is another. The dual-path example shows how preserving optionality can improve readiness; restrictions that push users away from those tools can reduce it.

Bitcoin’s reputation should come from the integrity of its rules, not from attempts to protect its image. We should prepare for an uncertain future. We should not treat that uncertainty as a reason to lower the standard for changing the protocol.

Build tools, not mandates.

I'm excited to read what you guys think. Where you agree, where you disagree, where I might have gone completely off the rails, and where I may have gotten something technical incorrect.

Sats,

-------------------------

Danblitz | 2026-12-23 19:08:01 UTC | #2

[quote="SatsScholar, post:1, topic:3994"]
**Fear should never lower the burden of proof.**

[/quote]

There is no burden here, what an entitled attitude, no one has to demonstrate nothing to you, bitcoiners have no standing to demand anything from anyone. We have to orient ourselves in a low information and unpredictable environment. I can't even read your post, if you are so short sighted to think anyone has any burden to prove anything to you.

It all comes to this, is secp256k1 2^85 bits or lower, which means any serious AI lab can crack it because they already have the servers anyway. I personally think it is, reading between the lines, and it would be negligently criminal to include such insecure primitive.

Most users will default to it because is the cheapest and assume that the bitcoin devs are not fucking insane to include an insecure option, well turns out they are, with the old cop out, shove the responsibility onto the user and wash their hands. It easy to not take any decisions and give everyone everything.

-------------------------

SatsScholar | 2026-12-23 21:18:35 UTC | #3

I think you may be interpreting my use of burden of proof differently than I intended. I'm using "burden of proof" in its epistemological sense, not as a claim of personal entitlement. Nobody owes me anything, that's for sure. The burden of proof refers to the evidentiary justification for a claim. In this context, I'm questioning whether the available evidence sufficiently justifies changes to consensus. Do they or don't they? Basically, fear should not lower that evidentiary standard. Or should it? I'm not suggesting that anyone owes me a personal an explanation, nor that AI labs are obligated to disclose their findings to me or anyone else. I'm suggesting that we should have sufficient technical justification for changes to Bitcoin's consensus rules. At least, ideally. 

I actually agree with your concern about users gravitating toward the cheapest option and relying on the judgment of developers. That's a legitimate consideration. But perhaps we differ in how we evaluate the available evidence and what conclusions we can draw from it.  As for "reading between the lines", should we? Are we forced to? Should reading between the lines be sufficient justification for consensus changes? Maybe, maybe not? I don't dismiss the possibility of reduced security, but I also don't consider it an established fact. So how do we navigate this uncertainty, including the potential risks introduced by our response to it?

You mentioned that you personally believe secp256k1 has been reduced to 85-bit security or less, based on reading between the lines. I'm genuinely curious as to what specifically leads you to that conclusion, and why you believe existing computational resources would make such an attack practical.

And thanks!

-------------------------

Danblitz | 2026-12-23 22:06:09 UTC | #4

Well there are 2 cryptographers that made the argument of 85-bit security and it was sound, then there is another paper with a different attack vector on secp256k1, then Dario himself said that in 6 months to one year the other AI labs will find their result.

For me the $100 million attack made sense if one has to buy the servers didn't read it as energy costs, AI labs have millions of nvidia cards, don't see why they couldn't point their compute to a public key or worse to precomputation table and break all keys. Also, is now 85 bits but in 6 months maybe 80 with some novel math technique, the margin seems to thin.

For me all this proof and AI doesn't matter that much, we have to migrate for quantum anyway and there is plausibility and is enough, and what we have to lose? Don't see any advantages of keeping such a systemic risk, a minority of loud and nostalgic users lose their comfort encryption scheme? Not even this, they can use current addresses anyway. The gain seems so small. After hacks like Gold Card confidence in btc security is low anyway, we don't need in 6 months another round of "bitcoin has been hacked again" headlines.

-------------------------

