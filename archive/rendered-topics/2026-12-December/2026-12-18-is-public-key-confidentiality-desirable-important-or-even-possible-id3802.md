# Is public-key confidentiality desirable, important, or even possible?

Jordi | 2026-12-18 15:51:02 UTC | #1

First of all, I would like to thank everyone for the effort being put into developing a proposal that achieves the broadest possible consensus. In the spirit of converging on a well-founded and thoroughly assessed proposal, I would like to steer the discussion towards a specific issue that I believe will help us better understand why one solution may be more appropriate than another.

**Objective:** Since the main disagreement I see regarding the latest proposal concerns the inclusion of a standalone secp256k1 spending leaf, I would like to focus the discussion on the specific point on which the different parties fundamentally disagree.

**Disclaimer:** I have not been able to read everything that has been shared here, so someone may have already raised this issue. If that is the case, feel free to stop reading.

**Claim A:** A standalone secp256k1 leaf should be retained because it can remain usable until secp256k1 is demonstrated to be insecure (Q/AI Day). The argument is that the public key remains protected by a cryptographic hash commitment, provided that it has never been disclosed and that an alternative, secure spending path relying on another signature scheme is available.

**Claim B:** A standalone secp256k1 leaf should not be included because, although its public key appears to be protected by a cryptographic hash commitment, there are numerous scenarios in which users disclose their public keys, thereby undermining this protection.

Therefore, I believe that we should focus our discussion on whether it is desirable, necessary, and technically feasible to keep public keys confidential.

**Important remark:** Please avoid arguments such as "It makes no sense to require public keys to remain private, since their primary purpose is to be public." This argument is not particularly relevant in the context of a transition from existing public-key signature schemes to new ones, especially when considering hybrid proposals in which certain public keys may never need to be disclosed. If the terminology is problematic, simply refer to the private key as the signing key and the public key as the verification key.

What matters is identifying the processes in which public keys are disclosed and evaluating whether this information can remain confidential without compromising the functionality of the ecosystem.

We can distinguish between two different settings: single-user and multi-party scenarios.

In single-user settings public-key exposure mainly arises from the separation between key management, transaction signing and wallet coordination.

The most relevant processes are:

* Watch-only wallets: exporting an xpub to an online device for address derivation and balance monitoring.
* Hardware wallet integration: sharing xpubs and descriptors with wallet management software.
* Address generation: delegating the derivation of receiving and change addresses.
* Personal multisig: exchanging public keys between signing devices and coordinators.
* Wallet synchronisation, backup and recovery: exporting xpubs or descriptors between devices or storage systems.
* Transaction and message signing: revealing public keys through PSBT metadata, scripts or signatures before the corresponding UTXOs are spent.

Most of these exposures result from architectural decisions rather than inherent cryptographic requirements. Consequently, they can largely be mitigated by replacing xpubs with precomputed address sets and adapting signing procedures.

In multi-party settings, public-key exposure mainly arises from the need to delegate wallet functionality, coordinate spending policies and perform collaborative cryptographic operations across independent trust boundaries.

The most relevant processes are:

* Collaborative custody and multisig: exchanging xpubs and descriptors between independent cosigners or custody providers.
* Payment infrastructure: sharing xpubs with payment gateways and e-commerce platforms to generate receiving addresses.
* Financial monitoring: providing xpubs to accounting, portfolio tracking and blockchain monitoring services.
* Collaborative transactions: revealing public keys and signatures during CoinJoin and PayJoin protocols.
* Proof of ownership and reserves: exposing public keys or signatures to demonstrate control over funds.
* Non-interactive payment protocols: exchanging public keys in BIP-47 and Silent Payments to derive payment destinations.
* Collaborative signing protocols: sharing individual or aggregated public keys in MuSig2 and MPC schemes.
* Layer-2 protocols and smart contracts: exposing public keys during channel establishment, state updates and contract execution in Lightning Network, atomic swaps and DLCs.

Operational processes involving address generation and monitoring can generally be adapted using precomputed address sets. However, processes involving public-key aggregation, key agreement or advance signature verification require more substantial cryptographic and protocol redesign.

In my view, this is where we should focus our discussion. Having identified the main scenarios in which public keys are exposed, we should address the following questions:

1. Feasibility: Can we preserve the confidentiality of public keys across all these scenarios without modifying Bitcoin's consensus rules?

2. Limitations: If not, which scenarios are fundamentally incompatible with public-key confidentiality, and which are limited merely by current implementations?

3. Acceptable trade-offs: Are we comfortable foregoing certain functionalities or protocols to achieve protection against long-exposure quantum attacks? What would be the impact on the Bitcoin ecosystem?

4. Infrastructure adaptation: For the scenarios that can be protected, what changes would be required? For example, periodically sharing batches of precomputed addresses rather than exporting an xpub.

* Are these changes technically and economically acceptable?
* How would they affect usability, scalability and interoperability?
* Would the additional operational complexity introduce new vulnerabilities or undermine existing security guarantees?

As an initial assessment, It coiuld be distinguished between three categories of scenarios. First, those that can be readily adapted, such as watch-only wallets, payment gateways and accounting services, where xpubs can be replaced with precomputed address sets. Second, those requiring more substantial modifications, such as multisig, hardware wallets, PSBT and collaborative custody, where preserving public-key confidentiality would require changes to wallet architectures and coordination protocols.

Finally, there are scenarios that are fundamentally incompatible with public-key confidentiality under their current specifications, such as Lightning Network, MuSig2 and Silent Payments. For these, we would need to consider redesigning the underlying protocols, replacing them with alternative solutions, or accepting a certain degree of residual quantum vulnerability.

In conclusion, I believe that the discussion at this stage should focus not on whether to include a standalone secp256k1 spending path, but rather on why it should or should not be included. The arguments supporting either position should be grounded in a thorough analysis of the issues raised above, particularly the feasibility of preserving public-key confidentiality, the infrastructure changes required, and the associated security and functionality trade-offs. Only then can we make a well-founded decision on its inclusion.

-------------------------

