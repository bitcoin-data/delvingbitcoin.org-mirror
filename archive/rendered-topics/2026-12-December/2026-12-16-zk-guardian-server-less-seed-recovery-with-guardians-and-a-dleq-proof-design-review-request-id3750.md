# ZK-Guardian: server-less seed recovery with guardians and a DLEQ proof (design review request)

zkguardian | 2026-12-18 07:41:21 UTC | #1

Hi all. I'm building ZK-Guardian, an open-source (Apache-2.0) prototype for recovering a BIP-39 wallet without a custodian or a server, and I'd value critique of the design before it goes any further.

*Edit (Dec 18): the passphrase-based identity and real-phone guardians are now implemented; see the update in reply #2. Status lines below are from the original post.*

**How this differs from what exists**

| | Who can recover | Owner proven? | Cancel window | Works with |
|---|---|---|---|---|
| SLIP-39 shares | Anyone who gathers 3 shares | No | No | SLIP-39 wallets |
| Company-assisted (custodial key or ID-based share services) | Owner, via the company | The company checks you, often with ID | Depends on provider | That provider's app |
| Miniscript time-locked recovery (e.g. Liana) | A recovery key after the timelock | On-chain spending policy | Yes, until the timelock | Miniscript wallets; coins must sit in that policy |
| ZK-Guardian | 3 of 5 guardians, releasing only to the enrolled owner | Yes: DLEQ proof from a memorized passphrase, no server or ID | 72 h veto from the owner's other devices | Any BIP-39 wallet, off-chain |

Same trust limit as SLIP-39: 3 colluding guardians can still rebuild the secret.

**What it does**

- At setup, the 32-byte BIP-39 entropy is split 3-of-5 with Shamir sharing over GF(2^8). Each guardian holds one sealed share (XChaCha20-Poly1305; account, guardian, index and epoch bound as associated data).
- To recover, the owner proves knowledge of an identity scalar with a Chaum-Pedersen DLEQ proof on ristretto255. The proof is bound to the guardian's single-use challenge, a timestamp and the recovery device's X25519 key, so it can't be replayed or redirected.
- Each guardian tracks a per-(owner, account, epoch) nullifier, spent only when its share is actually released.
- Optional 72-hour time-lock: the owner's other devices can cancel a recovery with an Ed25519 veto key, and cancelling never locks the owner out.
- Keys derive as BIP-86 taproot. A `ZKG_BITCOIN_ONLY` build compiles no other chains (the repo also has optional Ethereum/Solana adapters).

The proof uses ristretto255 rather than secp256k1 because it's prime-order and gives a clean hash-to-group; the wallet keys themselves are standard secp256k1.

**Status, honestly**

- Prototype: regtest/signet only, every adapter refuses mainnet, not audited. Keys use test-network paths (coin type 1).
- Guardians currently run as separate processes on one machine; there is no real guardian network yet.
- The identity source is simulated (an Argon2id-hardened recovery passphrase is next). The optional BIP-39 passphrase isn't supported yet.
- 238 automated checks, a libFuzzer harness over the wire protocol, ASan/UBSan/TSan runs, and a live regtest node accepted a spend from a recovered wallet.
- Disclosure: much of the code and docs were written with an AI assistant. I've reviewed and tested it, but please judge it on the spec and tests, and I'll answer questions myself.

**Known limits**

- 3 colluding guardians can rebuild the secret (true of any 3-of-5 scheme).
- The full secret exists on the setup device and the recovery device. That's the price of staying a plain BIP-39 phrase usable in any wallet.
- Not post-quantum. Shamir is information-theoretic, but the identity proof and the X25519 session keys rely on discrete log. Given the current PQ discussions here, I'd especially value views on which part to replace first.
- Replacing a guardian doesn't revoke its old share; today the advice is to move funds to a new secret.
- Guardian replies aren't signed.

**Questions I'd most like answered**

1. Is the DLEQ transcript complete? Should the account and protocol version be absorbed separately from the domain string?
2. Should shares use SLIP-39 or codex32 encoding for checksums and hardware-wallet interoperability?
3. For Bitcoin, is rebuilding a BIP-39 secret the right goal at all, versus miniscript time-locked recovery paths (as in Liana) or FROST threshold signing?
4. Nullifier spent on release vs. plain rate limits: which rule would you choose?

The byte-exact spec, with security properties and non-goals, is here: https://github.com/zkguardian/zk-guardian/blob/130e3c0f72e7c381f5832815c422da2e5f5768c9/docs/SPEC.md
Code, build steps (Linux/macOS/Windows) and a browser demo with test keys: https://github.com/zkguardian/zk-guardian

Thanks for any criticism, especially the harsh kind.

-------------------------

zkguardian | 2026-12-16 18:38:20 UTC | #2

Update (v0.7): two limitations from the original post are now addressed.

1. Identity is no longer simulated. The owner's proof key is derived from a 6-word recovery passphrase via Argon2id with a per-account salt the guardians serve (unknown accounts get stable fake parameters, so guardians don't reveal who's enrolled). Spec §3.1.
2. Guardians can now run on separate real phones (browser pilot, no server; codes move by copy and paste): https://zkguardian.github.io/zk-guardian/#pilot. Guardian state is not yet encrypted at rest; that's on the roadmap.

Checks are now 258 (C++) plus the JS cross-check. Same caveats: prototype, test networks only, not audited. Most interested in feedback on the passphrase KDF choice and the parameter-serving design.

-------------------------

zkguardian | 2026-12-18 08:34:59 UTC | #3

Update (v0.8): follow-up to the two open items in reply #2.

**1. Recovery passphrases are now generated-only.** The v0.7 strength gate still accepted a person-chosen phrase (24+ characters, 4+ words). That path is removed in both the C++ core and the JS port: only 6+ words from the BIP-39 list (66 bits) are accepted. Reason: anyone who compromises a guardian gets a commitment they can test guesses against offline, and human-chosen sentences don't hold up to that even with Argon2id. Typos are now rejected before key derivation.

**2. Guardian state in the real-phone pilot is encrypted at rest.** Reply #2 said it wasn't yet. It's now AES-256-GCM with a fresh IV per write and the storage name as associated data, under a WebCrypto key generated as non-extractable and kept in IndexedDB. A copied browser profile, backup or sync holds only ciphertext, and v0.7 plain data migrates on first load. It does **not** help against code running in the page or someone using the unlocked phone. A PIN/biometric unlock is the next step there.

New tests cover both (refused phrases; ciphertext at rest, reload, migration), and all C++ and JS suites pass. Commit: https://github.com/zkguardian/zk-guardian/commit/75f69e2. Spec §6.5 and the threat model are updated.

Next on my list: signed guardian replies (per-guardian Ed25519 key pinned at enrollment), then per-account rate limits so an attacker can't fill a guardian's shared challenge budget and block a real recovery.

Same caveats: prototype, test networks only, not audited. The questions in the first post are still open, and criticism is welcome.

-------------------------

