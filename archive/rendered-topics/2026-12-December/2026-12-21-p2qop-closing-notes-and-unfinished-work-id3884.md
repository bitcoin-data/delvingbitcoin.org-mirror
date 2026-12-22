# P2QOP: Closing Notes and Unfinished Work

Connoravila1 | 2026-12-21 13:06:21 UTC | #1

Last week I posted [P2QOP](https://delvingbitcoin.org/t/3650) (Quantum Occluded Pair), a post-quantum output type that keeps secp256k1 for everyday spends and has a hash-based key in the same address. It hasn't gotten the traction I was hoping for and with the holidays coming up and proposals from the December statement due at the end of January, that most likely means it was unsuccessful. I don't want to keep pouring time into it if it isn't going anywhere.

I'd still like the work to be useful, so here's a short summary of what we think we solved, what we didn't, and what we had ideas for. Anyone is welcome to take parts of it.

## What it is

P2QOP is a draft output type with two keys in every address. E is a secp256k1 key for everyday spends. W is a small set of hash-based one-time keys for when secp256k1 can't be trusted. Coins move to it once, and the owner picks which key to use at each spend.

| Spend | vB |
|----|---:|
| Taproot key path, for comparison | 57.50 |
| E | 66.00 |
| W | 126.25 |
| Each further coin at the same address | 41.75 |
| First W spend after restoring from the seed | 375.25 |

## What we think we solved

* A leaked public key no longer exposes coins at rest. E also needs a 16-byte secret that stays on the signing device until the first E spend ([the gate](https://github.com/AvilaLabs/qop/blob/0726749362381856fe06fc5e6c9252a780e36afc/bip/qop.md#the-gate)).
* Nobody has to migrate twice or by a deadline. Both keys are in the address from the start, so switching to W moves no coins and needs no second fork.
* Restoring from the seed alone costs one 375.25 vB spend per address. The restored wallet signs with a [key tied to the current day](https://github.com/AvilaLabs/qop/blob/0726749362381856fe06fc5e6c9252a780e36afc/bip/qop.md#dated-keys), so it needs only the seed and the date, and the calendar lasts about 735,000 years (or billions of years with 125 vB more). This is compare to SHRINCS's stateless signature costs at about 1,500 vB on every spend.
* A one-time key can sign for several coins at the same address. [One signature covers them all](https://github.com/AvilaLabs/qop/blob/0726749362381856fe06fc5e6c9252a780e36afc/bip/qop.md#followers), and each further coin costs 41.75 vB.
* Firmware can't leak a seed through W's signature randomness. W signatures are fully determined by the key and message, so a host can check them.
* Post-quantum multisig and Lightning use [one opcode](https://github.com/AvilaLabs/qop/blob/0726749362381856fe06fc5e6c9252a780e36afc/bip/qop-scripts.md). A 2-of-3 spend is 225 vB and a channel commitment is 244.25 vB.

The gate and the shared signature were both published in some form before us, by Ethan Heilman and billymcbip. The [credits page](https://qop.avilalabs.org/related.html) has the rest.

## What we didn't solve

* There are no xpubs. Watch-only wallets and multisig coordinators have to work from lists of addresses exported by the device.
* An E spend waiting for a block can still be raced if secp256k1 can be broken that quickly.
* After an E spend, coins left at that address or paid to it later are exposed if secp256k1 breaks. Wallets are meant to stop using the address, but nothing in consensus enforces it. (The weekly secret under "What we had ideas for" is our untested fix for this).
* W signing is stateful. The device has to remember which one-time keys it has used.
* One-time keys inside scripts, such as a Lightning channel's, still need their own backup.
* Silent Payments build the output from the receiver's public keys, and a P2QOP address publishes none, so they would need their own design.
* Post-quantum Lightning needs new channel scripts and can't use PTLCs, since hash-based signatures have no adaptor signatures.
* It's a whole new output type, which is a lot to review and adopt.

## What we had ideas for

These are the problems we thought we had a decent way into and most likely won't get to now.

* Address reuse after an E spend. The idea was to replace the fixed secret with a hash chain that has one secret per week. Consensus would ask for the secret from the week the coin was created, or a later one, so an old E spend wouldn't expose coins that arrive in later weeks. We estimate 0 to 0.5 vB. This is on paper only, and we haven't tried to break it yet.
* Needing a new output type. The parts could go into P2MR instead. The gate can be a salt next to the secp256k1 leaf, for about 8 vB and no extra consensus change, and W could come in through an opcode. We worked out sizes for the gate and built nothing.
* E can't be batch verified. Putting the public key back in the witness fixes that, at about 74.5 vB instead of 66. We worked out the size but never specified it.
* Multisig without xpubs. Each cosigner's device exports its keys in batches, and the coordinator builds the addresses from those. It's described in the [wallet draft](https://github.com/AvilaLabs/qop/blob/0726749362381856fe06fc5e6c9252a780e36afc/bip/qop-wallet.md), with no demo.
* The first spend after a restore may be slow on a signing device. We estimated about five minutes and never measured it on real hardware.

## Where everything is

* [Draft BIPs, reference code, test vectors and analysis](https://github.com/AvilaLabs/qop)
* [Bitcoin Core branch](https://github.com/AvilaLabs/bitcoin/tree/qop)
* [Handbook](https://qop.avilalabs.org)

The code is MIT and the BIP texts are BSD-2-Clause, so anyone is free to use any of it. If someone wants to pick up a piece, I'm happy to answer questions about it here, though I'll be slow to reply until January.

Thanks to everyone who read it and asked questions.

Connor

-------------------------

jonathanbulkeley | 2026-12-21 13:23:56 UTC | #2

[quote="Connoravila1, post:1, topic:3884"]
Last week I posted [P2QOP](https://delvingbitcoin.org/t/3650) (Quantum Occluded Pair), a post-quantum output type that keeps secp256k1 for everyday spends and has a hash-based key in the same address. It hasn’t gotten the traction I was hoping for and with the holidays coming up and proposals from the December statement due at the end of January, that most likely means it was unsuccessful. I don’t want to keep pouring time into it if it isn’t going anywhere.

[/quote]

Thanks for writing this up so others can build on it, Connor. The gate is the part I'd most like to see survive. If a leaked public key no longer exposes coins at rest, that changes the exposure numbers for every coin that migrates. I hope some of it makes it into P2MR.

If you're looking for something smaller to pick up now or in the new year, we're trying to get the data on unmigrated coins settled in [this thread](https://delvingbitcoin.org/t/unmigrated-coins-getting-the-data-on-the-table/3834), including why the exposure estimates differ by method. Your eye for exact counts would help a lot there.

-------------------------

