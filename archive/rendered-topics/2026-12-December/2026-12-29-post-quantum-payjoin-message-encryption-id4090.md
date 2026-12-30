# Post-Quantum Payjoin Message Encryption

bitgould | 2026-12-29 17:30:40 UTC | #1

# Post-Quantum Payjoin Message Encryption for BIP 77

Existing Payjoin protocols are vulnerable to post-quantum harvest-now-decrypt-later attacks. Feeling motivated by [recent](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) [news](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), the Payjoin Dev Kit team decided it was time to improve its defenses. Payjoin is specifically vulnerable to these attacks because the difference between the Original and Payjoin proposal transactions reveals coin ownership that the final transaction alone intentionally does not. Inspired by the [ongoing discussion about post-quantum in the p2p layer](https://groups.google.com/g/bitcoindev/c/n_5WuKVYqwI), we propose nesting ML-KEM-768 inside of the existing secp256k1 HPKE so that the contents remain confidential if either holds. The response from receiver to sender uses PSK exported from the first message's ML-KEM exchange rather than ML-KEM for the second message. A `PQ` URI parameter is added, which signals that `RK` holds a taproot-style tweak commitment to the ML-KEM key which is transported over the existing mailroom infrastructure, which is already being updated to support post-quantum TLS in production. The proposed design was inspired by [discussion at payjoin#680](https://github.com/orgs/payjoin/discussions/680) on the topic. This design is shipped in [`payjoin` 1.4.0](https://crates.io/crates/payjoin/1.4.0) and the bindings built on it, and the [BIP specification update is in progress](https://github.com/bitcoin/bips/pull/2437).

End-to-end authentication continues to rely on classical cryptography because payjoin sessions are short-lived. We opted NOT to wrap the oblivious HTTP layer in ML-KEM and encourage post-quantum TLS for each hop which keeps metadata defenses against the network at large but not a relay that uses modified software to keep logs.

Find more details in the [blog post](https://payjoin.org/blog/2026/12/30/post-quantum-payjoin).

Curious what delving makes of this approach and how was my read on the p2p discussion converging on ML-KEM-768? Our design approach has been, until now, to follow core with regard to cryptographic primitives to keep bitcoin dependencies minimal.

-------------------------

