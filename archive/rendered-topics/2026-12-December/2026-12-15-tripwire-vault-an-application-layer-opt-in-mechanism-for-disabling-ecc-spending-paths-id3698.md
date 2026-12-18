# Tripwire Vault - An application-layer, opt-in mechanism for disabling ECC spending paths

light | 2026-12-15 06:23:20 UTC | #1

Having read through the [original email thread](https://gnusha.org/pi/bitcoindev/yHRpA2LEJ2AugT4W2KiWO3ggSims4GuHBkr6rWtE-e1uVC2wh3ZqD4bUDyxXq1iEuPrezhZZeqDoG7uBLNvjbW0sk_UTorI1Pkz6LcKhXRA=@wuille.net/#r) and further discussions here in the forum and elsewhere regarding the idea of an in-consensus Tripwire to both incentivize adoption of a PQC path and head off confiscation debates for post-P2MR ECC-secured UTXOs, I come away unconvinced that an in-consensus Tripwire is desirable.

The pragmatic argument holding me back is that such a tripwire could be *effectively* confiscatory in the situation where ECC is broken, but not economical to attack smaller UTXOs, while simultaneously those UTXOs are uneconomical to spend using a larger PQC signature. The tripwire removes the ability for the user to make their own risk/reward judgement call in this situation.

The philosophical argument holding me back is that I don't believe it is the place of consensus to judge the (in)security of people's spending conditions and react to or otherwise intervene in them. If people want to send all their coins to `OP_TRUE` that is their right and consensus should not stop them.

That said, the idea of Tripwire got me thinking, what if users could opt-in to an application-layer Tripwire-like mechanism, such that if ECC were proven to be broken, the user's ECC spend paths could be disabled? In Part 2 of what has now become a series on ["Things That Have Been Proposed For Consensus That I Like Better As Applications"](https://groups.google.com/g/bitcoindev/c/YQmrRN0aRvE/m/ZoCiQBpPAQAJ), I preset to the forum: Tripwire Vault.

A Tripwire Vault is a P2MR address with three spend paths:

1. SHRINCS-only
2. ECC-only (secp521r1- and/or secp256k1-only)
3. Presigned Tripwire rescue covenant

The user creates the vault as a P2MR address, setting up the "Tripwire rescue" path as a presigned covenant using a SHRINCS key that the user then deletes. Spending using the rescue path requires adding a signature using the private key of a publicly-known NUMS public key, and the presigning ensures that the spend can only go to a SHRINCS-only address that the user controls.

While ECC is assumed secure, the user spends from the vault using the cheaper ECC path. If the private key of the NUMS public key is cracked and published, a watchtower can spend the rescue transaction and sweep the user's funds into the user's SHRINCS-only address. If the Tripwire is triggered but the watchtower fails for whatever reason, the user can fall back to the SHRINCS path to migrate their funds to their SHRINCS-only address.

Even if the user's ECC public keys are shared or leaked to an attacker, as long as either the rescue transaction or the SHRINCS spend migration are confirmed before the attacker can crack the user's ECC private key and confirm their own spend, the funds in the vault are safe.

> Note: Tripwire Vault was designed based on the ["Delving Bitcoin" design](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), as implemented on [SHRINCSnet](https://shrincsnet.com/), sans consensus-level Tripwire.

Here is a diagram for visualizing the spending paths:

![Tripwire_Vault|690x396](upload://dV3e1gL1x3RyLQWKe8lY9EW30NB.png)

-------------------------

