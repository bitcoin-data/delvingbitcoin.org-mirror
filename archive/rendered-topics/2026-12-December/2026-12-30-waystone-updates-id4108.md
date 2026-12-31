# Waystone Updates

MattCorallo | 2026-12-30 20:41:35 UTC | #1

We are adding the option to use standalone secp256k1 in Waystone and publishing BIPs which describe the full set of consensus changes required for it.

We previously proposed a new output type that both avoided relying on standalone secp256k1 while introducing more conservative cryptographic schemes. While there appears to be broad agreement about the latter, there remains disagreement over whether the current uncertainty about secp256k1 warrants avoiding it entirely.

A consensus change needs broad agreement, and an output type that requires a stronger scheme in every leaf would not have it. We would rather build on the existing agreement to make stronger cryptography available, strongly recommending its use in every leaf. 

We believe it is time for Bitcoin to adopt more conservative cryptography due to rising uncertainty about the security of secp256k1. Not by freezing coins or disallowing transactions, which would fundamentally undermine Bitcoin's value proposition, but by using stronger cryptography exclusively in the infrastructure we build going forward.

Not even a week after the [earlier discussion](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) on secp256k1's potential for weaknesses, there were claims of actual breakthroughs. While too recent to be certain, it seems plausible now that ECDLP algorithms in the subexponential $\mathcal{O}(L_n[1/2,c])$ complexity classes exist. This would be the first significant improvement beyond Pollard's rho's exponential class $\mathcal{O}(n^{1/2})$ since ECC was invented in 1985. If these had come outside of the recent flurry of AI-assisted cryptographic findings, and without warnings in the form of statements from security organizations and tech companies (which may or may not have been about a similar finding), this discovery would likely have been a huge shock.

There is no need to panic here. Known algorithms do not beat the 128-bit security level for secp256k1 and thus have no practical impact, and it is certainly possible that never changes. Even better attacks within the same $L_n[1/2,2]$ complexity classes are unlikely to be economically beneficial for an attacker, except possibly against high-value UTXOs. But this is pushing us into a shaky territory where we need to start caring about attacker incentives, rather than being able to rely on rock-solid computational hardness. Attacks only ever get better, and given the recent speed of discoveries we should not bet against the possibility that attacks on 256-bit EC eventually become practical.

Bitcoin users need long-term confidence in its cryptography. Like P2WSH and Taproot migrated away from RIPEMD160, it is important that Bitcoin continues to use the best cryptography as new infrastructure is built. While Waystone will no longer move away from secp256k1 entirely in its new output type, we continue to strongly recommend wallets adopt cryptography with a larger safety margin.

Three BIPs which describe the Waystone consensus changes can be found on GitHub: [Wayscript](https://github.com/BitcoinWaystone/bips/pull/1), [Waystone](https://github.com/BitcoinWaystone/bips/pull/2), and [Schnorr Signatures for secp521r1](https://github.com/BitcoinWaystone/bips/pull/3).

-------------------------

chris | 2026-12-30 20:49:59 UTC | #2

Bitcoin consensus, love to see it.

Waytogo 👏

-------------------------

zkchesterton | 2026-12-30 21:07:59 UTC | #3

Sincere thanks to the Waystone team for holding your nose and listening to what people wanted. I think looking back this debate and the side we landed on will mark a positive change in the philosophy for future capability-adding upgrades.

-------------------------

Specter1 | 2026-12-30 21:15:02 UTC | #4

Thanks to the entire Waystone team for their work.

I understand why you made this concession to move things forward and reach consensus. I just hope the community will put some pressure on wallet developers to keep standalone secp256k1 behind advanced settings rather than presenting it as an option to inexperienced users during wallet creation.

Hopefully, our fears never materialize.

Long live Bitcoin!

-------------------------

cbspears | 2026-12-30 21:15:43 UTC | #5

thank you for listening and doing this

-------------------------

darioAnongba | 2026-12-30 21:35:30 UTC | #6

cACK, thank you very much for the time spent debating, Happy new year everyone.

-------------------------

adam3us | 2026-12-30 21:54:48 UTC | #7

I still think a flag and recognizable address which does not include 256k1 would be a useful communication tool.

-------------------------

AdamISZ | 2026-12-30 22:32:27 UTC | #8

Obviously that's a cACK from me, too.

Thanks @MattCorallo I believe your summary there is good.

And thanks to everyone involved in taking this so seriously. Including all the Waystone proponents and the Hashstone proposers too.

[quote="adam3us, post:7, topic:4108, full:true"]
I still think a flag and recognizable address which does not include 256k1 would be a useful communication tool.
[/quote]

Wouldn't you say though, that for a scenario like: a corporate or institutional mandate for PQAI security requiring > 256 bit curve security, that the same kind of argument as is used with confidential transactions (or encrypted outputs generally) can be applied: an auditor can always be supplied with the necessary information to prove it. For self-custody, no need for such things (one can argue against it for privacy reasons, too, though that argument is less strong than it appears at first imo).

-------------------------

Franky | 2026-12-30 22:36:43 UTC | #9

:clap: :clap: :clap:

Excellent news.

There are many unknowns at present, and the threat of a potential break in cryptography is something we all want to be prepared for. Incorporating new ways for bitcoin outputs to be agile between algorithms in case of breaks in cryptography is a great new feature, and I'm glad to hear the proposal is being revised so that access to these agility mechanisms for outputs will not be gated contingent on the output moving off of secp256k1.

Encouraging users to add a larger safety margin is a sound engineering recommendation, and I support the authors to make the recommendation they think is best.

There's so much talent in the Waystone team, so I'm glad to hear effort will go to delivering a new feature rather than being mired in debate over the conditions under which these features can be accessed.

-------------------------

shinobi | 2026-12-31 00:51:08 UTC | #10

Thank you for listening to the feedback from everyone who voiced their concerns across the ecosystem.

I know there is still a lot of fundamental disagreement still, but moving forward with broader consensus will put us in a much better position to hold teams accountable to implement the new output type in a safe way that does not introduce new risks for users without their awareness and understanding.

-------------------------

Specter1 | 2026-12-30 22:42:15 UTC | #11

https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/

Given today's [joint statement from ODNI, ONCD, NSA, CISA and NIST](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/), which explicitly recommends an accelerated migration away from elliptic curves other than P-384 and P-521, does this additional guidance change anyone's assessment of the current Waystone proposal?

-------------------------

Franky | 2026-12-30 22:52:41 UTC | #12

[quote="Specter1, post:11, topic:4108"]
Given today’s [joint statement from ODNI, ONCD, NSA, CISA and NIST](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/?utm_source=chatgpt.com), which explicitly recommends an accelerated migration away from elliptic curves other than P-384 and P-521, does this additional guidance change anyone’s assessment of the current Waystone proposal?

[/quote]

No. This says "our assessment has not changed" and then "the US Government is providing the private sector with additional detailed guidance on the specific cryptographic algorithms used for securing sensitive information that should be prioritized for PQC migration in light of recent advancements by frontier SI labs." 

We all already assumed they were saying that P-256 was implied to be affected, so this is not new information. 

Even if today's announcement had said "we have ELEVATED our threat assessment" or announced a practical attack, this would not change my assessment. I do not support gating access to per-output cryptography agility mechanisms on the prerequisite that the output cannot be signed with secp256k1-only.

-------------------------

ramenbased | 2026-12-30 23:11:07 UTC | #13

[quote="shinobi, post:10, topic:4108"]
I know there is still a lot of fundamental disagreement still, but moving forward with broader consensus will put us in a much better position to hold teams accountable to implement the new output type in a safe way that not not introduce new risks for users without their awareness and understanding.

[/quote]

Im afraid people promising to write mean tweets about certain software implementations is not exactly the securiy guarantee im looking for in hard digital money. Thankfully, any AI which can threaten bitcoins security guarantee will also be able enough to produce secure software and schemes for custody, completly replacing the overconfident software developers at the margin going foward.

After what i think are two regrettable concessions, i hope the talent behind the original Waystone proposal is even more serious that this is but a first step in a new direction for bitcoin.

-------------------------

MattCorallo | 2026-12-30 23:31:26 UTC | #14

[quote="Specter1, post:11, topic:4108"]
Given today’s [joint statement from ODNI, ONCD, NSA, CISA and NIST](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/), which explicitly recommends an accelerated migration away from elliptic curves other than P-384 and P-521, does this additional guidance change anyone’s assessment of the current Waystone proposal?

[/quote]

I have personally always been operating under the assumption that 256-bit EC has been materially weakened. This statement just continues to add more to the mountain of evidence that that is the case. I continue to think that developing new wallets today which secure coins solely with 256-bit EC would be a significant mistake, but that is a different question from whether to include a 256k1-only option in P2MR today.

-------------------------

Specter1 | 2026-12-31 00:32:21 UTC | #15

[quote="MattCorallo, post:14, topic:4108"]
I have personally always been operating under the assumption that 256-bit EC has been materially weakened. This statement just continues to add more to the mountain of evidence that that is the case. I continue to think that developing new wallets today which secure coins solely with 256-bit EC would be a significant mistake, but that is a different question from whether to include a 256k1-only option in P2MR today.

[/quote]

I understand the distinction, but my main concern is the asymmetry of risk.

If things go wrong, those who advocated for retaining standalone secp256k1 won't necessarily be the ones dealing with the consequences or helping affected users recover their funds. In fact, many of them are considerably more technically informed than the average Bitcoin user and would likely be among the first to migrate their own funds, well before most users even realize there is a problem.

That's why I sincerely hope wallet developers will make standalone secp256k1 an explicit, advanced opt-in, sufficiently removed from the default user experience that only those who genuinely understand and deliberately accept the risks will choose it.

-------------------------

MattCorallo | 2026-12-31 01:21:14 UTC | #16

[quote="Specter1, post:15, topic:4108"]
That’s why I sincerely hope wallet developers will make standalone secp256k1 an explicit, advanced opt-in, sufficiently removed from the default user experience that only those who genuinely understand and deliberately accept the risks will choose it.

[/quote]

I have to imagine that, as we continue to learn more details of the claimed breakthroughs, wallets will be able to make a more fully informed decision. If, as seems to be heavily implied by the current disclosures and actions, the security level of 256-bit EC Is in the 80-90-bit range, I cannot imagine any remotely sensible wallet offering secp256k1-solo as an option at all.

-------------------------

Specter1 | 2026-12-31 01:35:39 UTC | #17

[quote="MattCorallo, post:16, topic:4108"]
I have to imagine that, as we continue to learn more details of the claimed breakthroughs, wallets will be able to make a more fully informed decision. If, as seems to be heavily implied by the current disclosures and actions, the security level of 256-bit EC Is in the 80-90-bit range, I cannot imagine any remotely sensible wallet offering secp256k1-solo as an option at all.

[/quote]

I'd love to believe there's nothing to worry about, but the recent announcements seem to suggest otherwise.

Perhaps the best-case scenario is that allowing standalone secp256k1 helps build consensus around Waystone, while enough additional information about the reported weaknesses emerges before deployment that wallet developers largely refrain from offering it.

-------------------------

ekzyis | 2026-12-31 03:35:59 UTC | #18

Thank you SO MUCH for all the work and for compromising for consensus again!!

Biggest ACK ever

-------------------------

optout | 2026-12-31 06:39:29 UTC | #19

Thanks for the bold work, and glad to see the reactions to the community feedback.

This update widens the choice for the cryptography used (any combination of the three primitives are possible); I'm glad to see this because this has the highest chance for a wide community consensus, and that's crucial at this point (even though personally I'd be for incentivizing moving away from secp256k1).

One lost aspect of the [original proposal](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) is that it's no longer possible for an address to reflect its cryptographic properties. In the original proposal the segwit version itself (visible from the address prefix) conveyed that the UTXO can be spent safely even with a broken secp256k1 curve. This is no longer the case, and could be addresses in some form.

-------------------------

optout | 2026-12-31 06:52:06 UTC | #20

I agree that in some use cases it would be helpful to be able to express in the address that it's safely spendable even in face of a broken secp256k1 curve. The original proposal had this, but it got sacrificed for more choice (to which I agree).

A simple but ugly solution would be to introduce an additional segwit version (3) with secp256k1 option dropped.

An alternative idea is to include a prefix byte in the address witness program, with a bit to voluntarily signal commitment to not use secp256k1 keys (enforced by consensus, possibly bits for the other two primitives as well).

-------------------------

deuteragenie | 2026-12-31 10:07:48 UTC | #21

Thank you so much for the update and taking into account the input from the community.

I think a BIP/BIPs containing wallet implementation recommendations would be good to have, based on the very useful suggestions that have been expressed in the previous weeks.

-------------------------

