# Licash: ecash with a unilateral exit to Bitcoin

m0wer | 2026-12-16 14:08:44 UTC | #1

Hi everyone,

For the last few weeks waxwing and I have been working on Licash, an ecash design where each holder can redeem her notes on Bitcoin without the mint's cooperation, and without a soft fork. It builds on Lichen, the bilateral BABE contracts waxwing described here in [Variable payout amounts for BABE](https://delvingbitcoin.org/t/variable-payout-amounts-for-babe-as-applied-to-lichen/2963). There is a working implementation on Mutinynet (hubs, swap providers, an Android app and a CLI), but it hasn't had any external review yet, and we'd be very grateful for criticism from people here before it gets to mainnet.

* Paper: https://github.com/lichenbtc-org/licash/blob/5c81a14307ae131188163e97e212a219792b5b9e/paper/licash.pdf
* Code and docs: https://github.com/lichenbtc-org/licash
* Background on BABE: waxwing's [BABE, explained](https://thimbly.org/blog/babe/) and [Show me the money](https://thimbly.org/blog/show-me-the-money/)

## The main idea

A hub (the mint) issues notes. Alongside them, a user can hold a contract with the hub: an output they both fund and can only spend together, with a presigned transaction graph as in Lichen. The contract has a cap, the most a recovery can pay.

To recover, the holder does not prove her notes are unspent. She publishes a claim listing them, signs each with the note's one-time hold key, and asks for an amount `b`. The claim is paid in full unless the hub shows she is owed less, and the only evidence that counts is something she signed herself (a spend of those notes, or a claim of them in another contract) or the preimage of a lock. If she disagrees with the hub's figure, the hub has to prove it with a Groth16 proof of a statement fixed when the contract opened, verified through BABE.

So the burden of proof sits with the party that keeps the spend log. Some consequences we like:

* Recovery is local: it only involves the holder's notes and her contract. No shared tree, no nullifier set, no chain watching between payments.
* The wallet never proves anything onchain. It signs, and checks the hub's evidence.
* A claim from a stale backup isn't fraud: it's paid exactly what is still unspent, with no penalty.
* Only the holder can start a recovery, so the hub can't force anyone onchain.
* Receiving needs no contract and no liveness. Outputs are derived silent payments style, so a payer only needs your address and you can be paid within a hub while offline. Notes received before a contract existed can still be claimed in it.

## Payments

Notes are keyed-verification anonymous credentials (µCMZ, [Orrù 2024/1552](https://eprint.iacr.org/2024/1552)) over a hidden amount, so a spend works much like WabiSabi: balance and range proofs, and a flat public fee. The hub sees which notes are spent together and when, but not amounts, and can't link a spend to the issuance of its inputs. Issuance proofs are publicly verifiable against the hub's parameters, which is what lets the dispute program check a claimed note.

The tricky part was atomicity. If the hub records Alice's signed spend and then withholds Bob's notes, Alice's notes are gone on evidence she signed herself. So the hub issues Bob's outputs before Alice signs, sealed under `T = tG` with a proof that each seal opens to her outputs, and Alice signs over `T`. To use her signature against her in a dispute, the hub must publish `t` on Bitcoin, which opens Bob's notes. The same rule (publish the secret or pay the refund) gives hash and point locks, which swap providers use to connect hubs to onchain Bitcoin, Lightning and each other. Hubs only issue notes and serve locks; they run no Lightning node.

## Recovery, briefly

1. The holder broadcasts a presigned request carrying one-time signatures on `b` and on a digest `E` of her claim, then publishes the claim itself in a tapscript envelope.
2. If the hub stays silent, she is paid `b`.
3. Otherwise it responds with a lower amount `b'`, publishes onchain any secrets its evidence uses, and shows her the evidence. Her wallet recomputes what the claim is owed, as the hub's program would.
4. If she disagrees she contests, the hub must assert a proof, and she challenges a false one through BABE. A hub that responds and then can't prove loses its reserve.

Payouts use one output per binary digit of the amount, with the one-time signature on `b` or `b'` deciding who takes each (digits below about 500 sats are dropped). The statement is an SP1 program with a Groth16 wrapper: it reads the request, claim, response and disclosure from headers extending a checkpoint, and checks hold signatures, issuance proofs and the evidence. The hub only proves when contested (about 75 s on an RTX 3090). The phone garbles when opening a contract, uploads about 250 MB and keeps only a seed.

---

You can try it on Mutinynet today (instructions in the README). Any feedback, especially ways to break it, is very welcome. Thanks for reading!

---

-------------------------

AdamISZ | 2026-12-16 20:19:20 UTC | #2

Excellent post, thanks @m0wer , I will just add some back-references, though licash itself is kind of a substantial design now and this is just in the background:

Licash is @m0wer 's work mostly, but specifically it came out of a discussion we had in Korea[1] about ways to apply Lichen[2] to L2s. I had other ideas but he (I think correctly) identified that the ecash application was the most immediately practically interesting, and so we jointly decided to call it "licash" for Lichen-based ecash.

Ecash mints where you can't get rugged, and LSPs where your payments are private from the server.

Needless to say we have to give credit to others! BitVM ideas, BABE in particular and also we were made aware that SuperTestnet had had a very similar idea indeed to Lichen much earlier: https://gist.github.com/supertestnet/5f262c632cbcd00348824aad5c289705 . We have discussed it with him and I do think he deserves at least partial credit, there!

[1] bitcoin++ seoul pres. recording: https://www.youtube.com/watch?v=GgidPg8yOho

[2] I wrote about it on the mailing list back in October: https://groups.google.com/g/bitcoindev/c/yZEZ5P1lj5E/m/6ByuRM2mAgAJ (and the follow up post, after I realized that using BABE made for the best instantiation). The main lichen repo has the paper, maybe a little out of date but the main ideas are all there.

-------------------------

