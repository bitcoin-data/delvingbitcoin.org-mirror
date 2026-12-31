# Hiding PQC delegation in EC private keys

moonsettler | 2026-12-14 12:43:32 UTC | #1

## A softer touch for the post-quantum migration period.
We could easily commit, in a succinctly provable way, to a `Q` PQ-pubkey when we are generating a private key. Tripwire in the new output type instead of disabling the EC signature could simply require opening this hidden commitment (same as the taproot tweak) and also signing with `Q`.

### Pros:
* Non-confiscatory (with tripwire)
* Agnostic to how private key entropy is generated
* Good wallet hygene is rewarded
* Very efficient especially with 0 depth script trees
* Bundled SHRINCS is a good fit for this scheme
* Provides the necessary PQ escape hatch without compromising on UX
* Fully composable with the other proposed solutions
* Compatible with larger curves added later (the concept is portable)
* Compatible with opt-in tripwire, but might be less controversial as mandatory

-------------------------

adam3us | 2026-12-31 06:34:19 UTC | #2

yes I proposed this also, what makes it complicated is musig, frost or MPC; and composed musig. in that scenario you would degrade from multisig to single sig, and/or have to expand the verification to support arbitrary composition matching the behind the scenes signers.

-------------------------

