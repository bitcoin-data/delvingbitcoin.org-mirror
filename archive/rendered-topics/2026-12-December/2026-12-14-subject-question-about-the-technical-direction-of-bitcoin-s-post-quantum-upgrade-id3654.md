# Subject: Question About the Technical Direction of Bitcoin’s Post-Quantum Upgrade

mrkkk1999 | 2026-12-14 05:40:28 UTC | #1

**A Sincere Question About Bitcoin’s Post-Quantum Cryptography**

First of all, thank you to all nine developers for your dedication and hard work in helping secure Bitcoin’s future. I truly appreciate the time and effort you are putting into this important challenge.

I have been following the recent discussions about Bitcoin’s post-quantum upgrade with great interest. As someone who cares deeply about Bitcoin’s long-term security, I would sincerely like to ask:

Have you reached any preliminary agreement on which post-quantum cryptographic approach Bitcoin should adopt?

Are you currently leaning toward hash-based signatures such as SHRINCS or SLH-DSA, lattice-based signatures such as ML-DSA, or are several different approaches still being considered?

I completely understand that this is a complex issue and that choosing the right solution requires careful research, discussion, and testing. I am not expecting an immediate or final answer. I would simply be grateful to understand where the discussions currently stand and whether a preferred direction is beginning to emerge.

Thank you again for your contributions to Bitcoin and for taking the time to consider this question. I sincerely hope the community can find a secure, practical, and sustainable solution for Bitcoin’s future.

-------------------------

sipa | 2026-12-14 05:58:16 UTC | #2

https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338

-------------------------

mrkkk1999 | 2026-12-14 09:39:26 UTC | #3

Hello.    Bitcoin’s upgrade for quantum resistance should not be viewed as a one-time search for an algorithm that remains secure forever; rather, it should involve building an architecture that allows for the continuous replacement of cryptographic components. Thank you.

-------------------------

Citrullin | 2026-12-14 14:02:49 UTC | #4

[quote="mrkkk1999, post:1, topic:3654"]
Have you reached any preliminary agreement on which post-quantum cryptographic approach Bitcoin should adopt?
[/quote]

HAHAHAHA :rofl: NO! Which is exactly why it's going to be PQSB, bet? :sweat_smile:
I would prefer to harden it now, but they will probably go on and discuss another 50 different approaches, before they come to the same conclusion I came 10 seconds after this topic popped up. 

The people who actually hold the keys to do the fork aren't even active here rn. They rather observe and migrate to anything that makes them be able to mark the checkbox on their compliance papers as done. They have a hard deadline (EOY 2030) they need to be able to hit, regardless of if and how core feels about this. Their incentives are rather set to even overrule core in this topic, since core rather moves in half a decade steps, but we only got 4 years. Not to mention all the downstream systems that also need to adopt that standard, once the consensus of it actually shipped. In a way this is the wrong place to even ask for a preference really. You would need to go to conferences etc. and ask the compliance managers of all of these large treasury, mining etc. operations. Hope that helped to get more context on how it is actually going.

-------------------------

cykros | 2026-12-16 12:30:06 UTC | #5

Weird characterization on how the upgrade process works as it has absolutely been a conversation focused on here as was linked in an earlier reply.

Bitcoin is P2P, those institutions are no more or less in charge of its direction than anyone else. They're of course free to fork if they don't like where consensus goes, as is anyone else.

-------------------------

Citrullin | 2026-12-16 20:16:07 UTC | #6

[quote="cykros, post:5, topic:3654"]
Bitcoin is P2P, those institutions are no more or less in charge of its direction than anyone else. They’re of course free to fork if they don’t like where consensus goes, as is anyone else.
[/quote]

Good one. When was the last hard fork? Exactly.

-------------------------

cykros | 2026-12-23 14:11:18 UTC | #7

[quote="Citrullin, post:6, topic:3654"]
Good one. When was the last hard fork? Exactly.

[/quote]

October 31 (ECX). Prior to that, mid-August (XBT).

-------------------------

Citrullin | 2026-12-26 10:09:11 UTC | #8

[quote="cykros, post:7, topic:3654"]
October 31 (ECX). Prior to that, mid-August (XBT).
[/quote]

Do we really need to talk about this, or do you also get it by now? 
Any way. Eh, yeah, it's not going to happen. That's fun.
Either way, we already moved on to zk systems any way.
So, whatever, fix that, we do some cross-attestation and we are good.

-------------------------

