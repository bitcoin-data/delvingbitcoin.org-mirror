# What survives an elliptic-curve break? Ownership, recovery, and migration of existing coins

Faycal | 2026-12-13 15:24:41 UTC | #1

## Part 0. What this topic is for

In [the first topic](https://delvingbitcoin.org/t/3454) I wrote that the mechanisms through which Bitcoin evolves must remain consistent with the properties that define it, and that this broader question would be treated in a topic of its own. This is that topic, and it takes the question where it is hardest: the coins that already exist, and what becomes of them if elliptic-curve signatures can no longer be trusted. The choice of a new signature scheme decides how a coin is protected once it has moved. It does not decide what happens to a coin that has not, and I take the question up now because I believe the migration of existing coins is the one the Bitcoin community has to settle first.

The question can be taken up without knowing what the threat is, and it has to be, because what we know about the threat is little. In the first days of December the US government told everyone to move to post-quantum cryptography ([the advisory the design proposal links](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)), and on December 5 Anthropic and OpenAI [stated](https://www.anthropic.com/news/joint-statement-cryptography) that they had "separately found weaknesses in some of the cryptography that protects the internet". The statement names no algorithm, no key size and no cost of attack; as [conduition put it](https://delvingbitcoin.org/t/3197/5), we do not know by how much elliptic curves are weakened or what resources are required. Rather than guess, this topic assumes only what [the design proposal](https://delvingbitcoin.org/t/3338/1) prepares for: that someone, some day, by some means, can compute a private key from a public key. Nothing that follows depends on how the key is computed.

Under that assumption a signature can no longer establish who is entitled to spend a coin, since the person presenting it may have computed the key and never held it. The question then becomes what the holder can still prove that such a person cannot. The migration is usually discussed as a single problem, namely what to do with the coins that do not move in time, and the argument of this topic is that it is several, because what can still be proved is not the same for every holder. A holder whose public key has never appeared on chain still holds a secret, because the chain shows only a hash of that key. A holder with a seed holds another, because a key does not reveal the seed it was derived from. A holder with nothing but a key that is already public holds nothing that an attacker could not also produce.

Sorting holders by the evidence that survives a break therefore does two things. It shows which cases already have mechanisms, most of them proposed by others on this forum, and it isolates the one case in which no verifier can tell an owner from a thief. For that case we argue for something between a freeze and inaction: a bound on how much can be lost irreversibly in any period. The bound, like everything else in the topic, is held to one constraint, that the passage of time must never, by itself, transfer ownership.

In summary, the topic contributes five things.

- An evidence-based framework for classifying legacy recovery: existing outputs sorted by what their holders can still prove once a signature no longer identifies an owner (Part 1).
- A proposed rate-limited alternative for outputs without independently distinguishing evidence, which bounds the loss in any period and leaves the remainder under its original authority (Part 1).
- A structured review of 72 forum topics and approximately 816 posts as they stood on December 12, in which every mechanism is credited and linked to its author's post (Part 2).
- An offline migration mechanism using independently authorized payments, for owners who can sign in advance and may be absent afterwards (Part 2).
- A reproducible blockchain census at block 978,959, which confirms the previous exposure measurements (35.7% of unspent value) and extends them: 86.9% of the value exposed by reuse was received after its key or script was already public (Part 3).

Not every reader will accept the argument, and the last three of these do not depend on it. Each part ends on the questions it leaves open. Part 1 follows below; [Part 2](https://delvingbitcoin.org/t/3637/2) and [Part 3](https://delvingbitcoin.org/t/3637/3) are the two replies to this post.

The material behind every part, including the scan, its tables and the studies, is in [a public repository](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration). Anyone wishing to examine, correct, reuse or extend it is welcome to do so.

## Part 1. What a break destroys, and what it leaves

This part sets out the frame on which the other two depend. It begins with what exactly fails when a private key can be computed (1.1), and then separates the holders for whom verification could be upgraded without moving the coin (1.2) from the holder for whom it cannot (1.3). For that holder it proposes a rule that bounds the loss (1.4) and says where a real solution might still be found (1.5). It ends on the three objectives and the one constraint to which the frame reduces (1.6).

### 1.1. What is actually broken

Bitcoin relies on an equivalence that is rarely stated, because it has never failed: the person capable of producing a valid signature is presumed entitled to spend the coin. Under our assumption that equivalence collapses, since a valid signature may come from someone who computed the key. What is broken, then, is the test by which the network recognizes an owner.

What a break does not touch is the history created before it, which remains immutable, and it is the only place left in which to look for another test. The question this part asks is therefore whether that history contains a mathematical relationship that survives the destruction of the original authentication mechanism. To illustrate, suppose that a transaction had established two correlated objects, one permanently recorded on the blockchain and one retained privately by its owner. If their relationship could be authenticated with mathematics independent of elliptic curves, ownership verification could potentially be upgraded without requiring the coin to have been moved in advance.

Some Bitcoin outputs already possess precisely this structure, even though they were never designed for that purpose. The table lists the ones we are aware of. Each row pairs what the chain records with what the holder may still hold privately, and the last column says whether protection that asks nothing of the holder in advance is conceivable for it.

| Existing Bitcoin structure | Potential surviving private evidence | Automatic protection conceivable? |
|---|---|---|
| Unrevealed P2PKH / P2WPKH | Public key hidden behind its hash | Yes, conditionally |
| Unrevealed P2SH / P2WSH | Original script and its private conditions | Yes, conditionally |
| BIP 86 Taproot | Original internal key behind the hash-based tweak | Potentially |
| Deterministic wallet | Seed or qualifying derivation ancestor | Potentially |
| Physical Casascius coin | Original minikey | Potentially |
| Random exposed P2PK with no other evidence | Nothing independently distinguishing the owner | Unresolved |

In the first two rows the chain carries a hash and the holder the key or script behind it, for as long as no spend has revealed it. In the next three the private object stands one step further back: the internal key from which a Taproot output key was computed, the seed from which a wallet's keys were derived, the minikey from which a physical coin's key was derived. These possibilities have varying degrees of published support in [Tadge Dryja's recovery framework](https://delvingbitcoin.org/t/3099/1), [BIP 361](https://bips.dev/361/) and [Blockstream Research's experimental prover for Casascius minikeys](https://github.com/BlockstreamResearch/voleith-minikey).

The table also shows the importance of distinguishing the evidence that survives from the key that spends, since the two are not always kept together. Losing a seed phrase does not necessarily mean losing every independent cryptographic relationship with a coin: an old physical minikey wallet never needed a mnemonic, and its original secret could still constitute evidence after its conventional spending key became compromised. The last row is the exception, since there nothing stands behind the key at all. The rest of this part follows that division: section 1.2 treats the rows in which something survives, and sections 1.3 to 1.5 the row in which nothing does.

### 1.2. Upgrading the verification rule of existing coins without moving them

For the holders in the upper rows of that table, protection could be automatic, in the sense that the network could begin to require the surviving evidence without the holder having done anything beforehand. An existing P2WPKH output shows how. Today the blockchain contains a commitment

$$C=\operatorname{HASH160}(P)$$

and the owner possesses the information behind that commitment. Under a hypothetical upgraded consensus rule, Alice could establish that she knows the original signing material corresponding to the existing commitment and bind that proof to a new post-quantum destination, without exposing the underlying public key in the proof. The sequence would be the following.

1. The historical output carries an existing commitment.
2. Alice holds surviving private wallet evidence and chooses a destination.
3. A proof of knowledge, built on mathematics that does not depend on elliptic curves, binds the three.
4. Consensus verifies it. Valid: the transfer is authorized. Invalid: the original balance remains.

What sets this design apart from a migration is that it imposes no deadline on the holder. A migration protects those who act before a date, whereas here the rule changes around the coin: Alice could be asleep, hospitalized, abroad or disconnected for fifteen years, and the network could enforce the new verification conditions while she remained absent.

There are significant qualifications, and most of them come from a single requirement, that the surviving evidence be something only the holder has. The relevant information must genuinely have remained private, and the proof system must itself survive the assumed cryptographic break, since otherwise the proof establishes nothing. Every alternative spending route must respect the protection, because one route that still accepts the old signature alone undoes it. Evidence previously shared with watch-only services must not inadvertently grant them spending authority: a wallet that gave its public keys to such a service has shared the very information that a proof of knowledge of the key behind a hash would ask for.

The remaining qualification concerns the form of the change. A rule that accepts a proof in place of the old signature is a hard fork, because old nodes would reject those spends. A rule that requires a proof in addition to the old signature only restricts what was already valid, so it is a soft fork; [Vincent's test](https://delvingbitcoin.org/t/3225/2) ran that form.

The form of the change matters for more than deployment, because the two kinds of evidence in the table do not behave alike while they are being verified. A derivation secret, such as a seed or a minikey, is never asked for by the existing spending conditions. It can be proved beside the old signature without being revealed, so that it remains concealed throughout verification; this is what Vincent's test exercised, with a proof linking the wallet seed to the payment and the ordinary signature still required. [James Tagg's QSAVE](https://delvingbitcoin.org/t/3607/1), posted on December 12, proposes that form for every existing output, with a zero-knowledge proof of the wallet seed beside the ordinary signature for an owner who prepared nothing. A public key or script hidden behind a hash is in a different position, since the existing spending conditions are exactly what reveal it. Under the soft-fork form the holder must still present the key with the old signature, and the evidence becomes public in the act of being used. If a private key can be computed within the time a transaction waits for confirmation, anyone who sees the spend can then present the same evidence for a destination of their own. For this second class the soft-fork form is therefore not sufficient by itself. Either the key has to stay concealed, which requires the form in which the proof replaces the old witness, or the spend has to be fixed on chain before the key is revealed, which is the purpose of the commit-then-reveal constructions listed for group C in Part 2.

The protection described in this section is accordingly conditional on the surviving evidence remaining exclusive throughout the authorization, and not merely before it.

Parts of this direction have already been demonstrated, in [roasbeef's BIP 32 derivation prototype](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI) and in [olkurbatov's benchmarks of post-quantum provers for P2PKH outputs](https://delvingbitcoin.org/t/2287/1). It is the architecture I would pursue for the holders who kept a wallet secret and for those whose key or script was never shown (groups B and C in Part 2). Its limit is that of the table's last row: a proof of knowledge needs something to be known that the chain does not already show.

### 1.3. The holder with nothing but an exposed key

The case this architecture cannot reach is therefore the holder whose only credential is a key that is already public (group D in Part 2), and it is the main problem. To see how it arises I went back to Bitcoin's original implementation. The early reference client generated an elliptic-curve key, stored its private and public components, and placed the public key directly into mining reward outputs ([key generation](https://github.com/bitcoin/bitcoin/blob/8dca7864f793072701f810e4c5ea12a6e1087085/key.h#L75-L99), [wallet storage](https://github.com/bitcoin/bitcoin/blob/8dca7864f793072701f810e4c5ea12a6e1087085/db.h#L384-L387), [mining reward](https://github.com/bitcoin/bitcoin/blob/8dca7864f793072701f810e4c5ea12a6e1087085/main.cpp#L2218-L2244)). Nothing in that workflow derives the key from an earlier secret, and we found no independently verifiable second secret routinely preserved alongside it.

The case is not a marginal one, for the amounts involved are material. The table gives the P2PK value that remained unspent at block 978,959, by the block time at which each output was created (the total matches [the public table of December 6](https://github.com/SpdVpr/written-in-bitcoin-data)).

| P2PK creation period | Remaining BTC |
|---|---|
| 2009 | 1,071,215.53 |
| 2010 | 575,718.64 |
| 2011 | 43,666.23 |
| 2012 onward | 12,268.39 |
| Total | 1,702,868.79 |

99.28% of the P2PK value predates 2012. We cannot infer how much of it belongs to group D, because the chain does not show what else a holder kept. What the dates do show is that conventional BIP 32 recovery cannot explain ordinary wallet generation from that period. Adding the exposed hashed coins on addresses first paid in those years (115,447 BTC), the exposed value older than BIP 32 is 1,806,048 BTC at block 978,959.

For such a coin the difficulty is not one of engineering, and a thought experiment shows why. Imagine two universes with identical blockchains. In universe A, Alice returns after twenty years and submits a payment using her only surviving private key. In universe B, Alice remains offline and somebody else submits an indistinguishable payment using the mathematically recovered private key. Give Bitcoin every public transaction, timestamp, block, signature, mining record and computational resource imaginable. If the complete observations remain identical, then

$$P(\text{accept legitimate owner})=P(\text{accept unauthorized claimant})$$

Whatever rule is applied, it is given the same input in both universes, and so it accepts the other claimant in the second exactly as often as it accepts Alice in the first. This remains true for randomized verification, interactive proofs, quantum measurement and unlimited computation: a verifier can only decide on what it is shown, and the chance of telling two situations apart is bounded by how much what it is shown differs between them ([the Holevo–Helstrom theorem](https://cs.uwaterloo.ca/~watrous/Papers/AncillaDimension.pdf#page=5)). A correlation that separated the two universes would have to have been established before the compromise and to have survived it. Creating one today cannot establish which person held the original credential twenty years ago, since either claimant could create it.

I would not end the research there. If the owner cannot be recognized, two things remain possible: to limit what a wrong decision costs, which is the subject of the next section, and to look for a correlation that was established in time without anyone having intended it, which is the subject of the one after.

### 1.4. Bounded irreversible loss

If ownership cannot be authenticated, protection need not wait for authentication. There is another independent variable Bitcoin controls: the rate at which irreversible spending authority can be exercised. A rule on that rate asks nothing about who the spender is, which is what makes it available in a case where that question has no answer.

The idea of limiting the rate is not new. Three proposals apply it to legacy outputs directly: [Hourglass V2](https://github.com/cryptoquick/bips/blob/4587b5c5af5e1f76c0848c7b352cd92e628b0fef/bip-hourglass-v2.mediawiki), by Hunter Beast and Michael Casey, allows one P2PK spend per block and at most one bitcoin out of it, the rest returning to the same script; [MartinS84's Transition Budget](https://delvingbitcoin.org/t/1929/1) caps the net value leaving legacy signatures per block and allows legacy change; and [shridlock's queue of December 5](https://delvingbitcoin.org/t/3199/1) proposes a longer organized exit under a shared cap of 6.5 BTC per block. Two others are related: [Bram Cohen's recursive covenant proposal](https://delvingbitcoin.org/t/1655) explores rate-limited withdrawals from a vault, and [Jonathan Bulkeley's evidence-graded settlement](https://delvingbitcoin.org/t/3615/1) grades each spend by the evidence it carries, so that one backed by evidence anchored before a trigger settles at once and any other enters an escrow that settles after a challenge window. For coins whose owners can prove nothing, [QSAVE](https://delvingbitcoin.org/t/3607/1) takes another course, in which a pool of keyholders releases them on evidence of ownership after a delay.

Several of these approaches share a problem: limiting when money moves does not necessarily limit when ownership is lost. Suppose someone registers a claim today that irrevocably assigns an entire 50 BTC output to their destination. Whether payment takes five minutes or five years, the owner has already lost control of all 50 BTC. The delay slows the settlement and leaves the loss where it was, at the moment of the claim. Bulkeley states that cost plainly for his own design, in which a coin nobody defends settles after the window to whoever can sign for it, and he [lists rate-limiting among the options that could be added on top](https://delvingbitcoin.org/t/3615/3).

That is the distinction this contribution is built around: **preserve the unspent remainder's original authority.** A withdrawal should decide the fate of the amount withdrawn and of nothing else, so that whatever stays behind remains spendable by the same credential and open to any better evidence that appears later. Consider a hypothetical rule built on that principle.

1. An exposed legacy coin remains spendable.
2. A conventional legacy authorization permits only a bounded fraction of its value to leave during a specified interval.
3. The remaining balance automatically inherits the original spending conditions and applicable protections.
4. No withdrawal gives its recipient priority over future withdrawals.
5. Waiting for years does not accumulate unlimited withdrawal capacity.
6. Any independently established recovery authority remains available for the remainder.

For an existing 50 BTC output, this means that two routes exist side by side. With independent qualifying evidence, a protected settlement of the whole is authorized. With the legacy credential only, 1.5625 BTC is released and 48.4375 BTC is preserved under its original authority and protection, and the same choice is offered again at the next interval.

The important property is that a first claimant cannot acquire an irreversible option over the entire remaining balance. Nobody is appointed custodian, no private committee decides beneficiaries, and no coin is permanently burned merely for being old. It is still a restriction on liquidity, and I describe it as such. It is better than freezing the whole, under which the legitimate owner can withdraw nothing.

**A bound.** How small the release per period can be made is not a free choice. Suppose a legitimate holder must be able to withdraw the full balance over $N$ periods, assuming timely inclusion. For an original balance $V$, expressed in indivisible units, the largest withdrawal permitted in any of those periods cannot be smaller than

$$q_{\min}=\left\lceil\frac{V}{N}\right\rceil$$

since otherwise withdrawing the full amount over those periods is impossible. Because an indistinguishable claimant can exercise the same authority, this is also a lower bound on the worst-case loss during some period, and an evenly spaced rule attains it. The result holds under idealized assumptions: a single output, no fees and timely inclusion. I regard it as an elementary optimality result and not as the principal mathematical content of the proposal. Its use is to fix what any rule of this kind can achieve at best.

The bound makes the trade explicit: the longer a full withdrawal is allowed to take, the less can be lost in any one period. For illustration, take periods of 8,064 blocks, about eight weeks, and 32 periods for complete withdrawal, with the maximum release calculated on the original balance.

| Original balance | Maximum release per period | Remaining after the first maximum release |
|---|---|---|
| 1 BTC | 0.03125 BTC | 96.875% |
| 10 BTC | 0.3125 BTC | 96.875% |
| 50 BTC | 1.5625 BTC | 96.875% |
| 1,000 BTC | 31.25 BTC | 96.875% |

Full withdrawal would take about 4.9 years under ideal inclusion. Applied indiscriminately to the measured P2PK population, this would allow approximately 53,215 BTC per eight-week interval, before additional global constraints. These are illustrative parameters, not recommended consensus settings.

There are serious disadvantages, and they fall on three sides. The rule does not stop an attacker: if no superior evidence ever appears, everything can eventually be withdrawn, and between two holders of the same key each release goes to whoever spends first. It burdens the people it is meant to protect, since legitimate owners face the same restrictions, small outputs introduce fee and indivisibility problems, and existing presigned transaction arrangements may become incompatible. And it asks a good deal of the protocol, which must preserve the limits across every successor output, while simultaneous withdrawals can still create aggregate pressure.

That last demand is where the construction becomes difficult. Stating the bound is easy. The interesting challenge is enforcing it at consensus level across changes in the state of the unspent outputs, including fees, successor outputs and reorganizations, without accidentally creating additional spending authority: a remainder divided among several outputs, for example, must not obtain a separate allowance for each of them. We do not have that construction yet. It is what we are working on next, and I will report the result in this topic.

The rule is therefore a mathematically defensible method of limiting irreversible loss, whose enforcement remains to be constructed. It does not solve rightful ownership.

### 1.5. The deeper direction

Solving rightful ownership for this case would take evidence of a different kind. Section 1.3 showed that no property of the private key can serve, since the claimant who computed the key has every such property. Instead of searching for another property of the private key, I would therefore investigate correlations created during the original act of generating, receiving or using that key: whether any historical Bitcoin implementation inadvertently created a cryptographically verifiable relationship between an existing output and some independent private information that remains outside the compromised elliptic-curve system. The table gives the candidates we have considered, with our present assessment of each.

| Candidate | Assessment |
|---|---|
| Original wallet generation entropy | Promising if retained and independently bound |
| Hidden Taproot internal commitments | Promising for a subset |
| Original physical minikey | [Experimental proof demonstrated](https://github.com/BlockstreamResearch/voleith-minikey) |
| Independently timestamped historical wallet backup | Worth investigating |
| Independent information committed during historical signing | Theoretical possibility under specific implementations |
| Wallet encryption password alone | Insufficient |
| Transaction ancestry and address clustering | Insufficient |
| Mining timestamps and public computational history | Insufficient |
| A correlation created today, of any kind | Insufficient to establish historical ownership |

The candidates marked insufficient fail for reasons already given: what is public is available to both claimants, and what the historical record does not bind to the output, as it does not bind a wallet password, can be produced after the fact by either.

The historical backup case is particularly interesting to me, because an independent timestamp would supply what section 1.3 found missing, a correlation established before the compromise. A backup containing independent randomness, cryptographically committed before the failure, might allow someone to establish continuity of control without ever revealing that backup. The conditions are demanding: the original commitment would have to bind the relevant historical authority, exclude manufactured retrospective explanations and survive genuine ownership transfers. We have not established how frequently such artifacts actually exist. That is where I would look for the breakthrough.

### 1.6. Three objectives, one constraint

The frame reduces to three objectives: the first is that of section 1.2, the second that of section 1.5 and the third that of section 1.4.

I. **Automatic cryptographic protection.** Upgrade verification for existing outputs that contain a surviving private relationship, without requiring advance migration.

II. **Historical authority reconstruction.** Discover previously overlooked evidence produced by ordinary historical wallet use that can establish an independent recovery right.

III. **Bounded irreversible loss.** Preserve spending availability for otherwise unresolved outputs while mathematically limiting how much authority can be lost over time.

The first two pursue actual ownership security. The third buys time when that security cannot yet be established.

One philosophical constraint holds throughout: **the passage of time must never, by itself, transfer ownership.** An inactive wallet is not an abandoned wallet, and silence is not consent. A person who has been unable to access their Bitcoin for fifteen years has not thereby authorized another person to take it. This constraint is the reason the first objective imposes no deadline on the holder, and the reason the third leaves the remainder of a coin under its original authority instead of letting that authority expire.

We can change what the network accepts as evidence, the relationship between authentication and settlement, and how much becomes irreversible at any given moment. What we still need to discover is whether the historical system left behind a correlation strong enough to restore exclusive authority to someone we currently believe has lost everything. A line of inquiry worth investigating.

-------------------------

Faycal | 2026-12-13 15:23:43 UTC | #2

## Part 2. Who has to move, and what has been proposed for each case

*[Part 0 and Part 1](https://delvingbitcoin.org/t/3637/1) are in the opening post. [Part 3](https://delvingbitcoin.org/t/3637/3) follows this one.*

Suppose I have two backups, one containing a private key and the other the information from which I derived it. For the purpose of spending a Bitcoin output today, the two may be equivalent. If, however, my public key has been disclosed and someone can compute the private key from it, what I omitted from the first backup may be precisely what would allow me to establish my right to spend the coin.

In Part 1 I argued for making use of any such evidence that has survived. How often it has survived, especially for the earliest exposed keys, remains open. With each backup in turn, which of the proposed migration mechanisms could I use, and which would require me to act while my signature could still be trusted?

Even if one favors leaving the spending rules for old outputs unchanged, one may wish to know what is involved in moving them and at what cost. I first review the discussion on this forum and compare the proposals from the holder's point of view. Since a common rule might serve holders with quite different evidence, I then read the same comparison by mechanism. I give what bounds we can place on the amounts involved, describe a method I studied for owners who can sign in advance but may be offline at migration, and conclude with the questions that remain open.

### 2.1. What the forum has already said

To establish how much of the problem had already been addressed, I read the 48 topics that stood under this forum's post-quantum tag on December 12 and 24 related ones, either linked from them or ones I was already following. My account of the discussion is based on these 72 topics, comprising approximately 816 posts.<sup>0</sup> Two proposals posted since then, [James Tagg's QSAVE](https://delvingbitcoin.org/t/3607/1) and [Jonathan Bulkeley's evidence-graded settlement](https://delvingbitcoin.org/t/3615/1), are taken up in Part 1 and are not in these counts.

On three points there appears to be fairly general agreement. Even while the treatment of existing outputs is being debated, it is desirable to have a usable destination for the coins ([EthanHeilman](https://delvingbitcoin.org/t/1811/21), [AntoineP](https://delvingbitcoin.org/t/3338/1)). How much time someone has to compute a private key depends on whether the public key appears in the output itself or is disclosed only when the output is spent ([ClaraShk](https://delvingbitcoin.org/t/1730/1), [duncan0k](https://delvingbitcoin.org/t/2866/11)). Should the owner need to recover the coins, a rule requiring a seed may exclude someone whose backup contains only the signing key ([adiabat](https://delvingbitcoin.org/t/3099/1), [Vincent](https://delvingbitcoin.org/t/3225/2)).

That risk of exclusion bears on three related questions on which there is disagreement. How far does the risk of theft justify restricting the owner's choices by consensus ([sipa](https://delvingbitcoin.org/t/3485/1), [jamesob](https://delvingbitcoin.org/t/3485/27))? The proposals for the old outputs range from leaving the rules unchanged ([cykros](https://delvingbitcoin.org/t/3514/2)) to limiting the rate at which the coins can be withdrawn ([shridlock](https://delvingbitcoin.org/t/3199/1)) or burning coins claimed by two parties ([Foxhound](https://delvingbitcoin.org/t/3374/1)). Even if a recovery rule is adopted, should all forms of evidence be admitted at once, or weaker evidence only at a later stage ([shinobi](https://delvingbitcoin.org/t/2714/2), [adiabat](https://delvingbitcoin.org/t/3099/1))?

The choice among these alternatives depends in part on the answers to questions that remain open.

- What would it cost in practice to exploit the reported weakness ([RobinLinus](https://delvingbitcoin.org/t/3338/8), [sipa](https://delvingbitcoin.org/t/3485/20))?
- For how many exposed outputs is there still usable evidence of derivation, and for how many is the private key all that remains ([duncan0k](https://delvingbitcoin.org/t/3099/2), [Vincent](https://delvingbitcoin.org/t/3099/3), [seed-cat](https://delvingbitcoin.org/t/3116/2))?
- How could validators determine eligibility without identifying wallets or excluding imported keys ([Vincent](https://delvingbitcoin.org/t/3225/1))?

We have been investigating the second question. The difficulty is already apparent in the payment history of an address, from which we may learn a good deal about the disclosure of a key and very little about its derivation.

<sup>0</sup> In [the forum map](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration/forum-map) each statement is linked to the post in which it was made. The map includes the number of participants taking each position and an inventory of 215 proposed mechanisms and variants. It counts posts in the topics I read and should not be interpreted as a poll.

### 2.2. Who has to move, and what they still hold

Suppose I receive two payments at one address, each to the hash of my public key. To spend either one I have to supply the public key so that its hash can be checked against the hash in the output. The spend can therefore expose both payments without telling anyone whether I still have a backup of the wallet.

The output type alone is consequently of limited use in comparing recovery proposals. I have grouped the cases by what the holder could still produce, beginning with payments authorized or commitments made in anticipation of a break of the elliptic-curve signatures. Where there was no such preparation, the distinction is between what remained private and what was disclosed. In each case the table gives the proposed means of moving the coin, its cost where we studied it and the extent to which the problem appears solved.

These groups overlap, since a custodian may, for example, be in A1 and a holder in B may also qualify for C. I have included F to account for spending after migration. After the tripwire we assume the elliptic-curve leaf of the new output has been disabled, in which case the coin can wait.

| Group | What the holder still has | How the coin could move | Cost in our studies | Status |
|---|---|---|---|---|
| A1. Prepared, online at the deadline | Keys and time to sign | Direct batches or a shared covenant root, [compared by vnprc](https://delvingbitcoin.org/t/3489/1) | 110.65 or 101.04 full-block days respectively at five inputs per participant. Direct takes 149.28 at one input<sup>1</sup> | Solved for direct migration in time |
| A2. Prepared, then offline | A signed authorization left behind | My signed pairs using [BIP 143](https://bips.dev/143/), or [hellostranger's presigned spend for an heir or delegate](https://delvingbitcoin.org/t/3261/1) | Pairs with a shared root and proofs in outputs, 1,886.3 / 593.7 vB per starting coin against 1,641.8 / 349.1 directly<sup>2</sup> | Solved in the simulation. Unenrolled P2WPKH is blocked after cutoff |
| A3. Prepared by commitment only | An opening kept off chain and any keys still required | Commit, then reveal. [JeremyRubin](https://delvingbitcoin.org/t/2419/1), [jsalser](https://delvingbitcoin.org/t/2467/1), [besiktaspokemon's PQOP](https://delvingbitcoin.org/t/3306/1), [Dan Robinson's PACTs](https://www.paradigm.xyz/writing/pacts-protecting-your-bitcoin-from-a-quantum-sunset) | Our example of aggregation costs about 0.008 full-block days. Examples of later evidence add 369 to 1,059 witness bytes per input<sup>1</sup> | Partly solved |
| B. Never prepared, kept the wallet backup | An essential secret, such as a seed and derivation path, minikey or passphrase | Prove knowledge of the last one-way step. [Sattath and Wyborski on seed lifting](https://arxiv.org/pdf/2303.06754), [Lopp et al. on asymmetry of knowledge in BIP 361](https://bips.dev/361/), [roasbeef's prototype](https://github.com/roasbeef/bip32-pq-zkp), [conduition's hardened step](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI) | 222,668 bytes for roasbeef's succinct proof, about 38.5 draft stateless signatures of 5,777 bytes | Partly solved |
| C. Never prepared, an accidental secret | A hidden public key, script, Taproot internal key or unpublished xpub | Prove knowledge or commit before revealing it. [Tadge Dryja on recovery](https://delvingbitcoin.org/t/3099/1), [conduition's Dropkick](https://conduition.io/bitcoin/dropkick/), [shinobi](https://delvingbitcoin.org/t/2714/2), [olkurbatov's provers for P2PKH outputs](https://delvingbitcoin.org/t/2287/1) | No common estimate. Disclosure can end this route | Partly solved while it stays hidden |
| D. Never prepared, the exposed key only | The same key an attacker can derive | [show1225 discusses freezing](https://delvingbitcoin.org/t/2111/1). [shridlock's queue builds on Hunter Beast and Michael Casey's Hourglass cap for P2PK](https://delvingbitcoin.org/t/3199/1) | Delay or loss of access. Neither identifies the holder | Open |
| E. Custodians and threshold wallets | A signing process, sometimes no individual secret behind the joint key | Migrate while the quorum can sign. [hellostranger](https://delvingbitcoin.org/t/3261/1) also provides for a delegate | No separate threshold estimate | Partly solved for prepared wallets. Otherwise open |
| F. Spending after the tripwire | A stateful or stateless [SHRINCS](https://delvingbitcoin.org/t/2158/1) key | One signature per input, [our shared certificate](https://delvingbitcoin.org/t/3454/1), or one per sweep ([billymcbip's OP_CC](https://delvingbitcoin.org/t/2177/1), [gmaxwell's recovery key](https://delvingbitcoin.org/t/2158/15), [Tadge Dryja's OP_CIV](https://groups.google.com/g/bitcoindev/c/oFbEQb_DB3I), [conduition's common-key leaves](https://delvingbitcoin.org/t/2177/15)) | For a stateless sweep of 20 eligible inputs, 30,209 vB, 26,886 vB or 2,668 to 4,039 vB respectively | Solved for cost under the stated rules |

The first distinction I would make is between deferring the creation of an output and allowing the owner to be absent when it is created. Direct batching in **A1** creates one new output per participant, so that grouping more inputs per wallet spreads the cost of that output over more coins. By applying [Jeremy Rubin's construction](https://rubin.io/bitcoin/2021/12/09/advent-12/) and [the trees described by stevenroose](https://delvingbitcoin.org/t/1528/1), vnprc saves block space at migration by deferring the creation of those outputs, although their lifetime cost is higher. Both methods still require the old signatures.

If the signature can be supplied in advance, as in **A2**, a third party can deliver the payment the owner authorized, even in the owner's absence. For succession this still leaves the question of what enables the recipient to spend it.

What the owner provides in advance need not be an authorization. In **A3** it may be only a commitment, and the proposals differ on what becomes of coins for which none was made. JeremyRubin requires a timely commitment for subsequent migration, whereas jsalser gives preference to the earliest valid assertion, suggests an expiry and leaves unanchored coins spendable. In PQOP the holder timestamps a signed record for each outpoint and must subsequently authorize recovery with the post-quantum key. The very low cost of aggregation in the table is that of recording the commitments alone, to which we have to add the cost of supplying the evidence when the coins move.

Without any preparation for migration I might still have the more complete backup of my opening example. My advantage in **B** is that computing my private key from the public key does not in itself tell anyone how I derived it. With elliptic-curve spending disabled, conduition proposes proving one hardened derivation step and leaving the remainder of the derivation to the verifier. Since the succinct proof in the table occupies the space of many draft stateless signatures, I would look closely at [roasbeef's aggregation across wallets](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI).

For the proof to apply to my payment, the derivation has to lead to the receiving key, and knowing the mnemonic need not tell me which path to take. In [a public test](https://github.com/Blockstream/garecovery/blob/2659896bcf91a19decc8bf944654299ab70226e8/garecovery/tests/test_2of2.py#L152-L162) we reproduced two different keys from the same mnemonic. The derivation path for countersigning was `m/1/83`, whereas the path to the receiving key was `m/4/83`.

Even if I cannot prove the derivation, the public key itself may still be hidden behind its hash. For such an accidental secret, as in **C**, we have to specify what has remained private. A Taproot output key, for example, is public even when its internal key has remained hidden. [Vincent](https://delvingbitcoin.org/t/3116/3) raises the related question of shared xpubs. Sharing one can have consequences for other outputs, since a parent xpub together with one matching non-hardened child private key can compromise [the other non-hardened children](https://bips.dev/32/#implications).

Suppose now that my public key has been disclosed and all I kept was the less complete backup. I am then in **D**, the case of Part 1 in which two claimants with the same information can satisfy the same test. What can I establish with the private key that someone able to compute it from the public key cannot? Even if the destination of the payment were fixed, we would still have to establish who could spend it.

Where spending requires a quorum, as in **E**, would the evidence preserve the original signing threshold? In [Tadge Dryja's example](https://delvingbitcoin.org/t/3099/1) every cosigner knows the script, so that proof of knowledge of the script alone would dispense with the threshold. Relying on a seed as in B has a difficulty of its own. Distributed key generation, as [conduition notes](https://groups.google.com/g/bitcoindev/c/Q06piCEJhkI), may leave no individual seed for the joint key.

The signatures required at the destination also bear on the comparison. If a migration leaves me with separate outputs, part of its cost will depend on how many signatures I need to spend them together.

For **F** we modeled [Mikhail Kudinov and Jonas Nick's SHRINCS](https://delvingbitcoin.org/t/2158/1) using the [draft's](https://github.com/SHRINCS/shrincs-bip/blob/b9464f9a06e7ffbf706b47fe8f33b23eb8b3c235/SHRINCS.md) 5,777-byte stateless signature, with one owner sweeping the inputs to one P2MR output without change. Our shared certificate, which requires a common key and a grouped witness, saves repeating part of each signature. All 20 inputs still have to be signed. The much smaller figures in the table are obtained by allowing one signature to authorize the entire sweep, although the conditions under which the inputs qualify differ from one proposal to another.

At the lower end of the range, [billymcbip's OP_CC](https://delvingbitcoin.org/t/2177/1) costs 2,668 vB for the sweep, but requires identical scripts, linking the payments at receipt. With [gmaxwell's shared recovery key](https://delvingbitcoin.org/t/2158/15) the same sweep costs 2,909 vB. For [Tadge Dryja's OP_CIV](https://groups.google.com/g/bitcoindev/c/oFbEQb_DB3I) we obtained 3,623 vB with ten candidate outpoints committed at address creation, and for [conduition's common-key leaves](https://delvingbitcoin.org/t/2177/15) 4,039 vB with 100 candidate keys.

These are [our estimates](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/post-tripwire-spend) for proposed consensus changes. The differences extend to privacy, since in the last three cases the links between payments become apparent at spend time. Sharing a backup key alone, as [shinobi proposes](https://delvingbitcoin.org/t/3338/120), still requires a signature per input.

The size of the signature itself is then of considerable interest, especially to a holder spending a single input, for which there is nothing to share. The ordinary sweep costs 1,562 vB on the stateless path, or 254 vB on first use of the unbalanced stateful tree if the signer can reliably maintain state.

Even on the stateless path the size of the signature depends in part on how often the key may be used. At the draft's costs and reuse margin, [limiting a key](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/signature-budget) to `2^20` signatures reduces the size of a signature in our mixed design from 5,131 bytes at `2^40` to 3,607 bytes. To rely on the lower figure the signer has to account for every signature, including those never broadcast and those made after restoring a backup. The margin concerns one term of a classical security analysis, and a complete security proof remains outstanding.

If a signer cannot meet a condition in F, the spend may be more expensive, whereas a condition in a recovery rule may exclude the holder altogether. Could the same rule admit a holder with other evidence without diminishing the protection of those who meet the condition?

<sup>1</sup> [vnprc](https://delvingbitcoin.org/t/3489/1) models 161,657,794 outputs at block 978,959. We count 144 full blocks of 4,000,000 weight units per day. For A3 we estimated the cost of adding one 32-byte root per block to existing transactions for 180 days, which in itself moves no coins. Funding the roots separately takes 0.289 full-block days. At five inputs per wallet, the additional witness bytes in the table are for an indexed opening (Rubin) or for historical evidence with a transaction inclusion proof (PQOP), in addition to an already authorized spend.

<sup>2</sup> The combined simulation below includes a subsequent spend, with the stateless cost given first and the cost of the first stateful spend second. We did not estimate the cost of succession.

### 2.3. One method for several groups

Reading the comparison by mechanism shows where the same rule might serve several groups. Each entry gives the condition under which the method covers that group, a blank indicating no coverage in this comparison. There is a distinction here between using a common record and admitting more than one form of evidence.

| Mechanism | A1 | A2 | A3 | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|
| Direct migration | Online | | | | | | Quorum online | |
| Independently signed pairs | Early delivery | Enrolled | | | | | | |
| [hellostranger's succession rule](https://delvingbitcoin.org/t/3261/1) | | Presigned | | | | | Enrolled delegate | |
| [hellostranger's extension to PQOP](https://delvingbitcoin.org/t/3306/4), suggested | | Delegate | Opening | | | | Delegate | |
| [shinobi's layered recovery for hashed addresses](https://delvingbitcoin.org/t/2714/2) | | | Timestamp | Derivation | Hidden key or script | | | |
| [Tadge Dryja's recovery periods](https://delvingbitcoin.org/t/3099/1) | | | | First | Later | | | |
| SHRINCS sweep | | | | | | | | Eligible inputs |

In the extension to PQOP suggested by [hellostranger](https://delvingbitcoin.org/t/3306/4), one record could serve a returning owner or a delegate. For a common rule to work, the record would have to bind the outpoint and policy before the break. The rule would have to enforce the destination, delay and cancellation provisions, resolve conflicting claims and reject any spend bypassing the record. In A2 the signed payment would also have to be available.

Where the rule itself admits several forms of evidence, as [shinobi](https://delvingbitcoin.org/t/2714/2) proposes, we encounter a difficulty illustrated by [Tadge Dryja](https://delvingbitcoin.org/t/3099/1). Suppose I have kept my seed private but disclosed my public key. What advantage do I derive from having kept the seed if, after the break, either is sufficient to recover my coins? Dryja suggests admitting essential secrets first and accidental secrets only later, in which case a holder in C would have to wait.

Under either approach the column for D remains empty. How much of the exposed value might fall in that column?

### 2.4. How large the groups are

Even for a key we know to be public, we cannot distinguish B from D on the blockchain. We can, however, measure the value for which a key or script has been published and in some cases exclude a proposed means of recovery by the age of the key. Part 3 gives the earlier measurements on this forum and the details of our count at block 978,959.

At that height the key or script was already on chain for **7,189,753 BTC (35.7% of unspent value)**. For 1,904,364 BTC the key was visible in the output itself, whereas the larger amount, 5,285,389 BTC on 8,976,102 scripts, was exposed by reuse. Our total agrees within 1.5% with the two earlier counts by duncan0k and shridlock.

In my example of address reuse the payment preceded the disclosure. For most of the value exposed by reuse the order was reversed, since **86.9% was received after the key or script was already public**. Half of the value exposed by reuse was concentrated on 125 scripts.

For the question of derivation, the date of interest is that of the earliest payment to the script. Where the script gave the key or its hash, the key was already in use by then, however recently the unspent payment was made. Exposed value on scripts in use before BIP 32 amounted to 1,806,048 BTC, of which 94% was P2PK. A BIP 32 derivation cannot serve as evidence of the original generation of those keys.

For another 12,929,139 BTC we found no publication of the key or script on Bitcoin under the rules described in Part 3. This leaves open the possibility of recovery as in C, provided the information has remained private elsewhere as well.

The count cannot tell us who would have an opportunity to prepare. For an owner who does have it, how much of the migration could be completed in advance?

### 2.5. A method for owners who prepare and then go offline

What intrigued me in A2 was whether the owners could sign in advance and still benefit from batching in their absence. Suppose that 128 owners sign a single transaction, each committing to the entire batch, and go offline. If any one of them spends the corresponding coin in the meantime, the transaction becomes invalid, and omitting that input would change what the others signed. What would it cost to preserve the other 127 instructions without giving the person assembling the transaction any discretion over the payments?

An instruction signed today may have to be verified when the signature alone can no longer be trusted. In the simulation we therefore require a record of the authorization in advance, with a substantial qualification. Although I studied exposed single-key native P2WPKH outputs, from the cutoff onwards prior enrollment is required for **every native P2WPKH spend**. An unenrolled coin would be blocked even if its public key had never been disclosed. A root kept privately would not by itself tell validators which coins had been enrolled.

What we enroll, to allow for changes in the batch, is an independently signed pair. Each owner signs one input together with the output at the same position, paying the full value of the input to an exact post-quantum destination.

The signature hash type determines which parts of the transaction enter the digest to be signed. I used `SIGHASH_SINGLE|ANYONECANPAY`, already provided for in [BIP 143](https://bips.dev/143/). Among the outputs, `SIGHASH_SINGLE` commits the signature only to the output at the same position as the input being signed, whereas among the inputs, `ANYONECANPAY` commits it only to that input. I checked this by computing the digest as follows.

```python
    outpoint, script_code, value, sequence = inputs[i]
    return h(pack("<I", version) + bytes(64) + outpoint + short_script(script_code)
             + pack("<QI", value, sequence) + h(outputs[i])
             + pack("<II", locktime, 0x83))
```

The index `i` selects the input and its output but does not itself enter the digest. A helper can therefore omit pairs whose inputs have been spent, rearrange the remaining pairs provided the version and locktime are compatible, and add an input and change for a sponsor who pays the fee. The helper can neither redirect a payment nor reduce its amount.

After reproducing a published test vector I checked how much the helper could change. I removed one input, reversed the order of the remaining pairs and changed the fee paid by the sponsor. All 127 surviving digests were unchanged, whereas substituting a different recipient or reducing a payment by one satoshi changed the digest of the corresponding pair.

Although the digests survive assembly, the transaction ID may change. In the simulation we therefore enroll each authorization separately, binding the actual signature, key, outpoint, amount, script, sequence, transaction fields, corresponding output and terms. Validators must check each old signature and require the matching enrollment for each unspent outpoint. A reorganization undoes the enrollments in disconnected blocks, and re-enrollment is possible only while the enrollment period remains open. We also allow the payment to be executed early.

What has to be fixed in advance varies among the proposals. [JeremyRubin](https://delvingbitcoin.org/t/2419/1) separates commitment from reveal, [jsalser](https://delvingbitcoin.org/t/2467/1) anchors a transaction digest and [besiktaspokemon](https://delvingbitcoin.org/t/3306/1) commits the actual signature. [hellostranger's announcement](https://delvingbitcoin.org/t/3261/1) names both the txid and the wtxid of a fixed spend and provides for a role, a delay and cancellation. With signed pairs the payment is fixed even though the transaction in which the helper delivers it need not be.

#### What survived

To measure what is gained by assembling the transaction later, I compared the pairs with a fixed presigned transaction and, following [vnprc](https://delvingbitcoin.org/t/3489/1), with efficient direct batches. Of the 1,000 owners in the combined simulation, each with one coin, 11 spend early. One of three archives becomes unavailable, the fee rate rises from 2 to 20 sat/vB and a helper replaces an enrollment lost in a reorganization. We assume that online owners migrate in time and that helpers deliver after the cutoff.

Since delivery can take place after the cutoff, the table distinguishes protection at that date from movement of the coin. We count a coin as protected if it has moved in time or remains unspent with a timely enrollment on the active chain. The lifetime cost in vB per **starting** coin includes enrollment, delivery and one separate subsequent spend for each completed move. The two figures are for a stateless spend and a first stateful spend, respectively.<sup>4</sup>

| Method | Protected at cutoff | Moved by cutoff | Eventually moved without the owner | Lifetime vB per starting coin |
|---|---|---|---|---|
| Direct, owners online | 989 | 989 | 0 | 1,641.8 / 349.1 |
| Fixed presigned SIGHASH_ALL | 0 | 0 | 0 | No move |
| Pairs, root per occupied block and a Merkle proof per late input in an output | 989 | 0 | 989 | 1,886.3 / 593.7 |
| Pairs, public record per owner, looked up by outpoint | 989 | 0 | 989 | 1,835.2 / 542.6 |

In this simulation both forms of enrollment protected as many coins at the cutoff as direct migration. With signed pairs all the protected coins were still unspent at that date, and the helpers subsequently moved them without the owners' participation. The fixed transaction, on the other hand, moved no coins.

Since the fixed transaction also exceeded the assumed relay weight limit, I repeated the comparison with standard batches, which still moved zero coins in the simulation. In the smaller example, with only one withdrawal among 128, the fixed batch fits within the limit and again moves zero coins, whereas direct batches and signed pairs each move 127.

The extra cost of signed pairs with a shared root over direct batching depends considerably on where the proof of enrollment is carried. In an output it costs 245 vB per delivered coin. In a separate estimate we priced its 233 payload bytes at witness rates, bringing the lifetime cost to approximately 1,702 / 409 vB per starting coin, about 4% above direct migration in the stateless case. [The existing P2WPKH witness has only two items](https://delvingbitcoin.org/t/3261/1), so how to carry the proof compatibly remains open.

Even with proof of enrollment, the helper still needs the signed payment and a means of paying the fee. A coin can therefore remain protected when the payment can no longer be delivered. In a variant of the combined case with only one archive, losing it leaves 886 coins protected and zero delivered. In a separate run without a sponsor, all 1,000 are protected and zero are delivered.

In these simulations we assumed independent failures and secure signing through enrollment. The actual failure rates are unknown, and the results remain conditional on sponsorship, relay, inclusion and the security of the destination.

<sup>4</sup> For the later spend in this simulation we used a depth-zero leaf, a 32-byte key and no extra sighash byte, giving 1,549 / 242 vB. The corresponding figures in F are for a depth-one ordinary leaf, a 48-byte key and an explicit sighash byte. Both calculations use the same 5,777 / 548 signature bytes.

The digest check, the simulation and all the results are available under [signed pairs](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration/signed-pairs) in the research repository. The method presupposes throughout that the owner had an opportunity to sign in advance.

### 2.6. What stays open

How much of this could help an owner who had no such opportunity? I would give particular attention to the case of the exposed key discussed in Part 1. Even where recovery is possible, its cost and the conditions under which it can be used deserve further examination.

- **D.** Could an independently dated instruction for an unspent coin exclude a competing signer while leaving the intended recipient able to spend the payment? How much could enrollment cover before a break?
- **A1 to A3.** How would the costs of selective enrollment, proof of age, conflict resolution, expiry and fee sponsorship compare with those of direct batching?
- **B and C.** Which of the older derivations could be proved from a backup, and what share of the exposed value is consistent with each?
- **E.** What evidence could a quorum provide while preserving the original signing threshold?
- **F.** How many inputs in real wallets would qualify for the same sweep, and how often could the signers reliably maintain state?

What we can sometimes do for B and C, without knowing what was in the backup, is exclude a derivation by the age of the key. This is why the count in the next part goes back to the earliest payments to the scripts.

-------------------------

Faycal | 2026-12-13 15:22:41 UTC | #3

## Part 3. How much value is exposed, and since when

*[Part 0 and Part 1](https://delvingbitcoin.org/t/3637/1) are in the opening post, [Part 2](https://delvingbitcoin.org/t/3637/2) in the reply above.*

An unspent output created quite recently may pay an address first used in 2010. Suppose the address represents the hash of a public key and an earlier payment to it has been spent. The spending transaction had to supply the public key so that its hash could be checked against the hash in the output. By the time the new payment was made, the key may therefore have been public for years.

For the question I raised in Part 1, it is the date of the earlier payment that matters, since it may exclude a proposed derivation of the key even when the age of the coin tells us very little. The date of disclosure is of more immediate interest if we wish to avoid further exposure. How much of the unspent value exposed through reuse was received after publication of the corresponding key or script? Whatever treatment one favors for the existing outputs, wallets and payers can stop adding to this amount without a change in consensus.

I first review the measurements made on this forum, since **our totals confirm the earlier counts by duncan0k and shridlock** and there is no new figure to report for overall exposure. Before comparing the results I describe the scan we made on my own node and the limits of what we could find. Our snapshot dates from **December 6, 2026, at 02:50 UTC**, and the largest of the addresses discussed below has since been emptied.

What the scan adds is a count, over the entire unspent set, of the value received after publication, together with the year in which each script was first paid. To include the early payments in which the public key appears in the output itself, I give the age distribution of the P2PK outputs separately. I then estimate the number of signatures a migration might require and consider what these measurements tell us about the groups in the preceding post. How much of the value can be recovered from private evidence remains open.

### 3.1. What has already been counted

Two choices affect the comparison of the published estimates, namely when we consider a key exposed and whether we count keys, scripts, outputs or the value of those outputs. In terms of value, [ClaraShk and deadmanoz](https://delvingbitcoin.org/t/1730/1) estimated that 20% to 50% of the supply, or 4 to 10 million BTC, was potentially vulnerable. Which outputs would we include in such an estimate?

If we counted only the outputs in which the key appears, we would omit the payment in my example. It illustrates the distinction [show1225](https://delvingbitcoin.org/t/2111/1) made between exposure inherent in the output type and exposure through reuse.

The duration of the exposure also depends on which payment we are considering. A key disclosed only when a coin is spent may be public for the entire lifetime of a subsequent payment to the same address. As [EthanHeilman](https://delvingbitcoin.org/t/1811/1) explained, [BIP 360 by Hunter Beast, Ethan Heilman and Isabel Foxen Duke](https://github.com/bitcoin/bips/blob/8a959f1c18583398b56f5e727c26ce2d2619020e/bip-0360.mediawiki) distinguishes prolonged exposure from the short exposure at the time of spending.

In [duncan0k's BIP 362 draft](https://delvingbitcoin.org/t/2866/1) the corresponding distinction is between outputs exposed at rest and those exposed on spend, with separate categories for unexposed and undetermined outputs. He cites estimates ranging from about 25% to over 34%, [maps the first two levels to BIP 360](https://delvingbitcoin.org/t/2866/10) and [gives outputs paying the same script one exposure window](https://delvingbitcoin.org/t/2866/14).

An output may be undetermined simply because part of the history is missing, as in the case classified by [AntPower](https://delvingbitcoin.org/t/3446/1). Even the entire history of Bitcoin would leave open what had been disclosed off chain, and [hellostranger](https://delvingbitcoin.org/t/2749/49) describes Zeeshan Ali Khan's proposal that wallets record such disclosures.

For the cases that can be compared, the agreement may be quite close. [hellostranger](https://delvingbitcoin.org/t/3197/7), for example, matched 142 of 145 reference cases, the other three being incomparable. His suggestion that exposure be reported per key raises the question of what we can infer from such a count.

A key can occur in several scripts and one script can receive many payments. To get from a count of exposed keys to a share of the supply we therefore have to identify the unspent outputs and add their amounts.

The table gives eight of the counts and estimates we found on this forum, with the unit of comparison in each case. In reading the figures for hash addresses, it matters whether a spend from the address itself was required or whether disclosure of the key or script elsewhere sufficed.

| Earlier work | What it counted |
|---|---|
| [duncan0k](https://delvingbitcoin.org/t/3088/1), block 975,019 | 7,164,754.12 BTC, 35.6% of unspent value. Of this, 1,937,232.46 was visible by type and 5,227,521.66 matched key or script hashes, including 1,162,510.91 BTC in P2PKH and 2,137,831.72 BTC in P2WPKH. His counting rule differs from the BIP 362 draft. |
| [duncan0k on reuse](https://delvingbitcoin.org/t/3088/1), through 975,019 | He counted by x-coordinate across six encodings, including spent outputs. He found 40,385 keys paid to as both P2PK and P2PKH, 189,857 as both P2PKH and P2WPKH and 5,011 in both compressed and uncompressed form for key hashes. Among unspent outputs, 6,927 hashes occurred in both key-hash types, holding 93,972.89 BTC. |
| [shridlock](https://delvingbitcoin.org/t/3088/2), block 978,760, [follow-up](https://delvingbitcoin.org/t/3255/1) and [sorukumar's count](https://delvingbitcoin.org/t/3088/5) | The initial total including visible types was 7,273,447 BTC, 36.1%. The revised spent-from count was 8,920,673 of 51,965,403 funded hash addresses, holding 5,361,749 BTC. His first list had 9,062,350 entries, including 37,856 whose own address had no spend but whose key or script was shown elsewhere on Bitcoin. |
| [shridlock on age](https://delvingbitcoin.org/t/2749/48), same block, following [conduition's rough two-thirds figure](https://delvingbitcoin.org/t/2749/38) | 12.84 million BTC (64% of unspent value) on hash addresses never spent from. Of hashed value in outputs under a year old, 47% was on spent-from addresses, against 20% both from one to three years and above three. |
| [shridlock on concentration](https://delvingbitcoin.org/t/3197/2), same block | The initial range was 5.36 to 6.13 million BTC on spent-from hash addresses. The [follow-up](https://delvingbitcoin.org/t/3255/1) narrowed it to 5.36 million. Of these addresses, 624 held 3.55 million BTC, including 62 with 2.24 million. Of 3.35 million BTC in P2WPKH outputs under a year old, 1.66 million was on spent-from addresses. |
| [shridlock on P2PK](https://delvingbitcoin.org/t/3199/1), [reconciled with duncan0k](https://delvingbitcoin.org/t/3088/4) | At 978,760, 1,709,518.79 BTC in 44,439 outputs on 37,517 keys. [His reward split](https://delvingbitcoin.org/t/3199/8) found 1,642,150 BTC in rewards from 2009 and 2010. Of these, 10,550 BTC moved by block 979,094. [He also counted](https://delvingbitcoin.org/t/3199/3) about 58,850 BTC in P2PK spends from 2018 through block 978,806. |
| [shridlock across chains](https://delvingbitcoin.org/t/3255/1), [extended count](https://delvingbitcoin.org/t/3255/5) and [updated matching](https://delvingbitcoin.org/t/3255/8) | He found keys shown exclusively on other chains for 103,821 addresses holding 129,973 BTC at 978,760 (Bitcoin Cash through May 2024), then 111,780 holding 129,713 BTC at 979,074, 111,779 holding 129,693 BTC at 979,107 and 111,631 holding 129,653 BTC at 979,179. Coverage and balances changed. He treats an absent entry as undetermined and other chains as outside the draft classification. [His first split](https://delvingbitcoin.org/t/3255/3) found 123,161 BTC on addresses still holding a pre-split coin. |
| [vnprc](https://delvingbitcoin.org/t/3489/1), block 978,959 | Of 161.66 million modeled outputs, 54.74 million had visible keys by type, P2PK, P2TR and bare multisig. This leaves exposure by reuse to be counted. |

The difference is apparent in shridlock's initial list, which included addresses from which nothing had been spent. His revised spent-from figure gives us a comparison for only part of the value we find by matching hashes, whereas the total in the top row includes the matches as well as the keys visible in the outputs. The other counts and estimates, the definitions used and the points on which two counts disagree are available under [earlier measurements](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration/earlier-measurements) in the research repository.

There is a similar choice to be made in dating the payments. In shridlock's comparison by age it is the unspent output that is dated, whereas for the purpose of excluding a method of derivation we would like to know how far back payments to the same script go.

### 3.2. Our pass

The reason for going back that far is well illustrated by [seed-cat](https://delvingbitcoin.org/t/3116/2)'s question about how much predates BIP 32. In the case of a payment to a public key hash, the output already committed to the key at the time of payment, even if the coin has long since been spent. A method of derivation introduced subsequently cannot account for the original generation of a key already in use, although the date alone cannot establish which method was used.

We therefore extended the earlier comparisons by output type and by reuse to include the year of **first payment to the script**. We recorded this year alongside the year of creation of the unspent output and the kind of key or script disclosed.

To find those earlier payments we needed the history of the spent outputs as well. After synchronizing the node we took a snapshot of the unspent outputs at block **978,959** and scanned the chain through that block, examining 1,491,979,652 transactions and 3,589,661,340 inputs. For each P2PKH, P2WPKH, P2SH or P2WSH output we looked for a matching key or script published anywhere on Bitcoin up to and including that block, even at another address.

For such a disclosure to count we required a match on both the class and the full hash. We examined input pushes, witness items, revealed scripts, bare keys and bare multisig, testing the form of the byte strings and trying other encodings of 65-byte keys. We did not expand compressed keys or follow Taproot x-only keys, control blocks or leaves.

These limits affect the interpretation of both a match and its absence. A revealed script may itself conceal keys, and our search misses disclosures elsewhere, including on other chains. In neither case can we tell who owns an output, whether a backup exists or who might participate in a migration.

What we could check independently of the classification was the number and value of the outputs we started with. We compared our snapshot with [Written in Bitcoin's public table](https://github.com/SpdVpr/written-in-bitcoin-data) at the same block. The two agreed class by class in both the number of outputs and the number of satoshis, for a total of 161,904,457 outputs and 2,012,151,984,183,232 satoshis. Excluding nonstandard, unknown witness and anchor outputs reproduces vnprc's 161,657,794.

Our tool's tables sum back to that snapshot to the satoshi, and a separately written reader agreed with the tool on 18 constructed cases. Agreement on the amount of unspent value still leaves us to compare how much of it was classified as exposed.

### 3.3. The totals agree with the earlier counts

To make that comparison we separated the value for which a key is visible in the output itself from that for which we had to find a key or script matching a hash. The last two rows give the remainder of the unspent set, so that the percentages are of all unspent value.

| Unspent value at block 978,959 | BTC | Share |
|---|---|---|
| Key visible in the output: P2PK, P2TR, bare multisig | 1,904,364 | 9.5% |
| Hashed, key or script already published on Bitcoin | 5,285,389 | 26.3% |
| Hashed, no published key or script found by our rules | 12,929,139 | 64.3% |
| Nonstandard and unknown witness | 2,627 | 0.01% |

Together the first two classes account for **7,189,753 BTC, or 35.7% of unspent value**. Most of this amount would have escaped a count confined to keys visible in the outputs. In his count 3,940 blocks earlier, duncan0k found 7,164,754 BTC (35.6%), and for the hashed outputs alone our figure is 1.1% above his 5,227,522 BTC.

For the comparison with shridlock we have to restrict the matches to scripts from which a payment had actually been spent. In his count 199 blocks earlier he found 8,920,673 spent-from addresses holding 5,361,749 BTC. Using the form of the input to identify a previous spend, we found 8,918,769 scripts with a spend of their own, accounting for 5,282,774 BTC, or 1.5% less. A further 57,333 scripts, accounting for 2,616 BTC, had their key or script disclosed only elsewhere on Bitcoin.

We therefore have three separate implementations at three different blocks agreeing to within 1.5% on these totals. The agreement is less satisfactory by class, where the differences with duncan0k are 2.1% for P2SH and 3.3% for P2WSH. We have yet to reconcile them. To see how much of each class is involved, I give our counts of exposed scripts and of the unspent coins paying them, with the exposed amount expressed as a share of the value in that class.

| Class | Exposed scripts | Exposed coins | Exposed BTC | Share of the class's value |
|---|---|---|---|---|
| P2WPKH | 3,954,557 | 21,502,474 | 2,148,767 | 25.7% |
| P2SH | 1,050,918 | 5,138,431 | 1,202,287 | 33.0% |
| P2PKH | 3,874,102 | 16,886,320 | 1,160,050 | 26.0% |
| P2WSH | 96,525 | 440,411 | 774,285 | 44.1% |
| All hashed | 8,976,102 | 43,967,636 | 5,285,389 | 29.0% |

P2WPKH and P2PKH alone account for most of the exposed value in the table. In considering what evidence might still be available for recovery, it is useful to include P2WPKH wrapped in P2SH among the single-key forms. In all, these forms account for 4,186,868 BTC (79.2%). The remaining 1,098,521 BTC is behind revealed scripts, mostly multisig, of which the largest category is 3-of-5 in P2WSH, with 453,199 BTC in 13,146 coins.

The exposed value on hashed scripts is also highly concentrated, as [shridlock reported](https://delvingbitcoin.org/t/3197/2). Half of it was on 125 scripts, 90% on 7,081 and 99% on 276,009, whereas 6,487,046 exposed scripts with less than 0.001 BTC each accounted for only 935 BTC in all. Sixty-two scripts held at least 10,000 BTC each and 2,247,281 BTC in all. In his count, shridlock [labels 22 of his 62](https://delvingbitcoin.org/t/2749/48), accounting for 1.23 million BTC, as exchange and broker wallets.

This concentration makes the date of the comparison important. Our figures describe block 978,959, and in the same post shridlock reports that the largest of these addresses, with 248,598 BTC, was subsequently emptied into addresses never spent from, in blocks 979,022 to 979,037. He also reports that a net 296,000 BTC had left the 62 addresses in the 343 blocks following his own snapshot.

Just as a payment to a fresh script can reduce the value exposed by reuse, a payment to an address already spent from can increase it. In the latter case the key or script is public before the payment is received.

### 3.4. Most of this value arrived after the key or script was public

Such receipts have already been observed both in individual transactions and in measurements of the flow of payments. In two weeks of new P2WPKH outputs, [shridlock](https://delvingbitcoin.org/t/2749/48) found that 42% were change to an address spent from in the same transaction and at least 20% went to an address spent from previously. [LearnBitcoin.com](https://delvingbitcoin.org/t/3197/10) gave an example in which a test payment exposed an address hours before a large deposit, and [sorukumar](https://delvingbitcoin.org/t/3228/4) counted subsequent receipts on used one-time locks.

For a migration, the question is how much of the value received after disclosure was still unspent at the time of our snapshot. We therefore compared, for every unspent output exposed by reuse, the block in which it was created with the block in which the corresponding key or script was first published. We kept payments in the same block separate, since these can include change in the very transaction that discloses the key. The percentages are of all unspent value exposed by reuse.

| The coin was created | Coins | BTC | Share of exposed value |
|---|---|---|---|
| Before the first publication | 6,916,390 | 451,265 | 8.5% |
| In the same block | 3,227,209 | 242,789 | 4.6% |
| After it | 33,824,037 | 4,591,335 | 86.9% |

Only 8.5% of the value exposed by reuse was received in blocks preceding the first disclosure. Approximately 87% of the value and 77% of the coins arrived in subsequent blocks, when the key or script was already public. These figures require no assumption about the order of events within the block of disclosure.

Although the blockchain does not tell us who chose the address, wallets and payers can stop adding to this much larger amount received after publication without a change in consensus. For the purpose of recovery, however, we would also like to know how long the address had been in use when the payment was made.

### 3.5. The age of the address

Where the key was disclosed in spending an earlier payment to the same address, even the date of disclosure may be too recent for our purpose. The key was already in use when that earlier payment was made.

We therefore grouped the unspent value on hashed scripts by the year of the first payment to each script. This date is available even for scripts for which we found no publication. These are included under "Not exposed", subject to the limits of our search, so that we can compare the share of the value exposed within each age group.

| Script first paid | Exposed scripts | Exposed BTC | Not exposed BTC | Exposed share of the value |
|---|---|---|---|---|
| 2009 to 2011 | 15,898 | 115,447 | 440,632 | 20.8% |
| 2012 to 2013 | 541,277 | 126,940 | 548,857 | 18.8% |
| 2014 to 2016 | 1,153,725 | 135,298 | 602,827 | 18.3% |
| 2017 to 2019 | 1,467,017 | 1,020,757 | 1,443,149 | 41.4% |
| 2020 to 2022 | 1,950,593 | 939,658 | 1,823,164 | 34.0% |
| 2023 to 2026 | 3,847,592 | 2,947,288 | 8,070,510 | 26.8% |
| All | 8,976,102 | 5,285,389 | 12,929,139 | 29.0% |

If we read down the columns, we find that most of the value in either case is on comparatively recent scripts. Scripts first paid since 2020 account for 73.5% of the exposed value and 76.5% of the remainder.

For the question of derivation it is the other end of the distribution that interests me. Scripts first paid before 2012 accounted for 556,080 BTC, of which 115,447 BTC was exposed. The earlier date allows us to exclude a later method of generating the key even if the disclosure was recent. To find how much exposed value is in this position we still have to include the early payments in which the key appeared in the output itself.

### 3.6. P2PK

In the case of P2PK the public key appears in the output itself, so that we can date its exposure at least as far back as the creation of the coin. To complete the comparison with the earliest hashed scripts we therefore grouped the unspent value by year of creation, giving each year's share of the balance in this output type.

| Output created | P2PK, BTC | Share of P2PK value |
|---|---|---|
| 2009 | 1,071,215.53 | 62.91% |
| 2010 | 575,718.64 | 33.81% |
| 2011 | 43,666.23 | 2.56% |
| 2012 | 9,443.31 | 0.55% |
| 2013 and later | 2,825.09 | 0.17% |
| All | 1,702,868.79 | 100% |

Almost the entire balance thus dates from the earliest years. Of the value in 44,331 outputs, **1,690,600.40 BTC (99.28%)** was created from 2009 to 2011.

For our purpose the sum over this period matters more than the allocation to individual years. We assigned years by block time, whereas [Written in Bitcoin's year table](https://github.com/SpdVpr/written-in-bitcoin-data) (CC BY 4.0) groups creation heights by 1,000 blocks. Its figure for 2009 is 5,950 BTC lower and its figures for 2010 and 2011 together higher by the same amount, so that both the total and the sum for the three years agree exactly.

To compare this early balance with shridlock's count of block rewards, we have to distinguish the date of a payment from its origin. Grouping the same outputs by origin irrespective of year, we found that block rewards account for a very similar amount, 1,691,072.58 BTC (99.31%) in 33,916 outputs.

A comparison of balances at different blocks does not in itself tell us which rewards were spent. Our P2PK balance was 6,650 BTC lower than in shridlock's count 199 blocks earlier, a difference equivalent to 133 early rewards. [He reports](https://delvingbitcoin.org/t/3199/8) that by block 979,094, later than our snapshot, 10,550 BTC in rewards from 2009 and 2010 had moved.

For the cost of moving the remaining coins, we are interested in how often they pay the same key. Of the 37,399 distinct keys, 37,030 had a single unspent output and accounted for 99.97% of the value. The balance on 33,398 keys was exactly 50 BTC each. Thus, for nearly all this early exposed value, grouping payments of this type by key would leave us with a single input to sign for each key.

### 3.7. How many signatures per script

How different is the position for the hashed scripts? A large balance on a script may result from a large payment or from a succession of small payments. The difference matters for the cost of authorizing a migration, since each output to be spent requires an input and we would like to know how often several inputs could be signed together.

We therefore counted the coins on each hashed script at block 978,959, irrespective of exposure. Each coin in the table is one unspent output, so that the columns for scripts and coins give us the counts to compare if we could sign by script instead of by input. The BTC amounts are rounded independently.

| Coins per script | Scripts | Coins | BTC, rounded |
|---|---|---|---|
| 1 | 45,597,010 | 45,597,010 | 5,544,516 |
| 2 to 9 | 5,548,124 | 17,207,107 | 6,634,102 |
| 10 to 99 | 791,283 | 18,625,723 | 4,011,123 |
| 100 to 999 | 51,732 | 12,086,769 | 1,500,191 |
| 1,000 or more | 2,506 | 13,396,845 | 524,597 |
| All | 51,990,655 | 106,913,454 | 18,214,528 |

Most of the coins are on scripts which would supply more than one input. The 6,393,645 scripts concerned constitute only 12.3% of the scripts, yet account for 61,316,444 outputs (57.4%) and 12,670,013 BTC (69.6%). Spending one of the coins can expose the others, although the mere receipt of several payments establishes no exposure.

If we spend the coins together, each input must still satisfy the conditions of the output it spends. The signature hash type determines which parts of the transaction a signature commits to, and a signature for an input may commit to the other inputs without satisfying their spending conditions.

If all the coins on each script could be spent together with one signature, the number of signatures would fall from 106,913,454 to 51,990,655, a reduction of **51.4%**. This calculation disregards transaction limits and multisig requirements, and an OP_CC leaf cannot be added retroactively to today's outputs. The table tells us how often the scripts are the same, leaving open how often a common signature would suffice.

### 3.8. What this says about the groups, and what it cannot

For F, which concerns the subsequent spend, we would have to know which inputs in an actual wallet qualify for the same sweep. A similar difficulty arises in estimating the value covered by each method of recovery. We can count the coins on a script, but the blockchain cannot tell us who owns a coin, what backups exist or what the owner intends to do.

In comparing B and D, for example, disclosure of a public key leaves open whether its derivation can still be proved. We can, however, place bounds on the value to which a method might apply by considering what the date of a payment excludes, what we can establish from a disclosure and what may remain private in its absence.

- **Exposed and older than BIP 32.** Adding the P2PK outputs created from 2009 to 2011 to the exposed hashed coins on scripts first paid in those years gives 1,806,048 BTC, of which 94% is P2PK. A BIP 32 derivation cannot serve as evidence of the original generation of these keys. It was with these coins in mind that I raised the last question of Part 1. Whether there is some other secret behind a key, such as a minikey or a passphrase, is not visible on the blockchain, so that we cannot assign this amount to D.
- **Exposed by reuse.** Even where the date does not exclude a proposed derivation, we can still distinguish payments received in blocks subsequent to publication. Of the 5,285,389 BTC in this category, 3,886,946 BTC was on scripts first paid since 2020 and 4,591,335 BTC was received after publication. A coin can enter each of these counts, since the former dates the script and the latter the payment. A payment to a fresh script can take value out of this category, as happened with the largest address after our snapshot.
- **No publication found.** An address need not be new for the information behind its hash to have remained private. Of the 12,929,139 BTC for which we found no publication of the key or script on Bitcoin under our rules, 440,632 BTC was on scripts first paid before 2012. Provided nothing is spent from the script and the key is not disclosed elsewhere, the information behind the hash can remain private, as in C.

How much of the exposed value is recoverable on the strength of independent evidence remains open. The tool, the second reader, the tables, the queries and all our checks are available in the [exposure census](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration/exposure-census).

-------------------------

jonathanbulkeley | 2026-12-13 16:40:19 UTC | #4

Thanks for the careful survey, and for describing evidence-graded settlement accurately in 1.4. In the terms of your table in 2.2, it covers several groups under one rule. Before the trigger nothing changes (A1). A rescue pre-signed and anchored before the trigger settles at once whoever delivers it (A2). A PACT class is reserved but not yet specified (A3). A commitment made after the trigger, with a declared bound, lets the holder of a still-hidden key commit before revealing it, and the lower bound wins (C). A threshold wallet is covered if its quorum pre-signs a rescue (E). A spend with no evidence goes into an escrow that settles after a challenge window (D). There is no class yet for B.


Regarding carrying the proof compatibly, which 2.5 leaves open, the design puts all evidence in the witness of a separate post-quantum "carrier" input, so legacy inputs keep their witnesses and scriptSigs exactly as today. An earlier layout that put evidence in the legacy witness would have split the chain, and an unmodified Bitcoin Core v32.1 node rejects it. Your simulation also shows a weakness here. The anchored rescue commits to the whole transaction, so a batched rescue fails like your fixed SIGHASH_ALL batch once one owner spends early. Your signed pairs look like the right fix, and the commitment could bind per pair instead.


Your point in 1.4 lands on D: the escrow delays the loss but does not bound it, since an unchallenged escrow settles the whole coin. On the construction you say comes next, the escrow machinery may already do most of what the remainder needs. An escrow's program is the hash of a descriptor that nodes rebuild and check, the 8.5 re-escrow carries its settlement height forward unchanged, and output matching requires exactly the one successor the rule names, so the value cannot be split to multiply an allowance. A remainder output could carry the original balance, script and period count the same way. I haven't specified that, but I'm happy to try it in the prototype if it would help your work.

-------------------------

shridlock | 2026-12-13 17:11:19 UTC | #5

thanks for the scan, and for setting it next to mine. three implementations within 1.5% on the totals is closer than i expected

on 1.4. your example, 1/32 of a coin per 8,064 blocks, gives 53,215 BTC per period over all P2PK. that is 6.6 BTC per block on average, and my line in topic 3199 has 6.5. so both let the coins out at about the same speed

but your limit is per coin, and in the example nothing spreads it inside a period. you call it aggregate pressure. if somebody can sign for every key, the 53,215 can all go in the first hours of each period

you're right that in mine the first tx fixes the whole coin, so a thief who can sign for every key claims them all in the first hours, and an owner who comes after him gets nothing. yours leaves the rest open, then he races the thief for every part

one question, on the owner who only left a commitment. you write the record has to bind before the break. what tells the rule it did? if it's a date, a thief who breaks early gets in under it too. if the earliest one wins, that's jsalser's rule and rule 3 of my line

-------------------------

JamesT | 2026-12-13 18:57:22 UTC | #6

Faycal, your Part 1 mentions QSAVE, here are answers to the questions you raise.

QSAVE starts from your assumption: once a private key can be computed from a public key, the ordinary signature no longer proves who owns a coin. After activation, every spend of an existing coin needs a second proof as well as the signature. There are two kinds:

\- An owner who registered in advance signs with a post-quantum key (SLH-DSA).

\- An owner who did nothing gives a zero-knowledge proof that they hold the wallet seed behind the address.

**Section 1.2** asks that the evidence stay secret while it is used, as well as before. Both proofs do. The seed is never revealed, and the proof is tied to one transaction by its txid, so a copy taken from the mempool fails on any other spend. A watch-only service holding an xpub cannot make the proof, because the proof needs the seed.

**Section 1.4** asks where ownership is lost. A computed key alone cannot spend the coin. The only transaction it can sign moves the whole coin into a protective-recovery output, where the coin stays the owner's. The owner claims it back with either proof, at any time. The rule fixes where the coin goes and who can release it, so the coin is never assigned to anyone and the owner has no deadline.

**Group D**, the owner with only an exposed key, is the hard case, and your two-universe argument shows that nothing on the chain can tell that owner from a thief. QSAVE handles it off the chain. A pool of keyholders releases the coin on evidence of ownership, after a delay, and any one veto holder can pause a release. People make that decision, so the rules of evidence they apply must be public and fixed in advance. That standard is still to be written. The evidence you list in section 1.5 (original generation entropy, a timestamped backup, a minikey) is what it should be built on.

**Limits.** The seed proof covers standard BIP 39 wallets: 64-byte seeds on the BIP 44, 49, 84 and 86 paths. Bitcoin Core's 32-byte seed, minikeys and nonstandard paths like your m/1/83 example are outside it. Those coins use advance registration or recovery.

My question back: of the evidence in section 1.5, which do you think survives in enough wallets to build that standard on?

[Code and drafts](https://github.com/QSAVE/bitcoin-qsave)

-------------------------

Faycal | 2026-12-14 19:35:57 UTC | #7

@shridlock Thank you for checking the arithmetic, and for putting the two rates side by side: 6.6 against 6.5 BTC per block is closer than I expected too.

On the first hours of a period: yes, and that is what the post means by "aggregate pressure" among the disadvantages. The limit in 1.4 is per coin on purpose. It answers what one owner can lose in a period, and it leaves open how much leaves the whole population per block, which is the question your line in topic 3199 answers. I see no conflict between the two: a coin would release at most its fraction per period, and all releases together would fit under a cap per block. We have not modelled the combination yet. A shared allowance per block raises a question of its own, since whoever can sign for many keys can try to fill it, and that question goes into the study the post promises: I will report on it here with the rest. The race you describe remains under both. What the per-coin limit changes is the stake of each round: whoever wins the first one has taken a thirty-second of the coin in the example, and not the coin.

On your question: nothing tells the rule. The chain can order records, but it cannot date an ability, which is why Part 2 lists binding "before the break" as something a common rule would have to obtain and not as something it has. In practice a rule can only fix a cutoff height. A commitment anchored before it protects against someone who became able afterwards. Against someone able before it, either he has simply spent, or two commitments exist for one coin and the earliest wins, which is jsalser's rule and your rule 3, as you say. A commitment rule is therefore as good as its cutoff is early, and for anyone who was early enough the indistinguishability of section 1.3 returns.

-------------------------

Faycal | 2026-12-14 19:48:22 UTC | #8

@JamesT Thank you for answering against the sections directly.

On 1.2 we agree. A proof of the seed that never reveals it and is bound to one transaction is evidence that stays exclusive while it is used, and a watch-only service cannot produce it. That is the first class of the section, and the limits you list (64-byte BIP 39 seeds on the standard paths) mark where it ends.

On 1.4 the two designs part at group D. Under QSAVE the holder of an exposed key alone can move the coin only into recovery, and what releases it is the keyholders' judgment of evidence. For that holder it is a freeze with a human exit. It keeps the coin from a thief, which the rule in 1.4 does not, and it rests entirely on the standard of evidence, which is your question.

The census can say where the value is, not what its holders kept. Of the exposed value older than BIP 32, 1,806,048 BTC, 94% is P2PK, and almost all P2PK value (99.3% by origin) is block rewards. The client of that period generated each key on its own and kept no second secret, so for most of that value I would expect nothing beyond the key itself. Minikeys can be proved, as [the experimental prover](https://github.com/BlockstreamResearch/voleith-minikey) shows, but the population is small. Hidden Taproot internal keys concern recent coins. A backup timestamped independently before a cutoff is the one I would look for, and I know of no measurement of how often it exists. A standard built on the list in 1.5 would therefore release few of the early coins, which is why I looked for a rule that does not need the evidence.

-------------------------

Faycal | 2026-12-14 20:21:24 UTC | #9

@jonathanbulkeley Thank you for mapping the design onto the groups.

On the batched rescue: binding the commitment per pair is what the simulation points to. Each pair commits to one input and the output at the same position, so one owner's early spend removes one pair and leaves the others valid. With the evidence in the carrier, I see no reason the anchored commitment could not be to the pair instead of the transaction.

On the remainder: yes, please. Since the post went up we have run two small exhaustive models of the rule (a dozen units of value, four periods, with fees, splits, a sponsor's input and reorganizations). Nobody else has checked them yet, so treat what follows as a candidate. What survived is close to what you describe:

- the protected coin carries its original cap, ceil(V/N), and nothing else new;
- each protected input has at most one successor, the output at the same position under the same script;
- whatever the input does not return is charged against its cap, fee included, and the charge must be positive;
- the successor cannot be spent again in the same period, the period being read from its confirmation height;
- every other input stays ordinary: a second party's input may pay the fee, and an input such as your carrier fits there.

What failed is as instructive: a cap recomputed from the remainder, a cap per script, a fee left out of the charge, and a charge shared in proportion between two coins.

A prototype in your machinery would be the independent implementation the rule still lacks. The two models and their counterexamples are [in the repository](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration/rate-limit): its page states the rule clause by clause, and one command reruns both.

-------------------------

jonathanbulkeley | 2026-12-15 06:36:32 UTC | #10

[quote="Faycal, post:9, topic:3637"]
A prototype in your machinery would be the independent implementation the rule still lacks. The two models and their counterexamples are [in the repository](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration/rate-limit): its page states the rule clause by clause, and one command reruns both.

[/quote]

@Faycal Thank you. I have now done both, and I would rather report results than plans.

**Per-pair E1.** The anchored commitment can be to the pair, as you suggested. It is now a draft extension of the settlement rule, section 19 of ES8, on a branch of the repository: https://github.com/jonathanbulkeley/pq-settlement/tree/draft/per-pair-e1

Each owner signs SIGHASH_SINGLE|ANYONECANPAY, and the anchored leaf commits to one input and the output at the same position. An early spend removes that owner's pair. The other pairs keep their signed positions, with the evidence in the carrier and a carrier input filling any gap. The same anchored pair can also challenge an E5 escrow, an E3 escrow and a re-escrow during its window. The scope is P2PK and P2PKH for now. Section 19 is a draft and is not part of revision 8.5.

To check compatibility, I ran an 18-step sequence against an unmodified Bitcoin Core v32.1.0 on regtest. It covers ordinary P2PK and P2PKH spends signed 0x83, a batch of P2PK pairs after one owner's early spend, a direct P2PKH pair, and pair challenges of E5, E3 and re-escrow outputs, including one at the last height of the window. Core accepted and mined all 18. The branch includes the raw transactions, blocks and every header of that run, with a standalone checker that recomputes them from the bytes, so the result can be checked without running a node. `run_all.sh` reproduces the rest: 342 tests, the mutation runs, and replayable vectors for the pair rules.

**The remainder rule.** I first reran your models at `70f3021`, and both searches match their records. I then implemented the rule in the prototype from your page, clause by clause, without reusing your code. The five clauses that survived are the rule as written, and each counterexample trace on your page is a test: the failing variants are refused and the surviving rule is admitted. Your carrier clause holds as you state it: the carrier stays an ordinary input, counted once, and it never enlarges a cap. Only a successor needs a new record, its cap, since an original's cap follows from its own amount; nothing has to be marked at activation. So your candidate now has a second implementation that agrees with it, at least on your traces.

The implementation also showed a conflict with the rest of the settlement rule. A release moves the coin to a new outpoint, while the owner's pre-trigger rescue signs the old one. A thief who releases even part of the coin at the trigger therefore orphans the owner's rescue, which would otherwise have challenged the thief's escrow for the whole window. As prototyped, the rule trades the owner's challenge window for a rate limit. I see two ways out: send the released amount to a challengeable escrow and let a successor refer to its original outpoint, or let E1 evidence for a coin spend any of its successors. Both need state or rules that neither draft has. Two smaller points: E3 has to be refused for protected coins, or it bypasses the limit; and with periods aligned to the trigger, a release in the last block of one period and another in the next block take two allowances in two blocks.

Because of that conflict, the remainder implementation is not on the branch yet. I can push it as a separate branch if you would like to read it.

Which of the two directions would you prefer, if either? And would you, or anyone following the thread, be willing to review section 19's settlement and challenge rules? The compatibility evidence is as strong as I can make it alone, but it says nothing about whether the rules are safe.

-------------------------

bruce-104 | 2026-12-15 10:17:53 UTC | #11

Hi Jonathan,

I’m working on PQ wallet recovery, and the separate remainder case caught my attention.

Could the owner’s original approval still protect what’s left after a permitted release, while keeping the recovery destination fixed and preventing a second claim? For an owner who’s offline, having to sign again would defeat the point of approving recovery in advance.

If you’re happy to share the separate remainder branch, I’d like to read it alongside section 19.

Thanks,

Bruce

-------------------------

jonathanbulkeley | 2026-12-15 11:01:23 UTC | #12

@bruce-104  That is the right constraint, and section 19 already meets part of it. A pair challenge uses the owner's anchored SIGHASH_SINGLE|ANYONECANPAY signature as evidence, so the owner does not sign again; it pays the destination the owner signed, and its output cannot exceed the escrowed amount.

What it does not yet do is follow a coin after a release. The release moves the coin to a new outpoint, and the pre-signed pair commits to the old one. The two directions I gave Faycal would both keep the destination fixed without a new signature: send the released amount to a challengeable escrow and let the successor refer to its original outpoint, or let E1 evidence for a coin spend any of its successors. Preventing a second claim is the part neither has worked out yet, since a release can repeat each period.

The remainder implementation is now on its own branch, beside section 19: https://github.com/jonathanbulkeley/pq-settlement/tree/draft/remainder-rule

-------------------------

bruce-104 | 2026-12-15 11:40:37 UTC | #13

Hi @jonathanbulkeley 

I’d start with the challengeable escrow option because it keeps the challenge window. The part I’m still working through is what the owner’s original approval covers once a partial release replaces the original outpoint.

As I read section 19, the approval binds both the amount and the destination. If a release changes the remaining balance, carrying forward the destination alone doesn’t tell us whether the owner authorised recovery of that new amount.

Would the original approval need to explicitly cover the balance left after permitted releases?

Would it be useful if I put together a worked example showing what the owner authorises up front, how the remaining balance is tracked across two partial releases, and what happens if the second release is reorged out?

Thanks,

Bruce

-------------------------

jonathanbulkeley | 2026-12-15 13:20:39 UTC | #14

@bruce-104 Yes, a worked example would help. One way I see it working is that, since the owner's signature commits to U's original outpoint and the output (value and destination), a challenge could gather every release escrow still in its window plus the current successor, and pay exactly the signed output, with no new approval needed. The reorg case is the one I am least sure of. If the second release is reorged out, a challenge that gathered it becomes invalid, but I think the same signature could be presented again over the pieces that remain. 

Thanks,
Jonathan

-------------------------

bruce-104 | 2026-12-15 13:31:27 UTC | #15

Thanks Jonathan.

Here’s a small worked example to check I’ve got it right before starting a runnable example.

The owner signs an authorisation tied to the original outpoint U, paying exactly 100 units to a specified destination. Ignoring fees, and with both release windows still open:

| Chain state | Inputs to the challenge | Total |
|----|----|---:|
| Both releases confirmed | First escrow (10) + second escrow (10) + current successor (80) | 100 |
| Second release reorged out | First escrow (10) + reinstated successor (90) | 100 |

The original challenge is invalid after the reorg: the second escrow and the 80-unit successor no longer exist. But a rebuilt challenge could use the same owner authorisation, since U and the signed payout haven’t changed. That assumes validators can verify that the new inputs are the live pieces of U, with nothing counted twice.

Is that how you see it? If one escrow has already settled, I’d expect the exact 100-unit payout to fail. Fees would also need to come from somewhere other than the signed payout.

Please let me know and I'll start a runnable example.

Thanks,
Bruce

-------------------------

Faycal | 2026-12-15 19:30:38 UTC | #16

@jonathanbulkeley Thank you for doing both, and for the credit in section 19. Rerunning the models and rebuilding the rule from the page is the independent implementation it lacked, and I appreciate that you put the conflict first.

On the conflict. The six clauses in the repository model amounts only, and the page says they establish no recovery path. The post asks for more: its rule keeps any independently established recovery authority available for the remainder. Your prototype is the first place where the two meet, and it shows that the clause on the successor is too weak. A rescue anchored before the trigger is exactly the better evidence the remainder was meant to stay open to, so I would not trade the window for the limit.

That puts me on your first direction, with one observation that I think holds for both. The successor cannot remain a bare P2PK or P2PKH output if evidence is to reach it. The rescue's signature commits to U's outpoint, so a node without the fork rejects it on the successor, and an owner who is away cannot sign again. The successor would have to be an output of escrow form that records U's fields and the cap, released on a key signature that upgraded nodes read as data, as section 19 already reads one in a challenge. That has a cost on my side: the successor leaves the old script, and the fee of a release has to come from another input, which ES4 already asks of an input that escrows. A fee taken from the coin is outside every window.

On the second claim, there is now a small exhaustive model [in the repository](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/migration/rate-limit/with-evidence): one coin of up to four units, windows of up to two periods, one command to rerun it. Nobody else has checked it; a rerun on your side would be welcome. On that grid:

- As prototyped, the owner loses the whole coin once a release is included ahead of the rescue, even at the trigger. With your second direction alone, the owner loses an allowance each period until the evidence is included, and at least one even at the trigger.
- With escrowed releases and a challenge per piece, where each live piece of U (a release escrow inside its window, or the current successor) is paid to the signed destination, the owner loses one allowance for each release whose window had closed before the evidence was included, and nothing when it is included inside the first window. This needs a window at least two blocks longer than a valid challenge can be kept out. A release that lands ahead of a challenge costs nothing, since its escrow is challenged in turn, so in the second row of @bruce-104's table no gathered challenge has to be rebuilt. It would need an allocation rule that section 19 does not have yet, because a piece is smaller than the signed output.
- Gathering with the exact signed payment loses nothing while every piece can still be collected and, when the signed amount is the whole coin, everything once one escrow has settled, which a release placed just ahead of the gathering can force.
- A reorganization that drops a challenge counts as keeping it out, so the window has to cover that as well.

On the two smaller points: I agree that E3 has to be refused for these coins, since a commitment made after the trigger can be made by either claimant. The boundary case is on the page as not covered. Counting P blocks from the successor's own height would remove it, and I have not modelled that.

@bruce-104 Thank you for the worked example; it made the second claim concrete enough to model.

And yes, I will read section 19's settlement and challenge rules and post my notes here.

-------------------------

jonathanbulkeley | 2026-12-15 20:22:52 UTC | #17

[quote="Faycal, post:16, topic:3637"]
And yes, I will read section 19’s settlement and challenge rules and post my notes here.

[/quote]

@Faycal  This is really helpful. Thanks. 

You're right about the successor. As a bare output, the owner's rescue can never reach it, and my gathering idea for @bruce-104 assumed it could. An escrow form that records U and the cap makes sense to me, fee from another input and all.


I reran your check and it matches on my side. One line caught my eye though. When the owner signs less than the whole coin, the per-piece rules pay the destination more than was signed. Perhaps the allocation rule could cap it at the signed amount and treat the rest as fee, as §19 already does?


Looking forward to your notes on §19.

-------------------------

bruce-104 | 2026-12-15 21:30:34 UTC | #18

Hi @jonathanbulkeley 

My worked example only covered the case where the owner had signed for the full 100. If they signed for 75 and 90 is still eligible, I agree that the recovery destination should receive at most 75 in total, not 75 per piece.

Would section 19’s fee treatment apply to the remaining 15 regardless of the order the pieces are recovered, or should the owner explicitly authorise what happens to that surplus? I’d like to add that case to the model and check both recovery orders, plus a reorg between the two claims.

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-15 21:44:58 UTC | #19

I ran the partial-approval case in the model. With 75 signed and two eligible pieces of 10 and 80, the recovery destination received 75 in either order, including after a simulated reorg between claims.

The difference was where the surplus fell. Claiming the 10 first left 15 on the second claim. Claiming the 80 first left 5 on that claim and used up the cap, so claiming the remaining 10 would turn the whole piece into a fee.

Would it make sense to leave that last piece unclaimed unless the original approval explicitly permits spending it as a fee?

Thanks,

Bruce

-------------------------

jonathanbulkeley | 2026-12-16 06:55:56 UTC | #20

[quote="bruce-104, post:19, topic:3637"]
Would it make sense to leave that last piece unclaimed unless the original approval explicitly permits spending it as a fee?

[/quote]

@bruce-104,

Your numbers show the order doesn't change the outcome. 75 to the destination and 15 to fee either way. The only change is which claim the surplus falls on.

I'd claim the last piece rather than leave it. Unclaimed, its escrow settles to whoever made the release, which is usually the thief. The owner has already authorised the fee. Signing 75 against a 100-unit coin under §19 means anything above 75 goes to fee (step 8 of the challenge). So no extra approval seems needed, as long as the destination never receives more than was signed.

The reorg case between claims is a good one to keep in the model. Thanks for adding it.


Jonathan

-------------------------

bruce-104 | 2026-12-16 08:45:24 UTC | #21

**Draft reply to [Jonathan](https://delvingbitcoin.org/t/3637/20)⁠**

Thank @jonathanbulkeley 

I’ll make that fee rule explicit in the worked example and show it to the owner before they sign. For the 100-unit coin, the approval could read:

> You’re authorising a total payment of 75 units to \[recovery address\]. Any amount collected above 75 goes to transaction fees, not back to you. If all 100 units are collected, 25 go to fees. If 90 are collected, 15 go to fees.

In the 10 + 80 example, claiming the 10 first puts all 15 in fees on the second claim. Claiming the 80 first puts 5 in fees on the first claim and the full 10 on the last.

The destination still gets 75 either way. Under that draft section 19 rule, claiming the last piece uses the original approval rather than asking the owner to sign again.

I’ll keep the reorg between claims in the example too, to check that the rebuilt claim respects the same total cap.

Thanks,
Bruce

-------------------------

bruce-104 | 2026-12-16 11:10:19 UTC | #22

Hi,

I’ve added the fee rule to the model.

The reorg check was the useful part. When a claim was removed, its payout and fee were rolled back, and the rebuilt claim used only the allowance left by the surviving claims. Both orders still finished at 75 to the destination and 15 in fees, and a duplicate claim was rejected.

Is there another settlement or reorg case you’d like me to look at?

Thanks,

Bruce

-------------------------

jonathanbulkeley | 2026-12-16 12:26:06 UTC | #23

[quote="bruce-104, post:22, topic:3637"]
Is there another settlement or reorg case you’d like me to look at?

[/quote]

@bruce-104

That's a clean result, and it's good to see the rollback leaves the allowance exactly as the surviving claims left it.

Two cases come to mind if you have time. The first is a reorg that crosses the trigger. When T is set from the first canary header plus d, a reorg that removes that header moves T, so spends that were escrowed would have to be reclassified as ordinary, or the reverse. The second is a reorg at the end of the window, where a challenge and the settlement of the same piece swap order. The challenge should still win if it is confirmed inside W on the surviving chain, and lose if it isn't.

Either one would tell us a lot. Thank you again for all the work on this.:slightly_smiling_face:

-------------------------

Faycal | 2026-12-16 14:51:52 UTC | #24

@jonathanbulkeley Thank you for rerunning it.

Yes, I would cap it, and I agree with your answer to @bruce-104 on the last piece. One caution from the model on how to cap. Capping by the allowance that earlier claims left, which is `C` on the page, makes the claims depend on each other: one challenge changes what the others must pay, so a pending challenge has to be rebuilt, and if the rebuilt one waits a block an escrow can settle in between. `L` caps with no shared record: each escrow records which slice of the coin it holds and pays only the part below the signed amount, with the rest as fee, as section 19 has it. Then even the place where the surplus falls is fixed when the escrow is created, nothing depends on the order of the claims, and on the grid it loses exactly what paying in full loses. It is the one I would take.

The notes on section 19 will follow.

-------------------------

bruce-104 | 2026-12-16 15:25:02 UTC | #25

Hi @jonathanbulkeley  and @Faycal

I ran both reorg cases from [#23](https://delvingbitcoin.org/t/3637/23) and compared the two ways of capping payment from [#24](https://delvingbitcoin.org/t/3637/24).

All results below are from the synthetic recovery model. `d` is the trigger delay, `T` is the activation height, and `D` is the owner’s recovery destination.

| Test | What changed | Result |
|----|----|----|
| Canary reorg (`d = 2`) | First canary moved from height 2 to 4, so `T` moved from 4 to 6. | The escrow created at height 5 and its payout were rolled back. At height 5 on the replacement branch, the bundled spend was invalid and a separate ordinary spend of the same input was valid. Reversing the reorg made the ordinary spend invalid because the bundle was required again. |
| Challenge-window reorg | Switched from a branch with the challenge confirmed at height 8 to one with settlement at height 9. | A challenge first presented at height 9 was too late. Switching back removed the settlement and restored the challenge. |
| Fixed slices ([#22](https://delvingbitcoin.org/t/3637/22)) | Prepared both claims before either confirmed. | Both stayed valid in either order. The 80 paid 75 to `D` and 5 in fees; the 10 went entirely to fees, even when claimed first. **Total: 75 to `D`, 15 in fees, 10 settled separately.** |
| Running allowance ([#22](https://delvingbitcoin.org/t/3637/22)) | Whichever claim confirmed first made the other quote stale. With the 80 first, the stale quote was detected at height 8 and rebuilding took one block. | The remaining 10 settled separately. **Total: 75 to `D`, 5 in fees, 20 settled separately.** |

Fixed slices didn’t change what `D` received in this example. They kept the second prepared claim valid long enough to use it.

I’d favour fixed slices for independently prepared claims. We still need to verify their common origin and that they don’t overlap.

[Model and results available here](https://github.com/bruce-104/bitcoin-legacy-recovery). The tests used synthetic headers and mocked approvals.

Thanks,
Bruce

EDIT: added table

-------------------------

jonathanbulkeley | 2026-12-16 15:23:06 UTC | #26

@Faycal and @bruce-104

This settles it for me: fixed slices. A running allowance would be shared state across escrows, which the design avoids, and Bruce's stale-quote run shows the result. I'll write the slice into the escrow form, with the check that slices share an origin and don't overlap, and fold it into §19.

Bruce, the trigger reorg is a good catch. A bundled spend made just after T can be undone if a reorg moves T, so wallets should wait until T is buried before using it. I'll make that explicit in §7.

Looking forward to the §19 notes.

-------------------------

Faycal | 2026-12-16 20:22:00 UTC | #27

@jonathanbulkeley My notes on section 19, read against v2.4 (`06a0bf41`) as text; I did not run it. v2.3 and v2.4 already settle three things I had written down from the earlier version: one evidence form in both uses, a direct pair funding its own output alone, and the surplus as fee. What is left is one point I think is serious and three small ones.

**A 0x83 signature inside whole-transaction evidence.** `_challenge` checks U's signature with the shared verifier, which now takes 0x83, and checks a committed transaction's carriers for type and form but not for a signature (`es8.py` 1283 to 1305). A 0x83 signature fixes one output. So whoever holds an owner's pair before T, an assembler for instance, can anchor an `ES/commit` leaf over a transaction of their own:

- inputs: U with the owner's scriptSig, and a carrier that need not exist;
- outputs: the owner's out_i at its position, and a second output of U's amount to themselves;
- declared: the carrier's prevout with out_i's script and at least its value, and out_i listed as carrier change.

Once U is escrowed after T, that evidence counts as E1, drops out_i as change and pays the second output, possibly in the escrow's own block. It needs out_i to be of the carrier type, which is the usual rescue destination. I would require SIGHASH_ALL on U in kinds 0x01 and 0x10 and keep 0x83 for kinds 0x04 and 0x12. More generally, "can only be made by someone who could sign for U" holds while the signature stays with the owner until T, and batching is when it does not: with SIGHASH_ALL the holder cannot add an output but could still relabel the destination as change. The other Taproot hash types that 8.5 accepts may deserve the same look; I did not trace that path.

Smaller:

1. In a challenge nLockTime and sequence are hashed and never evaluated, so a pair its owner time-locked can be executed early through an escrow and a challenge. Section 9 says this of whole transactions; section 19 could say it too.
2. "Must verify" in step 5 is not byte-exact yet: the fallback verifier refuses a high S (`secp.py` 187), which consensus accepts for legacy inputs, so two implementations could split on one challenge.
3. Two things for the acceptance list: a direct pair and a challenge in one transaction that try to share an output, which v2.4 now forbids and no test pins; and the per-block total of the position limit, since about 4,300 challenges at the limit fit in a block and hash several hundred megabytes between them.

Found handled: the position binding, SIGHASH_SINGLE with no matching output, OP_CODESEPARATOR, the same pair in two batches and against an E3 escrow and then its re-escrow, heights s-1 and s, and an escrow-form out_i.

I read the serious point in the code twice, a day apart, and may still have misread it. Please tell me where.

-------------------------

jonathanbulkeley | 2026-12-16 20:34:54 UTC | #28

[quote="Faycal, post:27, topic:3637"]
I read the serious point in the code twice, a day apart, and may still have misread it. Please tell me where.

[/quote]

@Faycal You read it right. I reproduced it just now. The assembler's leaf, anchored before T, pays the assembler the full coin and the owner nothing. The relabelling also works on main with SIGHASH_ALL, as you suggested, though there the owner's output only goes to fee.

The root is that a committed transaction's carriers are declared but never verified. I plan to check each carrier's signature against its declared prevout (they sign the BIP341 hash, so a different prevout fails), and to require SIGHASH_ALL on U in whole-transaction evidence, as you propose, keeping 0x83 for 0x04 and 0x12. Your three smaller points are all right too, and I'll fold them in.

Thank you for reading it twice.

-------------------------

jonathanbulkeley | 2026-12-17 05:09:13 UTC | #29

[quote="Faycal, post:27, topic:3637"]
What is left is one point I think is serious and three small ones.

[/quote]

@Faycal Both fixes are in: main `e645986` (revision 8.5.2: committed carriers must verify against their declared prevouts, and U must be signed SIGHASH_ALL in whole-transaction evidence) and `draft/per-pair-e1` `1b30237` (§19 v2.5: low S as part of the evidence form, a per-block budget for challenges, and the lock-time note). Your assembler case is now a test. :grin:

-------------------------

noego | 2026-12-17 07:28:00 UTC | #30

Throwing around some ideas for dealing with p2pk keys in post ECC break.

1. P2PK tranche vault

p2pk's can only spend to 50-100 tranched outputs in an equal amount. first tranche timelocked 10,000 blocks second 15,000, third 20,000 and so on. each tranche can be spent earlier than the defined timelock by paying a penalty, where the reward is only proportional to the time elapsed on each timelock. e.g 3rd tranche 1 BTC 20,000 blocks locktime at block height 1,000,000  0.5 BTC penalty for spending at height 1,010,000

2. Patoshi rate limit

Identify every Patoshi mining run, force him to sign with the top 20 extra-nonce mining output of each mining run to spend any of the UTXO in a mining run.. ignoring some overlapping output area.

3. insecure address storage fee

each block, miners collect 1000-5000 sats from every p2pk output

-------------------------

jonathanbulkeley | 2026-12-17 10:13:30 UTC | #31

[quote="noego, post:30, topic:3637"]
Throwing around some ideas for dealing with p2pk keys in post ECC break.

[/quote]

@noego, these are useful to think about. One question runs through all three however. After a break, the thief holds the same key as the owner, so a rule has to tell them apart or slow them both down.

1. **Tranche vault.** This is close to what @Faycal and @bruce-104 have been exploring here: rate-limited release, now drafted as fixed slices (`draft/escrowed-slices` in pq-settlement). The timelocks slow a thief, but they slow the owner equally. What makes them useful is giving an owner with pre-break evidence a window to reclaim each tranche before it unlocks; the slice draft adds exactly that. The early-spend penalty is interesting. Who should receive it: miners, or the reclaiming owner?
2. **Patoshi rate limit.** After a break, the thief can sign for the other coins in the run as well, so requiring more signatures from the same set doesn't separate them. It would also put an off-chain heuristic, which coins belong to one run, into consensus. That seems hard to get agreement on.
3. **Storage fee.** This charges every P2PK holder from day one, whether or not a break ever happens. It would also change the UTXO set every block, a much larger change than a rule that applies only at spend time.

Let's keep hammering at this. Most are focused on the signature deployment (which is important), but non migrated keys is the next "elephant in the room". https://github.com/jonathanbulkeley/pq-settlement/tree/draft/escrowed-slices

-------------------------

noego | 2026-12-17 13:02:19 UTC | #32

I believe the purpose of these measures first and foremost should be to disincentivize any for-profit attacker. I think even without a pre-break commitment, that if a thief breaks in first they're never guaranteed the full reward if challenged. This would mean the legitimate owners might not recover all their bitcoin, but they can stop a thief from stealing it all.

For all the Bitcoin that goes unclaimed by the Legitimate Owners, I would prefer that Miners take the lion share of the Bitcoin over thieves.

```
The early-spend penalty is interesting. Who should receive it: miners, or the reclaiming owner?
```

Either the miners or a burn address. The idea is that if two Thieves break the same key with no prior commitment by the owner, the second Thief is encouraged to steal from the first, There's only a small chance they might succeed without initiating a bidding war that sees 100% of the remaining bitcoin awarded to miners or burned, but worth a try for an opportunistic thief.

```
 After a break, the thief can sign for the other coins in the run as well, so requiring more signatures from the same set doesn’t separate them. It would also put an off-chain heuristic, which coins belong to one run, into consensus. That seems hard to get agreement on.
```

This particular idea, is addressing the scenario in which many attackers slowly whittle way at all the outputs that match the Patoshi pattern, my assumption is that the legitimate owner the key to any of the UTXO in a particular Patoshi mining run is likely to possess at-least 90% of UTXO that match the pattern. with 10% leeway for miner overlap. But this is technique dependent, for how much work an attacker has to do through targeted attack or amortized.  It's a fair point that we'd never get an agreement on this. but I'd like to explore more Patoshi specific ideas to protect Patoshi's coins. 

My third idea was definitely a bit lazy.

But it’s great to see you’ve put some work into developing an alternative to simply freezing people’s Bitcoin.

-------------------------

jonathanbulkeley | 2026-12-17 16:43:49 UTC | #33

[quote="noego, post:32, topic:3637"]
I believe the purpose of these measures first and foremost should be to disincentivize any for-profit attacker.

[/quote]

That's a fair balance, and it's the same bet I'm making: give owners time and hope most of them act. The part I keep coming back to is that waking up only helps if it happens before the break. After that, the owner and the thief look the same. So I'd be curious how your proposal handles a break that arrives during the window, and what happens to coins that were never touched when the window closes.

-------------------------

