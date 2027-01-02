# Freeze pre-2011 untouched coins before quantum does it for us

Nohoula | 2027-01-01 13:23:59 UTC | #1

Been thinking about the quantum problem, specifically Satoshi's coins.

Upgrading to quantum-safe addresses works fine for people who are still here. We can move our coins. Satoshi can't, or won't. Same goes for all the other early coins that got lost along the way. Those are sitting in the oldest, most vulnerable addresses there are, and they're exactly what a quantum computer would crack first.

So what if we just draw a line?

Any coin that hasn't moved since before Jan 1, 2011 becomes unspendable after the quantum fork. Not moved. Not reassigned to anybody. Just frozen where it sits, forever.

That's one rule with one date. No list of addresses to blacklist. No voting on whose coins count. No arguing about which ones are really Satoshi's. If it hasn't moved since before 2011, it never moves again.

I don't think this touches anybody active. If you've been holding since 2010 and you still have your keys, you've almost certainly moved your coins at some point in 16 years. New wallet, consolidating, selling a little, something. And even if you haven't, you'd have the whole run-up to the fork to move them once and prove you're still here. Move it or lose it, with plenty of warning.

I know the argument against it. Not your keys, not your coins. If we can freeze Satoshi's coins by vote, then nobody's coins are really safe. I get that, and it's the part I keep going back and forth on.

But look at the other side. If we do nothing, we're leaving a million-plus BTC sitting in old addresses as a prize for whoever builds the first quantum computer strong enough to take them. That's not protecting Satoshi. That's just handing his coins to a thief and letting him dump them on everybody else.

Freezing them doesn't give the coins to anyone. It just takes them off the board. Supply gets a little smaller, the quantum target goes away, and nobody active loses anything.

I'm not married to 2011. Could argue 2010, could argue 2012. 2011 just seems like a clean line for the Satoshi era, since his last coins were mined around mid-2010 and he was gone by the end of that year.

What am I missing?

-------------------------

Jkk | 2027-01-01 14:50:20 UTC | #2

Most won't agree with you, even violently, but I don't understand why, ideologically speaking, going by the white paper, peer to peer cash, there was never a promise of fire and forget.

There will be a generous timeframe to move your coins. Even if you are in jail, I think you can get a leave but you should have left your coins to a custodian if going for more than 5 years in jail.

Even if you go by gold analogy, if you bury it somewhere and they decide to build a datacenter on top then you have to move it, nothing is fire and forget in this world.

If it will be hard thing to settle, arguments are all abstract, principles, social contracts.

-------------------------

LearnBitcoin.com | 2027-01-01 18:57:58 UTC | #3

One thing the data says about a date line: age and exposure are different things.

From the weekly count on ChainQuery (December 27, block 981,799): 5,453,376 BTC sits at addresses whose public key is already on the chain. Only 2,023,164 of that is in coins more than ten years old, and 1,694,346 of those are pay-to-public-key outputs. 2,046,805 BTC of the exposed supply is in coins less than a year old, nearly all of it at reused addresses.

It cuts the other way too. Coins over ten years old add up to 3,626,770 BTC, so about 1.6 million of them sit behind a hash that has never been opened. Until they are spent there is no public key for a quantum computer to work on, and a rule by date would freeze them all the same.

We have not counted the pre-2011 slice by itself. If it is useful here we can: what the line would cover, and how much of it is pay-to-public-key.

https://chainquery.com/reports/quantum-exposure

-------------------------

tux | 2027-01-01 19:35:17 UTC | #4

> they’re exactly what a quantum computer would crack first.

Yes. What’s the problem with that? It’s like a treasure hunt. You will be giving up fungibility and permissionless attributes just to save some coins that, even under your proposal, the original owner would still lose access to.

-------------------------

Jkk | 2027-01-01 19:51:32 UTC | #5

[quote="tux, post:4, topic:4181"]
Yes. What’s the problem with that? It’s like a treasure hunt

[/quote]

I don't want a treasure hunt at my expense. I couldn't care less to reward hackers and quantum companies. Quantum computers same as AI will be used by the rich to empower themselves.

-------------------------

tux | 2027-01-01 20:11:24 UTC | #6

It won't come at your expense. Why do you believe you are entitled to a proportion of the lost coins? Your denominator would still be 21 million, minus some burned coins.

And Bitcoin doesn't care who or what, if anyone, holds the keys. Everyone is welcome to mine, hold, move, or even find lost coins.

-------------------------

Jkk | 2027-01-01 20:31:44 UTC | #7

It will come at my expense because it will crash the price. I don't want any of the coins. I'm ok with giving the frozen coins to the miners, I'm with Satoshi selling. I don't want at all, to reward parties that didn't participate to the network. Is stealing even in the eyes of the law, which was discussed in another thread, you can't claim "legally" money found on the street as yours.

Bitcoin doesn’t care who or what, if anyone, holds the keys as long as the keys are secure. If the keys are not secure, a key loses all meaning, we may as well be playing with internet points. What's property if anyone can take it from you.

Would you agree with a fork, and just let the market decide? People can decide what's more important, security or dormancy. As long as you move your coins none of the btc promises are violated.

-------------------------

tux | 2027-01-01 20:47:27 UTC | #8

> It will come at my expense because it will crash the price. I don’t want any of the coins

First: market price. I don't know, but I can't see a freeze as something the market would welcome. A freeze is something a government would do, not Bitcoin.

But even if the price crashed because "evil corp", who made the actual proof of work (afaik QC doesn't exist yet) to find lost coins, just wants to sell them. What's the difference if the original owner would have sold them?

And you want the coins because saying that there are now 19M instead of 21M is the same as giving all current owners a proportion of those 2M coins. You will be giving up a lot (durability, fungibility, ..) just for some circumstantial collective misery.

Let me be clear: burning is a donation, losing is just temporary until someone finds it again, freezing is stealing.

-------------------------

Jkk | 2027-01-01 21:13:10 UTC | #9

[quote="tux, post:8, topic:4181"]
First: market price. I don’t know, but I can’t see a freeze as something the market would welcome. A freeze is something a government would do, not Bitcoin.

[/quote]

ETH and ETH classic had the same situation. There was a lot of talk, "code is law", they coins were not just frozen but clawed back. The market didn't care for ETH classic.  BTC was even reverted once when a hacker made a lot of coins.

[quote="tux, post:8, topic:4181"]
But even if the price crashed because “evil corp”, who made the actual proof of work (afaik QC doesn’t exist yet) to find lost coins, just wants to sell them. What’s the difference if the original owner would have sold them?

[/quote]

The original **owners** would likely not sell it all, they are btc holders and believers. A corp will be in a legal grey area to sell because they can't claim the coins as their own legally, they can't justify the money, so most likely state actor will dump it all for all its worth, to fund nukes for example, (cough\* NK). They don't care about the market or btc, why do you think Strategy doesn't just dumps it all, because they have skin in the game.

[quote="tux, post:8, topic:4181"]
And you want the coins because saying that there are now 19M instead of 21M is the same as giving all current owners a proportion of those 2M coins. You will be giving up a lot (durability, fungibility, ..) just for some circumstantial collective misery.

[/quote]

Fine, let's give the coins to the miners on a slow schedule, we will be having issues with mining reward being to low in some years. Don't see how you give up fungibility, actually will be worse fungibility wise as buyers will be weary of buying Satoshi's stolen coins. Durability either with a generous migration period how you are giving up that.

[quote="tux, post:8, topic:4181"]
Let me be clear: burning is a donation, losing is just temporary until someone finds it again, freezing is stealing.

[/quote]

"Freezing is stealing" is a reach, they can move the coins. Cracking is for sure is stealing, not just because I say so, in the eyes of the law too. If BTC can't avoid the fate of  2 mil of coins stolen anyway, I would rather have them be "stolen by freezing", them maybe redistribution the miners to keep 21 mil circulating coins.

-------------------------

jonathanbulkeley | 2027-01-01 21:13:43 UTC | #10

[quote="Nohoula, post:1, topic:4181"]
Freezing them doesn’t give the coins to anyone. It just takes them off the board. Supply gets a little smaller, the quantum target goes away, and nobody active loses anything.

[/quote]

A freeze **guarantees** that some owners lose their coins. Freezing coins is not the only option on the table. Several proposals protect exposed coins without making any of them unspendable by rule. I expect this conversation to ramp up over the next few weeks as consensus narrows on a signature scheme.

Hourglass limits how fast legacy coins can move, so a thief is slowed rather than stopped. Paradigm's PACTs and Wandersleb's poison-pill design let owners commit evidence in advance and take a coin back from a later spender. Dryja's Lifeboat and Lifejacket, and conduition's DropKick, protect owners whose keys are still hidden or who can prove how a key was derived. ES8 combines a canary trigger with a challenge window, so every legacy spend still settles, either to the spender or to whoever holds older evidence for the coin.

None of these is free, and each leaves some coins unprotected. What they share is that the protocol keeps judging whether a spend is valid, not who owns the coin. A freeze crosses that line, and for an owner who comes back late it turns a possible loss into a certain one. There is also the option of doing nothing, which freezes nothing and protects no one.

-------------------------

tux | 2027-01-01 21:30:44 UTC | #11

I see your point. I know a lot of people who think like you do, they don't usually understand Bitcoin and "not your keys, not your coins". I don't care about NK, what the nations laws would rule or whatever. The protocol is the law, and whoever signs a message and pays the fee has their blockspace. Who are we to censor a transaction, or to say "oh, your BTC is not valid anymore"?

You are not freezing coins of people who hold Bitcoin. They probably lost them, because if they had just held on to them, they would have moved them before your proposed (hard?) fork. They lost those coins. Let them be found again if ever that happens.

Giving them to miners? What? Even worse. Bitcoin is not at risk because of the lost coins. Don't worry about other people's pockets. Take care of yours and support a soft fork that lets you keep yours safely.

-------------------------

Jkk | 2027-01-01 21:50:52 UTC | #12

[quote="tux, post:11, topic:4181"]
“not your keys, not your coins”

[/quote]

Say this mantra to the people who lost their life savings to on the gold card hack. They had the keys, yet they lost their coins.

[quote="tux, post:11, topic:4181"]
The protocol is the law, and whoever signs a message and pays the fee has their blockspace. Who are we to censor a transaction, or to say “oh, your BTC is not valid anymore”?

[/quote]

I might not understand what btc is but for sure you don't understand what law is. Law is not some divine thing, law is made to serve people not oppress them, when the law doesn't work, the law gets amended.

Who are we to censor, well, we are **who makes the law**. The protocol didn't come to Sathoshi on a stone tablet. Is in our power and right to say, **"These keys are no longer secure move them or you lose them**"

[quote="tux, post:11, topic:4181"]
Giving them to miners? What? Even worse. Bitcoin is not at risk because of the lost coins. Don’t worry about other people’s pockets.

[/quote]

I don't care about miner pockets, I care about network security, is like paying for security. You may not care for NK or thiefs because is not on your moral radar, but I care, and I will vote with my wallet, as in dump on btc "classic" fork and buy on the "secure" fork, in case of a fork. You are free to do the other way around.

-------------------------

Jkk | 2027-01-01 21:58:43 UTC | #13

Ideology aside, practically the miners and the whales will decide which fork wins. If miners will switch forks, there are no blocks or security without them and if Strategy and ETFs starts dumbing on a specific fork, the price will go to zero. The rest will have to follow.

-------------------------

Franky | 2027-01-01 22:07:16 UTC | #14


[quote="Jkk, post:9, topic:4181"]
actually will be worse fungibility wise as buyers will be weary of buying Satoshi’s stolen coins

[/quote]

I saw you make this point elsewhere too:

> @jkk 
> There is even the issue of fungibility, I will personally stop any buying in case of an ecc break or quantum because I might buy Statoshi’s coins and when I try to deposit into coinbase to sell I’m banned because they might think I’m the hacker. I see no one addressing this point.

I think no one is addressing this point because on-chain bitcoin already does not have a fungible history. Coins are traceable back to its origins (the blockchain is public, and every utxo's full ancestor history is permanently readable). Also, this is not a new issue. The infrastructure already used to track other stolen bitcoin is equally relevant here.

If you personally are worried about your coins being compliant with the government's law and not traceable back to an illicit origin, one suggestion is you personally purchase bitcoin from a regulated exchange with AML regulations. These exchanges already do this kind of tracing for stolen coins, and transactions that descend from the Patoshi coins will be particularly obvious to track. The coins you purchase will trace back to a fungible unit from the regulated exchange's pool, making it clear you were not the hacker.

Equally, another user not concerned with compliance can choose not to ID themselves to a regulated exchange.

This concern doesn't appear to be conceptually different from being concerned about receiving coins connected to the OFAC blacklist, proceeds of crime, or other hacks, and this risk has been present throughout bitcoin's entire history. Of course, bitcoin consensus doesn't freeze these illicit outputs or redistribute them to miners either. For parties that are concerned about this for whatever reason (legal obligations, ethics), it's a utxo screening problem that already receives heavy investment and is widely deployed, and the consensus layer doesn't need to solve it.

-------------------------

Jkk | 2027-01-01 23:35:54 UTC | #15

You make a fair point, but while hacking is generally unlawful and all exchanges block such coins, I won't know how an exchange will treat Satoshi's coins.

As I see here too, a lot of people see them as fair game, a treasure hunt, so I can't be sure that one exchange won't send me Satoshi's coins when I withdraw, while another exchange or person won't accept them. I will be left with grey coins, it won't matter that they can be traced to an exchange, which in some cases is not possible to even do so, is a matter of policy.

I do want to point out that one scenario I've read is that the btc institutions and exchanges won't force a freezing fork to not split the community, but they just won't accept Satoshi's coins. Some might accept them, so you will be left with less valuable coins being passed around like a hot potato. A situation no one wants.

I'm not speaking about me personally, I'm saying what a casual buyer might think in a country without access to coinbase, just slow mid size echanges they might be able to even trust.

coindesk.com/markets/2026/12/09/bitcoin-institutions-unlikely-to-lead-quantum-related-coin-freeze-says-privacy-expert

-------------------------

tux | 2027-01-01 22:42:22 UTC | #16

> I might not understand what btc is but for sure you don’t understand what law is. Law is not some divine thing, law is made to serve people not oppress them, when the law doesn’t work, the law gets amended.
> Who are we to censor, well, we are who makes the law. The protocol didn’t come to Sathoshi on a stone tablet. Is in our power and right to say, "These keys are no longer secure move them or you lose them"

Well, I completely disagree.

The law must never change. It's not divine, but it's the set of rules you agreed to when you joined the network. That contract is the address that locks BTC. You have an address, and you always knew that whoever signs a valid transaction can and will have it included permanently in the blockchain. We must respect and enforce that contract. Censorship is always a bad idea there is no good cernsorship.

I agree we need new primitives to get new and strong cryptography which could or couldn't contain a tripwire that only affects those new address types. But I don't agree we should change the rules for whoever agreed to another set of rules.

I prefer immutability. Opening Bitcoin to morality is giving up the core idea of impartiality.

-------------------------

Jkk | 2027-01-01 22:53:19 UTC | #17

There's no contract, there is only the white paper without promises of immutability. You internalized expectations thought marketing and word of mouth, but when you enter the network there is virtually no promise, not even a law, just a community and an existing protocol. How can law must never change, we would be still burning people for witchcraft with this logic.

-------------------------

tux | 2027-01-01 23:07:42 UTC | #18

You don't get it. Bitcoin is not a law that can obligate you to do something or will punish you if you are a bad actor. We do not do that. We don't care who you are and how you got your keys. It's a contract that gives you some rights on the network itself. Your right says "whenever you want to move coins, sign a message that satisfies (whatever the address says)". That's all. No expiration date. You don't like previous stamped contracts in the blockchain, then hard fork it or start your own chain but that's not bitcoin. That's censorcoin, moralcoin, foreverchangingcoin, whatever. But not bitcoin.

-------------------------

Jkk | 2027-01-01 23:20:43 UTC | #19

[quote="tux, post:18, topic:4181"]
You don’t get it. Bitcoin is not a law that can obligate you to do something or will punish you if you are a bad actor. We do not do that. We don’t care who you are and how you got your keys.

[/quote]

I don't get it no but you should speak for yourself. You don't get to say what "We" do and you don't get to say what is "Bitcoin".  If is a contract, well show it to me, where it is this contract? 
No point arguing with you with such absolute ideas, nonetheless, Satashi's coins will either be financially blacklisted or frozen.

-------------------------

shinobi | 2027-01-01 23:27:30 UTC | #20

**This has given me a lot to think about. I'll let you know what my LLMs say when they're done thinking for me.**

-------------------------

tux | 2027-01-02 00:10:04 UTC | #21

> Satashi’s coins will either be financially blacklisted or frozen.

Frozen by the network. I doubt it.

Blacklisted..

By the nodes? I don't think so.

By the miners? Probably but there are still solominers.

By exchanges? Who cares? That's kyc bs.

By governments? Good luck.

-------------------------

Phlebas | 2027-01-02 08:46:46 UTC | #22

[quote="tux, post:16, topic:4181"]
But I don’t agree we should change the rules for whoever agreed to another set of rules.
[/quote]

But did they really agree to those rules.  To me at least they agreed to the rule that if they secured their private keys perfectly the network would protect them.  And fix any bugs that would put this in danger.  If public keys can be turned into private keys, clearly that was not the design goal and is a bug to me.
  
[quote="tux, post:18, topic:4181"]
We don’t care who you are and how you got your keys.
[/quote]

In 2010, Bitcoin fixed the overflow bug and reorged the chain, effectively “stealing” about 184 billion BTC from the hacker. If that was justified, why would freezing vulnerable coins while giving their original owners a way to recover them cross the line?

[quote="tux, post:21, topic:4181"]
Frozen by the network. I doubt it.
[/quote]

I can see a `freezeAndRecoverAsMuchAsPossible` chain becoming the dominant one, with a way for original owners to reclaim their coins where they can prove prior control. I also think the `letQuantumOrAIStealCoins` has merit. If there’s a split, the economic players will decide which chain they treat as Bitcoin, not you or me.

-------------------------

