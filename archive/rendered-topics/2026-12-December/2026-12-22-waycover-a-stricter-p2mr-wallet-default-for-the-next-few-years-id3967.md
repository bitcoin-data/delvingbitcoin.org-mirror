# Waycover: a stricter P2MR wallet default for the next few years

oren-z0 | 2026-12-22 21:42:54 UTC | #1

The Waystone and Hashstone proposals both use pay-to-merkle-root, but they seem to disagree on which elliptic curve an ordinary wallet should rely on. Each treats a different curve as sufficient, and offers the other as an option.

[waycover.org](https://waycover.org) stays neutral between those proposals. It asks the people who build wallet apps and hardware wallets to ship a stricter single-signer default than a single elliptic curve, at least until 31 December 2029. That leaves time to assess the risk of using each of the single elliptic curves alone.

We ask wallet developers to agree to the following:

1. In the default P2MR wallet, the everyday leaf should require both a `secp256k1` signature and a `secp521r1` signature (a.k.a. P-521). Each curve has its own private key, derived from the same seed with SHA-256 or SHA-512 domain separation, or from independent seeds.

2. The other leaf should require a SHRINCS signature together with a signature from at least one of the two curves. No other leaf should allow a spend with SHRINCS alone, which is a novel implementation, or with a single curve alone.

3. A weaker single-signer setup is allowed, but before such wallet is created, the app/device must warn the user that the setup is weaker than this default and is not recommended for a large amount.

4. The developers publicly reject a later change to the Bitcoin protocol that would freeze coins stolen because a P2MR method was broken. If users leave their bitcoin behind a single elliptic-curve signature, two elliptic-curve signatures, SHRINCS, or any other configuration, they should not expect a protocol change if their method is cracked.

Waycover is about what an everyday user should see when they open a wallet app, or buy a hardware wallet, and set up the default P2MR wallet with their single seed. Multisig, meaning several signing devices each with its own seed, and custom script-based spending policies are not in this scope. 

The website will list the wallets/apps that agree to the conditions. Until we know more about how serious the recent cryptographic findings are, I hope wallet developers working on a new P2MR implementation will recommend that users set up a strict wallet along the lines above.

If a more established member of the Bitcoin development community wants to take responsibility for maintaining waycover.org, for listing and verifying the wallets that support this default, and for reaching out to more companies to do the same, I will be glad to transfer control of the domain name. Please contact me if you do.

-------------------------

