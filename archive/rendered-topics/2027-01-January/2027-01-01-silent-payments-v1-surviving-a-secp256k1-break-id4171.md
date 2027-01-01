# Silent Payments v1: surviving a secp256k1 break

vazertuche | 2027-01-01 00:38:21 UTC | #1

Silent payment addresses publish the receiver's public keys. If secp256k1 ever breaks, anyone holding a v0 address can find every payment made to it and spend the coins. Moving to P2MR alone does not help, because the keys are in the address, not just on chain.
I have drafted a version 1 that survives this. Coins and privacy both hold if secp256k1 falls, and there is a hash-based path for the day all elliptic curves fall. It builds on the [Waystone drafts](https://delvingbitcoin.org/t/waystone-updates/4108/1) and adds no consensus rules of its own. Surviving a break of all curves also needs a later soft fork that disables elliptic-curve-only spending.
**Draft BIP:** [github.com/vazertuche105/bip-silent-payments-v1](https://github.com/vazertuche105/bip-silent-payments-v1/blob/6955a335b6671e8e91eeef875bf4cd677a2a7870/bip-silent-payments-v1.md)

## Why now

* **The threat is no longer only quantum.** December's preprints claim the first sub-exponential classical algorithms for elliptic curve discrete logs. By their authors' own estimates they are impractical at 256 bits, but AI helped find one of them, and nobody knows how fast this will move.
* **v0 is still early.** Every wallet and published address that adopts v0 is one more thing to migrate. I would rather settle a stronger format before v0 is everywhere.
* **The building blocks have arrived.** Waystone brings P2MR, P-521 and SHRINCS. The Wayscript draft names BIP 352 as one reason to include P-521, but the drafts do not define a silent payment address.

## The design in brief

The address carries five keys instead of two: scan and spend keys on secp256k1, scan and spend keys on P-521, and one SHRINCS key. Each payment goes to a P2MR output with two leaves:

* **Leaf A, everyday spending:** secp256k1 and P-521, both required.
* **Leaf B, fallback:** P-521 and SHRINCS, both required, plus a per-payment salt.
  The sender runs the BIP 352 key exchange on both curves and hashes the two results into one shared secret. Every tweak comes from that secret, so finding a payment means breaking both curves.
  Three choices may look odd at first:
* **P-521 in both leaves.** It can be tweaked per payment, so everyday spends stay unlinkable. In the fallback, it protects a signer that reuses SHRINCS state.
* **The salt.** The SHRINCS key is the same in every output. Without a salt, ordinary spends would reveal the same sibling hash and link to each other.
* **A one-time P-521 key.** A sender whose inputs have no P-521 key adds one in an `OP_RETURN`. Anyone can pay a v1 address, whatever coins they hold.

## What it gains

| If this happens | v0 | v1 |
|----|----|----|
| secp256k1 breaks | Coins and privacy lost | Both hold |
| All elliptic curves break | Coins and privacy lost | Coins safe through Leaf B, if a soft fork has disabled Leaf A. Privacy lost |
| A signer reuses SHRINCS state | Does not apply | Coins safe while P-521 holds |

## What it costs

* **Address:** 405 characters instead of 116. Payment links and BIP 353 names hide most of that.
* **Scanning:** about 7 times the CPU time per transaction in early tests, nearly all of it P-521. Tuned code and Frigate-style GPU servers should help, but I have no measurements of either yet.
* **Spending:** about 84 vbytes of witness for an everyday spend, against about 16 for a v0 Taproot spend.
* **Marker:** a payment that needs the one-time key is about 80 vbytes larger and recognizable as v1, though not whose it is.

## Where it stands

This is a preliminary outline, and it depends on the final Waystone BIPs. The draft comes with a Python reference implementation and test vectors. There is no security review yet.
The draft BIP has the full specification, worked cases, known limits and open questions. It also covers light clients, payment names, and hardware wallets with PSBTs and DLEQ proofs.
I would most value feedback on four points:

1. Is the construction sound, especially combining the two key exchanges into one secret?
2. Is it reasonable to rely on a later soft fork to disable elliptic-curve-only spending?
3. Is the scanning cost acceptable for phones, or should remote scanners be the default?
4. Could the P-521 library that Bitcoin adopts include silent payments and DLEQ proofs as optional modules, so hardware wallets need only one library?

## Credits

This stands on BIP 352 by josibake, Ruben Somsen and Sebastian Falbesoner, and on the work of the Waystone and SHRINCS authors. Brandon Black's libsecp521r1 already has a silent payments module on P-521 alone. On this forum, optout independently proposed a fixed SHRINCS key with a salted leaf for HD wallets. The draft has the full credits.
I developed this with help from Claude, an AI model made by Anthropic. It helped with analysis, research, test code and drafting. Please review it with that in mind.

-------------------------

