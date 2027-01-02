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

zkchesterton | 2026-12-31 12:54:57 UTC | #22

Something that I and a lot of people are curious about is what was it that finally tipped the table in the internal waystone group conversations behind the scene? Was it simply “so many people want this so we just need to do it even though we think it’s a bad choice” as this post seems to suggest in the greater context or was it that some of the opposing more first-principled arguments started to actually sway certain members?

-------------------------

conicalflask | 2026-12-31 13:22:12 UTC | #23

cAck, appreciate all involved on both sides of the discussion.

[quote="deuteragenie, post:21, topic:4108"]
I think a BIP/BIPs containing wallet implementation recommendations would be good to have, based on the very useful suggestions that have been expressed in the previous weeks.

[/quote]

Seconded.

One minor note, in BIP-Waystone:

> Moreover, there has also been a growing concern about advances in quantum computing. Cryptographically relevant quantum computers (CRQCs) would be able to break ECC entirely, no matter the curve size. It is unclear when, or even whether, CRQCs will become available. This proposal makes a post-quantum signature scheme available today, so that wallets can move to outputs that rely on it alone without waiting for another soft fork, should that become necessary. An ecosystem-wide migration to PQC is beyond the scope of this proposal.

SHRINCS is valuable for *any* general break of ECC, with CRQCs being only the most conceivable given current understanding for larger curves; it may be worth tweaking this wording very slightly to make clear that CRQCs are *one* example, so as to encourage inclusion of a SHRINCS path for people who aren't concerned about CRQCs.

-------------------------

jonathanbulkeley | 2026-12-31 13:17:01 UTC | #24

@AdamISZ 's auditor argument covers the institutional case well. What it doesn't cover is the protocol itself. If a later soft fork ever needs to treat outputs that can't be spent with 256k1 differently (for example in recovery or settlement rules after a break) consensus can only rely on what it enforces. That seems to me like a reason to prefer your consensus-enforced bit over a convention, even if few wallets set it at first. It would also give @adam3us the recognizable address he asked for, one that means the same thing to users and to consensus.

-------------------------

Phlebas | 2026-12-31 14:31:39 UTC | #25

A bit sad you had to water it down so much, but the essence and timetable are of course more important and those remain intact.

And as was said in the original proposal, Waystone, as the name implies, is in all likelihood only an interim step anyway.

-------------------------

optout | 2026-12-31 15:44:58 UTC | #26

Thinking about an option to signal the commitment of forgoing the choice of secp256k1 in Waystone/Wayscript, I came up with the following concept.

**Voluntary avoided-key-type marker in addresses**

Motivation: The script-tree construct of the proposed P2MR hides the spending scripts, which is great for privacy, efficiency and flexibility. However, with the flexibility of the updated proposal the new address type (segwit version) tells nothing specific about the key types that can be used in a given UTXO. In some scenarios it may be useful to be able to make decisions based on the possible spending key types before spending, based on the address only.

Some concrete use cases:

- An escrow address. The user can be sure before depositing that the escrow address is safe against an eventual secp256k1 attack.
- A return address for an escrow, locked for a long time. The service provider may require that the return address is "PQ-safe". 
- A service may require a "PQ-safe" withdrawal address.
- In the event of a soft fork disabling secp256k1, it is easy to detect UTXOs with the marker, for data gathering or disabling.
- An attacker able to break secp256k1 public keys can see that a certain UTXO can never be stolen with a secp256k1 private key, thus ignore them ;)

Proposed solution: Allow a UTXO to voluntarily commit to avoiding spending a certain signature type. Include an "avoided key types" bitfield byte in the new segwit version witness program. There is a bit for the three key types defined in Wayscript, and a '1' bit means that the given key type CAN NOT be used in the script, a consensus-enforced rule. The default value of 0 means there is no restriction (all key types may be used). When the corresponding bit is set for secp256k1 (e.g. value 1 or 128, depending on bit choice), it means that secp256k1 signature can't be used. The other bits can also be used, e.g. to signal that only SCHRINCS is to be used.

In another words, users have the key type choice deferred to spending time, but have the additional option to commit to a more restricted set in advance (at address creation). 

If easy human detection is desired, bit 7 could be used as the avoid-secp256k1 marker, resulting in a specific 2nd letter in the address: it will be "s" only when the bit is set (prefix "bc1zs"). The default 0 value can be made optional (decision based on the witness program length, 32 or 33).

Discussion. Cost. One extra byte in the witness program, that makes the addresses 1 character longer (63 from 62, unless 0 is used and omitted).

Multi-address wallets. Within an HD wallet (addresses derived from the same master key), it is possible to switch to restricted addresses later, without the need to create a new wallet. (Technically addresses with different avoided key types may be mixed within a wallet, though it's cleaner to support one per wallet.)    

Privacy: the default value 0 will have a large anonymity set. The secp256k1-forbidding value 1 may also have a large set, growing in case of a perceived threat of an attack.

Potential for misuse, forced usage. Restrictions imposed by service providers may be perceived by some users as choice-infringing, however, such restrictions would by not even close to freezing or confiscating coins, and can be easily satisfied (by migrating to a new address), and ultimately should be driven by the free market.

Alternative: The same effect could be achieved by an additional witness version (e.g. 3), that excludes the option for secp256k1 keys. However, this would be less flexible and more complex/clunky.

-------------------------

light | 2026-12-31 16:04:14 UTC | #27

Hi @MattCorallo , for the avoidance of doubt: should people interpret the inclusion of bare secp256k1 as a political move rather than a technical move i.e. done to satisfy desires of some community members, rather than as a re-evaluation of the risk of using bare secp256k1? And relatedly, does the inclusion of bare secp256k1 imply a change in the perceived urgency of the Waystone WG's work regarding making stronger crypto available to bitcoin users on an unusually compressed timeline? I have seen some people interpreting this update as "the crypto weakness is not as bad as we initially feared" and thus there is no need for an urgent soft fork (ftr I don't share in this interpretation) so it would be helpful to understand where the WG now stands on this to clarify expectations regarding the pace of work going forward.

-------------------------

btchodler | 2026-12-31 16:08:07 UTC | #28

I prefer the hybrid signatures with the bitmap over the simple CHECKSIG(ADD) overload from hashstone.
One thing that I think would be useful is the option to use a hash instead of an amalgamation of pubkeys in the spending script. A bit could be used to indicate it's a hash. I proposed having a hash option in hashstone by further overloading the op codes, but the hybrid keys make it a lot simpler and more efficient.

It could be used to save bytes on large keys in a multisig, especially something like shrincs+P-521. It would save a decent amount of bytes in a 2-of-3 'triple bag' multisig.

And it would also allow constructing multisig addresses in a way that doesn't reveal ECC pubkeys to another party. I mostly have the multi-vendor multisig setup in mind. Currently the host manages xpubs in a multisig. You could reduce the trust to one HWW by implementing some encrypted channel between different HWWs using their trusted displays, having one HWW gather all xpubs and then share only the addresses with the host. But it would be so much simpler with only needing pubkey hashes to compute an address.

-------------------------

Jkk | 2026-12-31 16:50:22 UTC | #29

[quote="light, post:27, topic:4108"]
“the crypto weakness is not as bad as we initially feared”

[/quote]

I actually interpreted as the crypto weakness is worse that we feared and we have to make a political compromise to get consens.

I didn't understood the technical arguments for secp256k1, except that some people really want it. Their solution of protecting uninformed users with strongly worded tweets to wallet devs won't work.

The resistance to change of btc cuts both ways when you need to react.

-------------------------

MattCorallo | 2026-12-31 16:49:28 UTC | #30

[quote="light, post:27, topic:4108"]
does the inclusion of bare secp256k1 imply a change in the perceived urgency of the Waystone WG’s work regarding making stronger crypto available to bitcoin users on an unusually compressed timeline?

[/quote]

It does not. I do not believe any opinions have changed on the urgency of moving bitcoin away from secp256k1. The new NSA/NIST/CISA/etc statement only reemphasized what was obvious from the statements and actions of “those in the know”.

-------------------------

MattCorallo | 2026-12-31 16:52:17 UTC | #31

[quote="zkchesterton, post:22, topic:4108"]
Was it simply “so many people want this so we just need to do it even though we think it’s a bad choice” as this post seems to suggest in the greater context or was it that some of the opposing more first-principled arguments started to actually sway certain members?

[/quote]

I believe the arguments for and against a bare secp256k1 were pretty hashed out over the past two weeks. Most of them boil down to fundamental disagreements on the nature of systemic risk to Bitcoin from a large scale theft of active and “properly secured” funds (or other systemic breakdowns) resulting in loss of confidence in Bitcoin. I do not believe many opinions have shifted on that matter as it’s a fundamental philosophical question as to how you view bitcoin (which, of course, people involved in the conversation formed their views on over fifteen years) rather than something that can you can convince someone of otherwise in a few days of arguing.

-------------------------

rgrant | 2026-12-31 17:43:12 UTC | #32

[quote="light, post:27, topic:4108"]
a political move rather than a technical move

[/quote]

[In the opinion of myself and others](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/299), the scope creep to add a surveillance goal to Waystone's address format was the political move, and Waystone authors retreated from it.

-------------------------

in3rsha | 2026-12-31 18:55:19 UTC | #33

Happy to see broad consensus for this upgrade.

From a wallet implementation perspective, is there likely to be a *default* script tree structure? Something like:

```
leaf 1 = p-521
leaf 2 = shrincs
```

I imagine having a default will be useful for those who just want a simple migration to the "post-quantum address type" to only have to backup their seed and wallet type without having to worry about descriptors.

So if you import your seed in to a new wallet later on (and don't specify a descriptor or any other settings), the wallet will use the default script tree structure.

It would also give wallets a simple target for implementing the bare minimum to be able to offer P2MR to users quickly.

Also, for the more advanced options (e.g. including a standalone secp256k1 leaf, a secp256k1+p521 leaf, etc.), it seems like you could arrange the leaves in a few different ways. Will there be a defined set of standard script tree structures for the most common advanced options to help improve compatibility between wallets?

-------------------------

MattCorallo | 2026-12-31 19:04:52 UTC | #34

[quote="in3rsha, post:33, topic:4108"]
From a wallet implementation perspective, is there likely to be a *default* script tree structure?

[/quote]

There’s still things left to write but I cannot imagine the “recommended default” being anything other than a 521r1 leaf and a SHRINCS leaf. Maybe some wallets skip the SHRINCS leaf to save 8 vbytes but that seems excessive.

[quote="in3rsha, post:33, topic:4108"]
Also, for the more advanced options (e.g. including a standalone secp256k1 leaf, a secp256k1+p521 leaf, etc.), it seems like you could arrange the leaves in a few different ways. Will there be a defined set of standard script tree structures for the most common advanced options to help improve compatibility between wallets?

[/quote]

Specs for descriptors are the appropriate place for this, and I believe there is work to create them ongoing.

-------------------------

Jkk | 2026-12-31 19:26:09 UTC | #35

[quote="MattCorallo, post:34, topic:4108"]
I cannot imagine the “recommended default” being anything other than a 521r1 leaf and a SHRINCS leaf.

[/quote]

I can imagine, secp256k1 ending up the default since is the cheapest. The logic is being that if is not secure why include it as an option. That will be a hard argument to answer to someone who doesn't understand cryptography, if is doesn't work why even have it.

-------------------------

MattCorallo | 2026-12-31 19:26:05 UTC | #36

[quote="Jkk, post:35, topic:4108"]
The logic is being that if is not secure why even include it.

[/quote]

I hope that anyone paying even the slightest bit of attention over the past few weeks doesn’t think that. It’s of course possible that we learn more and the attacks only apply to 256r1 and not 256k1 and people thus feel comfortable using 256k1-solo, but I’m very skeptical that that is likely.

-------------------------

Jkk | 2026-12-31 19:29:16 UTC | #37

[quote="MattCorallo, post:36, topic:4108"]
I hope that anyone paying even the slightest bit of attention over the past few weeks doesn’t think that.

[/quote]

I'm talking about people who doesn't even know what a public key and private key is, for them btc is what the wallet shows, who won't even know that there was a debate.

-------------------------

MattCorallo | 2026-12-31 19:55:43 UTC | #38

[quote="Jkk, post:37, topic:4108"]
I’m talking about people who doesn’t even know what a public key and private key is, for them btc is what the wallet shows, who won’t even know that there was a debate.

[/quote]

Right, with the current proposal it’s all the more important that wallets use sensible defaults (ie not 256k1-solo) without clearly communicating risk and tradeoffs to their users. I expect most of the wallets that try a 256k1-only leaf approach or a public key hiding approach to spend quite some effort on communication and UX to reduce the risk of misunderstanding or mistakes.

-------------------------

conicalflask | 2026-12-31 20:23:46 UTC | #39

A wallet catering to such a user ought to be conservative, and pick a construction which is least likely to end up with a bunch of angry people with lost Bitcoin. It's simply not true that wallets optimize for fees, or that users pick wallets according to fee rates. I've yet to see a wallet which doesn't overpay fees, and the ones which come the closest are *not* the ones your average Joe is using.

There's an understandable UX argument for overpaying by default, in that Bob and Alice don't know, or want to have to know, about RBF, mind. But as someone who has to bid against Bob and Alice I'd prefer wallets educate them.

-------------------------

Jkk | 2026-12-31 20:26:48 UTC | #40

Your expectations will fall short. Wallets are not in the business of educating users, why would they.  The community dumped that responsibility on them unfairly.
Casual users will see this this wallet has cheaper fees and competition will make wallets well, compete. They may at best do a token effort but no wallet will want losing users over educating users.

[quote="conicalflask, post:39, topic:4108"]
A wallet catering to such a user ought to be conservative, and pick a construction which is least likely to end up with a bunch of angry people with lost Bitcoin

[/quote]

Wallets can always point to the bitcoin devs, as long as it is in the protocol is fair game. Is their fault for including unsafe primitives.

-------------------------

conicalflask | 2026-12-31 20:27:26 UTC | #41

[quote="Jkk, post:40, topic:4108"]
Wallets can always point to the bitcoin devs, as long as it is in the protocol is fair game. Is their fault for including unsafe primitives.

[/quote]

And Bitcoin devs can point at the recommendations they made; formal recommendations are hopefully on the way. There are a million things you *could* do within the bounds of the protocol which you absolutely should not do as a wallet developer catering to the average user.

-------------------------

Jkk | 2026-12-31 20:31:40 UTC | #42

I'm sorry but btc doesn't have "formality" there's no authority to recommend something. There's no millions of things, the protocol is pretty simple. Wallets fucked up with the entropy but that's not a protocol issue.

-------------------------

AntoineP | 2026-12-31 20:33:56 UTC | #43

[quote="MattCorallo, post:34, topic:4108"]
There’s still things left to write but I cannot imagine the “recommended default” being anything other than a 521r1 leaf and a SHRINCS leaf. Maybe some wallets skip the SHRINCS leaf to save 8 vbytes but that seems excessive.
[/quote]

I can see two downsides to this, and i don't have a great solution to offer:
- Presumably the SHRINCS leaf would contain a static public key, otherwise most users simply wouldn't be able to adopt it anytime soon. Matt and i (and others) discussed this before, but this would leave an obvious footprint making it able to correlate spends: the same sibling leaf hash for each spend from the 521 leaf, even if 521 public keys are never reused. That can be "fixed" by having the SHRINCS leaf one level down, next to an unspendable leaf a wallet would update on each new address generation. But :face_vomiting:.
- More importantly, i am not sure this achieves anything of value. Since we dropped the narrow-disabling expectation / Tripwire, having a SHRINCS leaf does not make your coins PQ as long as you still have a standalone 521 spending path in there. (Unless you start treating public keys as secrets, but as the name implies that's a non-starter.) Therefore a reasonable protection against an EC break will require a further migration anyways (to a P2MR with only SHRINCS spending paths), so you might as well just add the SHRINCS leaf then and not get the privacy / vbyte hit before then.

-------------------------

conicalflask | 2026-12-31 20:57:58 UTC | #44

[quote="Jkk, post:42, topic:4108"]
I’m sorry but btc doesn’t have “formality”

[/quote]

Of course there is. A simple example is [standard](https://github.com/bitcoin/bips/blob/242abfcffd4c15bba17513ef707931063954bebb/bip-0044.mediawiki) [derivation](https://github.com/bitcoin/bips/blob/242abfcffd4c15bba17513ef707931063954bebb/bip-0084.mediawiki) [paths](https://github.com/bitcoin/bips/blob/242abfcffd4c15bba17513ef707931063954bebb/bip-0086.mediawiki).

[quote="Jkk, post:42, topic:4108"]
there’s no authority to recommend something.

[/quote]

There's no authority to *force* somebody to do something. There *is* advisory authority achieved by consensus around best practices. When users discover their wallet has quietly used a non-standard derivation path, people rightly blame the wallet developer.

If you believe no advisory authority exists, which is a perfectly fine position to hold, then wallet developers 'pointing at Bitcoin devs' seems contradictory.

-------------------------

Jkk | 2026-12-31 20:45:07 UTC | #45

I might be wrong that the fees matter when it comes to picking a wallet, but I think it depends, on how big the difference, double or triple, then the fees yeah will matter. No wallet will be incentivized.

[quote="conicalflask, post:44, topic:4108"]
authority achieved by consensus around best practices

[/quote]

As we saw even in the face of systemic risk btc can hardly achieve consensus, and then you talk about consensus around best practices.

Wallets can't always point at the protocol. Devs can say, recommendation, but then a recommendation is just a recommendation, is now law. Also what recommendation, whos, a post on some forum?

Anyway won't really matter, is not about who wins the argument, people will move on from btc with a bitter taste, confidence will be lost.

-------------------------

andrewtoth | 2026-12-31 20:59:49 UTC | #46

Thank you all for your work on this proposal.

I think a reasonable wallet default would be a P-521 leaf and a triple bag leaf. I've [drafted a BIP for this](https://github.com/mit-dci/P2MR-Wallet-Proposals/pull/13) inspired by BIP 86, although it depends on several other BIPs still in flight.

The idea is to use P-521 as long as it is safe, with a fallback spend that allows migration to a wallet construction with only secure spending paths, without revealing the default P-521 public key.

Using unhardened derivation for both ECC keys in the fallback would make the fallback leaf unique per address, even though a static SHRINCS key is shared across the account.

However, I don't think we can safely recommend treating the default spending path's public key as public going forward, even with P-521.

-------------------------

Jkk | 2026-12-31 21:02:53 UTC | #47

Can't a fork disable all spending paths except SHRINCS of existing P2MRs along with a block size increase in case of EC break? Can we get a softfork with an optional tripwire on P2MRs? The main argument for 256k1 was optionality after all.

-------------------------

MattCorallo | 2026-12-31 21:07:15 UTC | #48

[quote="AntoineP, post:43, topic:4108"]
* Presumably the SHRINCS leaf would contain a static public key, otherwise most users simply wouldn’t be able to adopt it anytime soon. Matt and i (and others) discussed this before, but this would leave an obvious footprint making it able to correlate spends: the same sibling leaf hash for each spend from the 521 leaf, even if 521 public keys are never reused. That can be “fixed” by having the SHRINCS leaf one level down, next to an unspendable leaf a wallet would update on each new address generation. But :face_vomiting:.

[/quote]

Oops, indeed, the appropriate solution would be a 521r1 leaf and a 521r1+SHRINCS hybrid leaf, providing privacy and also the option to be more aggressive with SHRINCS signing (ie do stateful signatures) by using the 521r1 signature as “at least not totally broken”, depending on the situation. Note that the 521r1 pubkeys would need to be different to avoid revealing the corresponding leaf when spending the SHRINCS leaf.

[quote="AntoineP, post:43, topic:4108"]
* More importantly, i am not sure this achieves anything of value. Since we dropped the narrow-disabling expectation / Tripwire, having a SHRINCS leaf does not make your coins PQ as long as you still have a standalone 521 spending path in there. (Unless you start treating public keys as secrets, but as the name implies that’s a non-starter.) Therefore a reasonable protection against an EC break will require a further migration anyways (to a P2MR with only SHRINCS spending paths), so you might as well just add the SHRINCS leaf then and not get the privacy / vbyte hit before then.

[/quote]

Its true, there is limited value in any SHRINCS-fallback (or, indeed, any better-security-fallback) option. But that doesn’t mean there is zero value. Given the cost is only 8 vbytes/input it’s quite limited, and having the ability to spend with SHRINCS for wallets that, by some luck, haven’t revealed their pubkey might take some pressure off a sudden further migration.

-------------------------

MattCorallo | 2026-12-31 21:10:28 UTC | #49

[quote="andrewtoth, post:46, topic:4108"]
However, I don’t think we can safely recommend treating the default spending path’s public key as public going forward, even with P-521.

[/quote]

Sadly there’s simply no world in which this is realistic with the ways people do, and want to, use Bitcoin today. I understand the desire to reach for it - it feels like it gives us the best of both worlds - cheaper transactions with 521r1 for now, and safety in the future should that ever go wrong. But just because an ideal solution appears to exist doesn’t mean that it can practically be adopted by a large portion of the community, and in that case we cannot design for the future assuming it. None of this means that no one can use such a model, certainly some wallets will and some will succeed at it, but we should never assume that it provides security in and of itself, only defense in depth for a minority of users.

-------------------------

mounirrquiba | 2027-01-01 17:12:34 UTC | #50

> the appropriate solution would be a 521r1 leaf and a 521r1+SHRINCS hybrid leaf […] Note that the 521r1 pubkeys would need to be different

This output can be tried today, in a branch of Bitcoin Core that follows the three drafts: a test (`test/functional/feature_waystone.py`) pays it twice on regtest, then spends it once by each leaf, with two different 521r1 keys, and neither spend shows the key of the other leaf. Checking a SHRINCS signature is proved by machine, in C and in Rust, in the portable code (the node uses faster instructions of the processor when there are some, and that code is tested); the new secp521r1 format passes all the vectors of its draft, and its proof is still to be done. The branch, the proofs, and 365 test spends that anyone can use without my code, are here: https://delvingbitcoin.org/t/how-can-bitcoin-add-new-signatures-without-splitting-the-chain-shrincs-and-p-521-verification-proved-in-c-and-in-rust/4187

-------------------------

jeanpablojp | 2027-01-01 21:41:58 UTC | #51

[quote="MattCorallo, post:34, topic:4108"]
Specs for descriptors are the appropriate place for this, and I believe there is work to create them ongoing.
[/quote]

I've written a draft for this: [mr() descriptors for Waystone](https://github.com/jeanpablojp/bips/blob/85a8613ce1ea8a600715a4ee9f029c5dab04f7b3/bip-mr-waystone.mediawiki). It takes a BIP 386 script tree and adds `secp521r1()`, `shrincs()` and `hybrid()` key expressions for the keys in Wayscript.

I posted [a draft of mr() for BIP 360](https://groups.google.com/g/bitcoindev/c/4SIcEyQyOAM) to the mailing list last month. It left post-quantum keys for later, and my plan was to extend it once a scheme was specified. But Waystone is meant to replace BIP 360, so extending that draft doesn't make sense.

Is someone else already writing descriptors for Waystone?

-------------------------

mounirrquiba | 2027-01-01 22:51:25 UTC | #52

Your draft fits my branch: same type bytes, same key sizes, same leaf version. Your first example is the output that test/functional/feature_waystone.py already spends by each leaf.

It still needed test vectors and a reference implementation, so here they are: https://github.com/jeanpablojp/bips/pull/1

-------------------------

