# SHRINCS: subaccounts for stateful signatures after a seed restore

sjors | 2026-12-14 12:44:35 UTC | #1

People seem reluctant about stateless signing for SHRINCS. There's also the common suggestion of only using a single static key. I think we should fully embrace stateless signing, and there's no need for key reuse.

A SHRINCS wallet restored from its seed has the keys but not the counters, so it can only sign statelessly: 5,777 bytes per input. As pointed out in an earlier [thread about BIP39 derivation](https://delvingbitcoin.org/t/deriving-shrincs-keys-from-a-bip39-seed-phrase/3583), not only is it expensive to spend existing coins, handing out new addresses also dooms them into the stateless path. Unless the user moves to a new seed, with a new backup. Which is not great UX, especially since most hardware wallets can't have two seeds.

I wrote a draft BIP that lets you keep using one seed. It's similar to the per-device identifier that @jonasnick [proposed in June](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158/21): a restored device draws a random public value and derives its keys from the seed and that value. As @conduition [put it](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158/22), a signer can only be sure nobody signed with a key if it generated the key itself.

* The identifier is two hardened path levels, a "subaccount": `m/360'/coin_type'/account'/g1'/g2'/…`, 62 bits. A device that generated the seed uses `0'/0'`, so a restore from the seed alone still finds everything. A device that got the seed from outside draws its own `g1'/g2'` and signs statefully only for coins there. It signs statelessly everywhere else.
* On-chain backup. Every transaction that spends a coin from outside the device's own subaccount carries a (masked) 12-byte `OP_RETURN` and sends its change to the own subaccount. 
* A wallet only hands out receive addresses of the new subaccount once an announcement has 6 confirmations. It can optionally still receive at `0'/0'`, but should warn the user that this is expensive.

The draft (still mostly vibed): https://git.sprovoost.nl/bips/prs/e0baba4a

My agent is implementing it in Bitcoin Core's wallet, HWI and all the device firmwares - including a [WASM-built Trezor](https://git.sprovoost.nl/trezor-firmware/prs/283a3ae6). It should have [web-based demo](https://nadonet.sprovoost.nl) ready later today.

-------------------------

Connoravila1 | 2026-12-14 17:20:13 UTC | #2

I like that a random identifier means no coordination between devices, and two restores can never collide.

A couple of thoughts:

The restore still pays 5,777 bytes for every old input. A wallet with many small coins at one address could pay that many times over. Would a sighash that lets one stateless signature cover every input from the same key fit here? The restore sweep would then cost one stateless signature per address instead of per coin. We did something similar in P2QOP with a transaction-wide hash type, and OP_CC is the same idea in script.

What is the 12-byte announcement masked with? If it's derived from the seed, a restore can recognize it but an observer can't link it to the wallet, which seems like the property you want. Probably worth saying explicitly in the draft.

Waiting for 6 confirmations before handing out addresses matches what we ended up with too. It seems to be the natural point where a restore elsewhere is guaranteed to see the announcement.

-------------------------

bruce-104 | 2026-12-14 18:08:35 UTC | #3

Hi Connor,

My offline test matched all four announcement vectors in [Sjors’s draft, rev. 14](https://git.sprovoost.nl/bips/prs/e0baba4a), including the mask and outpoint byte order. The mask alone didn’t authenticate the subaccount ID. In the wallet simulation, six confirmations delayed address issuance as intended, but a deeper reorg that removed the only announcement still broke discovery.

Sharing one stateless signature seems worth modelling for inputs under the same key. [The current sighash](https://bips.dev/341/#common-signature-message) commits to the input index, so even those inputs have different digests. A new rule would need to let one signature cover an explicit group without bypassing any input’s spending conditions. For ten inputs under one key, the gross saving would be about `13,000 vB` before group overhead. Ten distinct keys wouldn’t get that saving.

The question I’d test first is how many inputs in a typical restore actually share a key. My [native verifier benchmark](https://delvingbitcoin.org/t/3446/17) gives a per-signature CPU baseline, not a grouped verification result.

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-14 21:50:03 UTC | #4

Following up on my previous comment, I modelled a recovery sweep with 20 inputs across four keys, assuming one stateless signature per same-key group and one announcement per transaction.

| Recovery strategy | Modelled size | Input pairs spent together |
|----|---:|---:|
| One sweep | 7,423 vB | 190 |
| Four separate sweeps | 7,524 vB | 40 |

Separating the groups cost 101 vB in this example. It reduced the number of inputs linked by being spent together, though timing or later consolidation could still link the sweeps.

In a separate synthetic test with unequal payments, assigning the next fresh address to the recovery key holding less value reduced the worst-case share held under one key from 45% to 32.5%, with no change in modelled transaction weight. When payments could arrive again at existing addresses, the worst case was back to 45%. So balancing based on fresh addresses helps in the model, but it doesn’t give a lasting exposure limit.

This is a weight model, not a signing implementation. It assumes a new rule for inputs under the same key, doesn’t aggregate distinct keys and wouldn’t automatically apply to existing outputs.

Does anyone have a representative restore fixture we could use to see how often multiple inputs actually share a key?

Thanks,

Bruce

-------------------------

Connoravila1 | 2026-12-14 22:14:32 UTC | #5

Hey Bruce, I don't have a restore fixture, but I dumped the current UTXO set from my node (dumptxoutset at block 980,190) and wrote a small script to group the coins by scriptPubKey, to get a rough idea. About half of the coins worth over 1,000 sat share a scriptPubKey with at least one other coin. If one signature could cover all the coins under the same scriptPubKey, that works out to around 40% fewer signatures. It's every wallet combined rather than a single restore, so a real fixture could look different, but I hope it helps.

-------------------------

conduition | 2026-12-14 23:28:12 UTC | #6

Hi @sjors, thank you for working on this. Internally and at conferences we've toyed with similar ideas, where a per-wallet random identifier is uploaded or backed up somewhere (in your case, the blockchain) so that a single recovery phrase can recover multiple distinct stateful keys. 

To add to this, I will point out a few things to be wary of:

- The per-device identifier must have sufficient space to avoid collisions. If you expect to create $n$ wallets then you need a wallet identifier space of size roughly $b - 1 + 2 \log_2 n$ bits to get $b$ bits of collision resistance (chance of a collision less than $2^{-b}$). For $n = 2^{20}$ (1 million wallets per seed phrase) you would need 167 bits of identifier space. 62 bits of identifier space seems insufficient unless you are willing to accept a non-negligible probability of a collision and state reuse. 
  - Also BTW no need to bind ourselves to BIP32 key path chunking here, as that will probably not be used for SHRINCS anyway (it's insecure if the xpubs are ever revealed). IMO for safety the wallet ID should be a 256 bit number and then we have nothing to worry about.
- Wallet IDs must be generated by the signer. Wallet IDs from third parties must not be trusted because they could be engineered to force state reuse. This sounds obvious but needs to be kept in mind for hardware wallets and multisig.
- The first wallet that generates the seed phrase can use a special "genesis" identifier (e.g some public constant). This serves as bootstrapping, so that if you have restored on multiple devices and uploaded various wallet IDs, you have a breadcrumb trail to follow between each device when restoring from absolute scratch (just the seed phrase).

Also, somewhat tangentially, note that if you still have the signing/storage device which has the authentic state counters, and the wallet's seed phrase, you can design an E2EE transport protocol which transfers or splits state between devices, so you don't always have to move coins on-chain in order to continue using the stateful signing path. If so, then the stateless path is only ever needed when all signing devices are lost. More discussion here: https://github.com/SHRINCS/shrincs-bip/issues/8

-------------------------

Specter1 | 2026-12-14 23:33:04 UTC | #7

I really like this idea. One thing that worries me though is relying on the device’s RNG for subaccount uniqueness, given some of the entropy issues we’ve seen with wallets over the years.

Say I restore my seed on a hardware wallet, use it for a while, factory-reset it and restore the same seed again. If the RNG is faulty and gives me the same subaccount identifier twice, I could end up signing statefully with the same keys and counters starting from zero again. That’s potentially enough to reuse WOTS+C keys and allow forgeries.

What concerns me more than a random collision in a 62-bit space is a deterministic RNG failure after a factory reset, possibly affecting an entire batch of devices.

Would it make sense to require that:

1. `0'/0'` is always excluded when restoring a seed, regardless of what the RNG returns.
2. Require wallets to check newly generated subaccount identifiers against all previously discovered subaccounts on-chain before enabling stateful signing. This should work across different wallets and hardware manufacturers without relying on any locally stored data from a previous device. The identifier could also be displayed on the device itself for manual verification.

This obviously wouldn’t catch subaccounts that were never announced on-chain, but it should catch at least some RNG failures.

I wonder if we can take this a step further and avoid relying solely on the device’s RNG altogether. Since the proposal already requires an on-chain announcement, could we mix the device’s RNG output with a deterministic input, such as the outpoint of a UTXO being spent in the announcement transaction?

Even if the device’s RNG were completely broken and returned the same value after every factory reset, different outpoints would still provide domain separation between restores. Additional entropy from the host could also be mixed in.

-------------------------

bruce-104 | 2026-12-15 00:22:55 UTC | #8

Hi all,

I’m working on post-quantum wallet recovery, particularly what a wallet can safely do when the seed survives but the original signer and its counters are gone. I’ve been testing output discovery and signing-state recovery separately.

Finding the right coins doesn’t tell you whether it’s safe to sign statefully again.

Connor, the \~40% reduction in signature count is a useful whole-chain baseline. For a restore, I’d compare wallets that use a fresh address each time with wallets that receive repeated payments to the same address. The benefit depends on how many inputs in that wallet can actually share a signature under the proposed rule.

Conduition and Specter1, I’d favour a wide, signer-generated ID and reserve the genesis ID for the original signer. A wider ID reduces accidental collisions when the RNG works, but won’t help if a factory reset causes it to repeat the same output. Mixing in an announcement outpoint could help if it differs between restores, though I haven’t tested that.

In one offline test, four scans with missing history returned the expected number of outputs but the wrong set. In a separate test, I spent the old outputs using stateless signatures and used stateful signing only in a fresh subaccount. I didn’t try to reconstruct the old counter from chain history.

Sjors, would it make sense to specify two separate checks? Six confirmations could gate when the wallet hands out new addresses, while stateful signing would still require the signer to establish that the subaccount ID is fresh. A duplicate-ID scan can help, but even a complete scan can’t find an ID that was never announced.

If freshness can’t be established, I’d keep the signer on the stateless path.

FYI I’ll post a link to the recovery experiment tomorrow, I’m off to bed :yawning_face: 

Thanks,
Bruce

-------------------------

bruce-104 | 2026-12-15 11:30:15 UTC | #9

Hi all,

A quick follow-up on the restore scan.

I reran the checks offline from a clean extraction. All 152 cases with a missing block height were marked incomplete.

In four of those, the scan returned the expected number of outputs but the wrong outpoints. Checking the count alone would have missed that.

The Python and JavaScript scanners agreed, but both read the same synthetic history, so their agreement checks the implementations rather than confirming the history independently.

Here’s a [small runnable example](https://gist.github.com/bruce-104/8ce95e8025eaef3a268cd431c531b8f6) that reproduces the finding with separate synthetic data. It illustrates the coverage check without bundling the original scanners or doing any signing.

Thanks,

Bruce

-------------------------

sjors | 2026-12-15 15:35:00 UTC | #10

**Demo is ready!** There goes two weeks worth of Fable resets :-)

The https://nadonet.sprovoost.nl/#wallet has three spent paths: secp256k1, shrincs and a poor-man's hybrid (2-of-2 multisig). It lets you create a seed and fund it from the faucet. You can then send coins to yourself (same wallet or one in another browser). This uses stateful signatures. You can copy the seed-phrase, wipe the wallet and then import it into a fresh wallet. Then it will use the stateless signature once.

Each transaction links to an explorer tab where you can see the signature, op_return, etc. This all runs a real custom signet, so you can inspect and use it from your own node too.

I suggest using the watch-only mode, which involves the Trezor simulator, see settings.

[quote="Connoravila1, post:2, topic:3666"]
Would a sighash that lets one stateless signature cover every input from the same key fit here?
[/quote]

That's a consensus rule question? If people don't reuse addresses, then such a change wouldn't help. Of course you can't control what other senders do, so it could make sense.

[quote="Connoravila1, post:2, topic:3666"]
What is the 12-byte announcement masked with?
[/quote]

According to my agent: the first 12 bytes of a tagged hash over the account's extended public key and the transaction's first input:

```
plain   = "PQSA" || ser32(g1 + 2^31) || ser32(g2 + 2^31)
mask    = hash_PQSA/mask(P || c || outpoint)[0:12]
payload = plain XOR mask
```

* **`P` and `c`** are the public key and chain code of the BIP 32 node at the account level, `m/360'/coin_type'/account'`.
* **`outpoint`** is the first input of the transaction that carries the announcement.
* **`hash_PQSA/mask`** is a BIP 340-style tagged hash with the tag `PQSA/mask`.

> because the outpoint differs per transaction, two announcements of the same subaccount can't be linked.

That should also resolve:

[quote="Specter1, post:7, topic:3666"]
relying on the device’s RNG for subaccount uniqueness
[/quote]


Connor wrote:

[quote="Connoravila1, post:2, topic:3666"]
Waiting for 6 confirmations before handing out addresses matches what we ended up with too. It seems to be the natural point where a restore elsewhere is guaranteed to see the announcement.
[/quote]

In the Ledger UI (not part of the web prototype) that I vibe coded, when you register the BIP388 policy, it tells you to write the two derivation steps down next to your seed. Since the device can't know that the transaction was broadcast and confirmed.

[quote="conduition, post:6, topic:3666"]
* 62 bits of identifier space seems insufficient
[/quote]

I need to think about that more, but the trade-off is the above: malicious software on the computer could trick the user into "hiding" their coins on a new account that they can't find. Even the 62 bits in my design is too much to brute-force. And having to write down too many characters tends to just not happen.

*Update 2026-12-15:* I added a footnote that for systems with very frequent automated recovery, more derivation levels should be added.

[quote="conduition, post:6, topic:3666"]
* The first wallet that generates the seed phrase can use a special “genesis” identifier
[/quote]


In my hardware wallet firmware, and Bitcoin Core hot wallet, prototypes so far the wallet remembers that _it_ generated the seed. Only then does it treat `0'/0'` as its own (stateful).

[quote="conduition, post:6, topic:3666"]
you can design an E2EE transport protocol which transfers or splits state between devices
[/quote]

That seems fine for very advanced users, but also easy to do wrong? The demo uses it under the hood to magically beam counters between the hot wallet and Trezor simulator when toggling watch-only mode.

-------------------------

bruce-104 | 2026-12-15 12:47:24 UTC | #11

Hi @sjors 

Is there a fixed Nadonet restore fixture you’re happy to share, with the expected outpoints before and after the sweep? 

I’d like to check independently that a fresh restore finds the exact outputs, not just the right count or balance.

Thanks,

Bruce

-------------------------

sjors | 2026-12-15 13:04:55 UTC | #12

@bruce-104 it's unclear to me what you're trying to achieve here. Nadonet is just a demo signet, and as the site points out, it can get wiped at any moment - which also clears the browser wallet seeds. If you're trying to perform some sort of analysis, it's better to deploy it on regtest on your own machine.

It's also more clear if you can quote things your agent is saying, so we can distinguish it from your own words.

-------------------------

bruce-104 | 2026-12-15 13:37:47 UTC | #13

Thanks @sjors.  I missed that Nadonet itself can be reset. I wanted to check that a seed-only restore finds the exact same outputs, not just the same balance. I’ll do that on local regtest instead.

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-15 14:11:54 UTC | #14

Hi @sjors 

Ran it on local regtest and both runs found all seven expected outpoints and amounts, including outputs in announced subaccounts.

Thanks,

Bruce

-------------------------

conduition | 2026-12-15 17:49:13 UTC | #15

[quote="sjors, post:10, topic:3666"]
That seems fine for very advanced users, but also easy to do wrong? The demo uses it under the hood to magically beam counters between the hot wallet and Trezor simulator when toggling watch-only mode.
[/quote]

Yes, super sketch if done incorrectly. I had pictured it'd be hidden from the user, probably over an E2EE network/bluetooth/USB tunnel. MITM is not a concern because both devices have a shared secret (the seed phrase) available which the user has to input anyway, so you can use symmetric authenticated encryption. 

The handoff has a bit of a byzantine-general problem going on, where if the final message is dropped, there can be consequences. The device that is _surrendering_ its state has to delete its state, and then send a final ACK message saying "i have deleted my copy of the state". The _receiving_ device can't start using the stateful path until it receives that message. 

But aside from that it's totally doable. Would be worth someone's time drafting a spec for that so that wallets can interoperate

-------------------------

bruce-104 | 2026-12-15 18:32:24 UTC | #16

Hi @conduition,

If the final ACK gets lost, could the sender keep a receipt for that specific handoff so it can resend the same ACK after a restart, without keeping the signing state?

I asked my agent to model this offline. The sender wrote a durable record that it had given up signing authority. I haven't tested secure deletion, Nadonet or the Trezor simulator.

> With the ACK withheld, the receiver refused the same stateful signing request before and after restart. It never reserved a leaf or called the signing function. The sender stayed disabled too.
>
> In a separate control, the matching ACK enabled the receiver once. After it signed and restarted, receiving the same ACK again left the counter unchanged.

I’ve got a small offline replay of the traces and signatures if useful.

Thanks,
Bruce

-------------------------

conduition | 2026-12-15 21:55:54 UTC | #17

As long as the sender deletes their state *before* sending the ACK, and as long as the receives does not use the stateful path until receiving it, that should be OK. What would be dangerous would be if the sender were to continue using the stateful path _after_ attempting (and failing) to surrender it. This is just my gut instinct though, haven't spent enough cycles on it

-------------------------

bruce-104 | 2026-12-15 23:27:29 UTC | #18

Hi @conduition,

In my model, the sender refused stateful signing after both its local state and witness rolled back, as long as an independent retirement record survived. Missing or unverifiable evidence also led to refusal.

If every copy silently rolls back, the ACK alone can’t distinguish that from the original state.

Would you require an independent retirement record before allowing same-key stateful signing after a restore?

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-16 11:09:03 UTC | #19

Hi,

I added a restart check to the handoff model.

When the receiving side retained its last confirmed checkpoint, it refused 14 older authenticated observations, including cases where the sources agreed. It also recovered four lost replies after the checkpoint was committed.

If the receiving side and the other records all roll back together, it still can’t establish freshness. I’d keep stateful signing disabled in that case.

If there’s a specific handoff or restore case you’d like me to check, I’d be happy to look at it.

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-16 15:49:16 UTC | #20

Hi all,

Following up on the restore scan.

I asked my agent to follow up on the restore scan and see whether the wallet could actually spend the recovered outputs after losing its signing state.

> Both restores used the same seed and chain history. The original wallet template found both subaccount announcements but none of the 14 funded outputs, because it built different script trees. With the matching policy, the restore found all 14 exact outpoints and amounts. It then spent all seven SHRINCS outputs through the stateless leaf without an ECC signature or a restored counter. The research node verified all seven signatures, and the transaction reached six confirmations.

What stood out to me was that the restore could find the right subaccounts and still miss every coin. If a wallet allows different script policies, I’d keep a versioned copy of the policy with the seed so another wallet knows how to rebuild the same scripts and what to scan. Finding the coins still doesn’t tell the signer which stateful index is safe to use.

This was a separate synthetic regtest fixture on a fork with SHRINCS verification enabled. It doesn’t mean the original wallet needs extra backup data when the restore already knows the policy.

I’d be interested in what needs to be standardised so a second wallet can recover the same outputs.

Thanks,
Bruce

-------------------------

bruce-104 | 2026-12-16 22:14:27 UTC | #21

I asked my agent to follow up on what a watch-only wallet actually needs to pass to an offline recovery signer. This was a separate two-input regtest case on Sjors’s prototype, using the Schnorr recovery leaf, not the seven SHRINCS spends above.

> Both PSBT v0 and v2 signed and finalised with the same three pieces of data per input: the previous output’s amount and script, the recovery leaf script and its control block, and the recovery key’s derivation details. The offline signer had only the recovery keys and no block history. It didn’t need the full script tree or the normal spending key. Both formats produced the same transaction ID, and the spend reached six confirmations on regtest.

That gives us a concrete set of fields to test in a second wallet. The prototype reuses the BIP 371 fields for the leaf and key derivation, but this doesn’t establish a standard P2MR PSBT format or show that another wallet can already sign it.

Thanks,
Bruce

-------------------------

bruce-104 | 2026-12-17 12:43:30 UTC | #22

I tried restoring the same six funded outputs in a second wallet, using Ark-0’s provisional `tmr()` descriptors. The older policy gave me the same three outpoints, including after reopening the wallet. I couldn’t reproduce the newer policy with the descriptor syntax I tested. Its timelocked leaf uses `CSV DROP`, but the Miniscript expression compiled to `CSV VERIFY`. That changed the script commitment and gave me different addresses.

Importing the exact scripts separately as watch-only recovered all six outpoints, totalling 6,950,560 sats. So I’d check that a backup can reproduce the exact scripts for both the old and current policies, not just that the second wallet accepts a descriptor. No spending or PQ signing was tested here.

The [regtest replay and expected outpoints](https://github.com/bruce-104/shrincs-p2mr-benchmark/tree/bb47b02eec6190f3b081719b66aad117ff35e279/p2mr-wallet-restore-replay) are here if anyone wants to reproduce it.

Thanks,
Bruce

-------------------------

oren-z0 | 2026-12-18 12:06:37 UTC | #23

Why can't we rely on the outpoint alone, without any randomness? Only because two wallets might try to recover the same seed at the same time, thus creating the same recovery transaction with the same OP_RETURN?

I think it's a reasonable requirement, and would also allow to create the same mechanism without OP_RETURNs at all - by assuming that every wallet transaction (with stateless SHRINCS) from the known accounts may be a "new subaccount announcement" transaction, and checking if the receiving address belongs to the expected subaccount derivation path.

-------------------------

bruce-104 | 2026-12-18 17:47:34 UTC | #24

I tried the spent-outpoint idea on regtest, using mock scripts to isolate discovery from signing. With no `OP_RETURN`, the wallet found the same two unspent outputs as a full scan by fetching 4 of the 10 blocks in the test window. The key was updating the scripts it looked for as it found each new subaccount. Scanning only for the original scripts missed both outputs.

When I withheld a block the filter matched, the scan reported the restore as incomplete.

So the marker may not be necessary for discovery, but the wallet still needs access to the matching historical blocks. This doesn’t answer which device should resume stateful signing.

Thanks,

Bruce

-------------------------

sjors | 2026-12-21 07:15:06 UTC | #25

[quote="oren-z0, post:23, topic:3666"]
Why can’t we rely on the outpoint alone, without any randomness? Only because two wallets might try to recover the same seed at the same time, thus creating the same recovery transaction with the same OP_RETURN?
[/quote]

It's mainly to reprotect against replay. But if you were to rely on the outpoint alone, you also need to make sure you have your full transaction history recovered before deciding what account to use next. Otherwise it becomes a mess the next time you need to recover.

-------------------------

oren-z0 | 2026-12-21 09:32:50 UTC | #26

I don't understand. To create a new account you pick a UTXO and use it to calculate the new account-index (or sequence of indexes, to avoid collisions). Then you sign a transaction that spends the UTXO into the first address of that new account, and wait for 6 confirmations. If the UTXO was already spent, the transaction will not confirm.

If the transaction did not confirm because of low fee, you can still RBF it (with stateless SHRINCS). It will still be from the same outpoint to the same first address.

-------------------------

sjors | 2026-12-21 11:58:35 UTC | #27

> you pick a UTXO

How do decide which one? How do you know which UTXO you picked when recovering a second time? You quickly end up with a large brute force search against every past UTXO, which you might not have the complete list of, multiplied by the gap limit you picked, and each address to search must be derived by a potentially slow hardware wallet.

-------------------------

oren-z0 | 2026-12-21 12:56:16 UTC | #28

You only need to go over the stateless SHRINCS transactions.

Even if it was a stateful transaction, the marker that this transaction might be an account-creation could have been inside nLocktime lower bytes or nSequence - and without any RNG.

For privacy reasons, I would prefer that wallets wouldn't scream "Recovery" via OP_RETURNs.

-------------------------

conduition | 2026-12-28 23:50:57 UTC | #29

[quote="bruce-104, post:18, topic:3666"]
Would you require an independent retirement record before allowing same-key stateful signing after a restore?
[/quote]

Not sure what this means. The sender has to delete their state (or otherwise mark the stateful path as unusable), and only once that deletion is permanently committed in durable storage, send the final ACK. If the durable storage fails (rolls back) security is compromised.

-------------------------

