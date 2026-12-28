# SoK: Waystone, Hashcover, and HSM support

arbedout | 2026-12-19 19:33:59 UTC | #1

Hello all,

In July of 2025, James O'Bierne and Sjors Provoost had the following exchange on the bitcoin-dev mailing list (retrievable at https://groups.google.com/g/bitcoindev/c/5wLThgegha4/m/HnH4UL9-AQAJ) :

> jamesob:
>
> > One concrete impediment to Taproot adoption among custodians is the lack
> > of native HSM support for the Schnorr signature scheme. It's reasonable
> > to believe that some already-deployed HSM contexts may never get to
> > Taprootability.
>
> sjorstr:
>
> I find it worrying that companies claiming to build military grade ultra secure hardware, that are used protect hundred of billions of dollars, have refused to implement Schnorr signatures for 5+ years now.
>
> It also means they can't support MuSig2 and instead have to use ECDSA signature aggregation. They also can't support script path spending, which isn't great for privacy.
> I guess we'll have to wait until enough other crypto chains migrate to Schnorr so there's enough trade volume to justify paying an engineer to spend two weeks fixing this firmware.

\~18 months after this discussion, and over five years since Taproot activated, the below table represents the current state of play for BIP340 support in common HSMs, as far as I can tell from available documentation, in terms of support of Segwit v0 vs Taproot (note: not just Schnorr signatures, but specifically BIP340 compatible Schnorr):

| Vendor / HSM | secp256k1 ECDSA | Schnorr | BIP340 Schnorr | Best evidence | Technical documentation |
|----|----|----|----|----|----|
| Securosys Primus | Yes | Yes | Yes (firmware 3.2.2+) | [Blockrise deployment](https://www.blockrise.com/en/resources/case-study-building-cryptographic-control-from-day-one-blockrise-and-securosys), [Ripple Custody](https://docs.ripple.com/products/custody/deployment/integrate-kms/on-premise-hsm/securosys-primus) | [Supported algorithms](https://docs.securosys.com/primus-hsm/Overview/algorithms_and_functions/v3.x/) |
| Entrust nShield | Yes | — | — | [Gem Bitcoin wallet deployment](https://www.entrust.com/ja/blog/2015/01/bitcoin-steps-up-to-bank-grade-security) | [nShield 5c algorithms](https://www.entrust.com/products/hsm/nshield-5c) |
| Thales Luna / ProtectServer | Yes | Custom | Custom (ProtectServer) | [HKVAX deployment](https://cpl.thalesgroup.com/resources/data-security/hkvax-digital-asset-security-luna-hsm-case-study), [Taurus integration](https://cpl.thalesgroup.com/partners/taurus-sa) | [Luna firmware](https://www.thalesdocs.com/gphsm/luna/7/docs/pci/Content/CRN/Luna/firmware/7-9-2.htm), [Third-party BIP340 implementation](https://808bits.com/articles/thales-protectserver-fm-zig/) |
| Utimaco CryptoServer / BlockSafe | Yes | — | — | [Ripple Custody integration](https://docs.ripple.com/products/custody/deployment/integrate-kms/on-premise-hsm/blocksafe) | [Blockchain Protect](https://utimaco.com/data-protection/gp-hsm/application-package/blockchain-protect), [Besu signing integration](https://github.com/besu-eth/besu-hsm-plugin/blob/b4989e7844fec9c1434a46b09bd20e07d0855c00/docs/utimaco/README.md) |
| DINAMO Networks | Yes | Yes | Yes | [Taurus integration](https://www.taurushq.com/blog/taurus-integrates-dinamo-networks-hsms-enabling-brazilian-banks-to-launch-secure-digital-asset-custody-in-as-little-as-10-days/) | [Blockchain algorithms](https://en.docs.dinamonetworks.io/hsm/arch/blockchain/) |
| Kryptus kNET | Yes | — | — | [Mercado Bitcoin / Bitrust deployment](https://www.bloomberglinea.com.br/2022/01/04/controladora-do-mercado-bitcoin-inicia-operacao-de-custodiante-digital/) | [NIST security policy](https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp3614.pdf) |
| IBM Crypto Express / EP11 | Yes | Yes (EC-SDSA) | — | [Ripple Custody integration](https://docs.ripple.com/products/custody/v1.26/get-started/deployment/supported-kms/ibm) | [IBM-specific signing mechanisms](https://www.ibm.com/docs/en/linux-on-systems?topic=opencryptoki-specific-mechanisms), [ECDSA documentation](https://www.ibm.com/docs/en/linux-on-systems?topic=signatures-digital-signature-generate-csnddsg) |
| Ledger Enterprise HSM | Yes | — | — | [Enterprise custody HSM](https://www.ledger.com/blog-ledger-enterprise-hsm-on-premise) | [Enterprise cryptographic capabilities](https://enterprise.ledger.com/news/why-the-nsas-post-quantum-guidance-matters-when-choosing-custody-technology-what-to-ask-your-vendor) |
| Fortanix DSM | Yes | — | — | [Kaleido Custody integration](https://www.kaleido.io/product/custody), [Custodial wallet solution](https://www.fortanix.com/resources/solution-briefs/fortanix-custodial-warm-wallet) | [PKCS#11 documentation](https://support.fortanix.com/docs/fortanix-dsm-clients-pkcs11-library) |
| AWS CloudHSM | Yes | — | — | [Kaleido Custody integration](https://www.kaleido.io/product/custody) | [Supported key types](https://docs.aws.amazon.com/cloudhsm/latest/userguide/pkcs11-key-types.html), [ECDSA signing](https://docs.aws.amazon.com/cloudhsm/latest/userguide/openssl-key-types.html) |
| Google Cloud HSM | Yes | — | — | [Everstake deployment](https://everstake.com/resources/blog/everstakes-migrated-to-a-new-tezos-baker-infrastructure), [Kaleido Custody integration](https://www.kaleido.io/product/custody) | [Supported algorithms](https://docs.cloud.google.com/kms/docs/algorithms) |
| Microsoft Azure Key Vault / Managed HSM | Yes | — | — | [Kaleido Custody integration](https://www.kaleido.io/product/custody) | [Managed HSM algorithms](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/about-keys-details) |
| Yubico YubiHSM 2 | Yes | — | — | [Everstake deployment](https://everstake.com/resources/blog/everstakes-migrated-to-a-new-tezos-baker-infrastructure) | [Supported algorithms](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-core-concepts.html) |

(Note: I compiled this list as part of market research for Sigbash; a clanker formattted it but I'm responsible for the links and the data, yell at me if I got it wrong please.)

My own experience to date in working with large Bitcoin custodians trying to integrate a Taproot-only cosigner has led me to believe that:

a) this state of play isn't changing any time soon - there are very few HSMs that support BIP340 compatible Schnorr out of the box (and anecdotally, afaict none of them support MuSig2);

and

b) given the recent push to support a new output type, it may *never* happen - preparing for a migration to a PQ output type will certainly take precedent over adding support for Taproot (beyond sending to P2TR addresses), and so custodians and institutions that rely on HSMs without BIP340-compatible Schnorr support today will most likely 'leapfrog' Taproot entirely.

This brings me to a snippet from the recent 'Design for a Bitcoin cryptograph upgrade' thread, just this past week:

[quote="rijndael, post:16, topic:3338"]
on the HSM point, is there a shipping HSM that can sign for the stateless path today? SHRINCS uses a parameter set outside the ones in FIPS 205. if the API lets you pick a parameter set from an enum, what do you pass it? i buy that vendors can reuse a lot of their implementation, but “allowing post-quantum HSMs to sign Bitcoin transactions” reads to me like that works today.

[/quote]

[quote="conduition, post:42, topic:3338"]
This is correct: HSMs and other implementations of SLH-DSA would need to support a custom parameter set to sign stateless SHRINCS. We were planning to do some research and contact hardware vendors to determine how plausible this would be, but then the NSA announcement happened :melting_face:

[/quote]


This feels like a little bit of history repeating.

In order to avoid finding ourselves in the same situation - that is, custodians and large holders dependent on HSMs for operational or regulatory reasons either rolling their own proprietary solutions or avoiding migrating to a new output type altogether - I've put together a brief list of the same HSMs to see what they currently support. Here's the table for SLH-DSA/SHRINCS support:

| Vendor / HSM | SLH-DSA (FIPS 205) | SHRINCS | Possible stateless SHRINCS support | Technical documentation |
|----|----|----|----|----|
| Securosys Primus | Yes (all 12 parameter sets) | — | High: native SLH-DSA extension; potential custom-code implementation through VaultCode | [SLH-DSA algorithms](https://docs.securosys.com/primus-hsm/Overview/algorithms_and_functions/v3.x/), [VaultCode](https://docs.securosys.com/vaultcode/overview/) |
| Entrust nShield | Yes (all 12 parameter sets) | — | High: native SLH-DSA extension or custom CodeSafe application | [Supported algorithms](https://www.entrust.com/products/hsm/nshield-5c), [CodeSafe SDK](https://www.entrust.com/products/hsm/codesafe) |
| Thales Luna / ProtectServer | Advertised; native mechanism unconfirmed | — | High: custom Functionality Module using existing SHRINCS reference code | [PQC product information](https://cpl.thalesgroup.com/en-gb/encryption/post-quantum-crypto-agility), [Functionality Module SDK](https://thalesdocs.com/gphsm/luna/7/docs/network/Content/FM_SDK/preface.htm) |
| Utimaco CryptoServer / BlockSafe | Yes (SecurityServer 6.6) | — | High: native SLH-DSA extension or custom CryptoServer firmware module | [PQC algorithm support](https://utimaco.com/use-cases/post-quantum-cryptography-readiness/fips-validation-scope), [CryptoServer SDK](https://utimaco.com/data-protection/software-development-kit/cryptoserver-sdk) |
| DINAMO Networks | Yes (firmware 6.0+) | — | High: vendor implementation of additional parameter set; demonstrated willingness to implement Bitcoin-specific algorithms | [Operating modes and algorithms](https://en.docs.dinamonetworks.io/hsm/arch/op-modes/), [Blockchain support](https://en.docs.dinamonetworks.io/hsm/arch/blockchain/) |
| Kryptus kNET | Yes | — | Medium-high: extension of existing SLH-DSA implementation would require vendor cooperation | [FIPS 205 support](https://kryptus.com/newsroom-kryptus/hsm-pos-quantico-icp-brasil/) |
| IBM Crypto Express / EP11 | — | — | Low: would require vendor firmware and API changes | [EP11 mechanisms](https://www.ibm.com/docs/en/linux-on-systems?topic=opencryptoki-specific-mechanisms) |
| Ledger Enterprise HSM | — | — | Medium: vendor-controlled OS update; strong cryptocurrency-specific incentive | [Ledger Enterprise PQC roadmap](https://enterprise.ledger.com/news/why-the-nsas-post-quantum-guidance-matters-when-choosing-custody-technology-what-to-ask-your-vendor) |
| Fortanix DSM | Yes (DSM 5.11+) | — | High: extension of existing software-defined HSM SLH-DSA implementation | [DSM 5.11 release notes](https://support.fortanix.com/docs/5-11-dsm-november-16-2026), [Plugin documentation](https://support.fortanix.com/docs/fortanix-dsm-plugins-getting-started) |
| AWS CloudHSM | — | — | Low: requires AWS and potentially its HSM supplier to implement and expose a new mechanism | [Supported mechanisms](https://docs.aws.amazon.com/cloudhsm/latest/userguide/pkcs11-mechanisms.html) |
| Google Cloud HSM | Software KMS only; not HSM | — | Low: requires deployment of hardware-backed SLH-DSA and a custom parameter set | [Algorithms by protection level](https://docs.cloud.google.com/kms/docs/algorithms) |
| Microsoft Azure Key Vault / Managed HSM | — | — | Low: requires vendor implementation and API changes | [Managed HSM algorithms](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/about-keys-details) |
| Yubico YubiHSM 2 | — | — | Low: requires new vendor firmware; hardware resource constraints need evaluation | [Hardware specifications](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-overview.html) |

and here's the table for all of the different/larger proposed ECC curves in the Waystone and Hashcover proposals:

| Vendor / HSM | P-521 ECDSA | P-521 Schnorr | Waystone-compatible Schnorr | bk383 Schnorr | bk511 Schnorr | Possible implementation path | Technical documentation |
|----|----|----|----|----|----|----|----|
| Securosys Primus | Yes | — | — | — | — | Native Schnorr extension or VaultCode | [Supported curves](https://docs.securosys.com/pkcs/Concepts/specifications/), [Schnorr algorithms](https://docs.securosys.com/primus-hsm/Overview/algorithms_and_functions/v3.x/), [VaultCode](https://docs.securosys.com/vaultcode/overview/) |
| Entrust nShield | Yes | — | — | — | — | Custom elliptic curves supported through nCore; custom signing through CodeSafe | [P-521 signing](https://www.entrust.com/products/hsm/nshield-5s), [Custom curves](https://nshielddocs.entrust.com/security-world-docs/v14.3.2/api-ncore/key-structures.html), [CodeSafe](https://www.entrust.com/products/hsm/codesafe) |
| Thales Luna / ProtectServer | Yes | — | — | — | — | User-defined ECC curves and custom Functionality Modules | [Supported curves](https://thalesdocs.com/gphsm/ptk/protectserver3/docs/ps_ptk_docs/ptkc_programming/ecc_curves/index.html), [User-defined curves, policy 56](https://www.thalesdocs.com/gphsm/luna/7/docs/network/Content/PDF_Network/HSM%20Administration%20Guide.pdf#page=189), [FM SDK](https://thalesdocs.com/gphsm/luna/7/docs/network/Content/FM_SDK/preface.htm) |
| Utimaco CryptoServer / BlockSafe | Yes | — | — | — | — | Custom cryptographic firmware through CryptoServer SDK | [P-521 signing security policy](https://csrc.nist.gov/csrc/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp811.pdf), [CryptoServer SDK](https://utimaco.com/data-protection/software-development-kit/cryptoserver-sdk) |
| DINAMO Networks | Yes | — | — | — | — | Vendor extension of existing ECC and BIP340 implementation | [Supported curves and algorithms](https://docs.dinamonetworks.io/hsm/integration/jca/algorithm/), [Blockchain algorithms](https://en.docs.dinamonetworks.io/hsm/arch/blockchain/) |
| Kryptus kNET | Yes | — | — | — | — | Vendor firmware extension | [Cryptographic module security target](https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/st_kryptus_hsm_110_v1.6.1.pdf#page=22) |
| IBM Crypto Express / EP11 | Yes | — (existing Schnorr mechanism limited to 256-bit curves) | — | — | — | Vendor extension of EP11 signing mechanisms | [EP11 capabilities](https://public.dhe.ibm.com/security/cryptocards/pciecc5/docs/4770_Data_Sheet.pdf), [Schnorr mechanisms](https://www.ibm.com/docs/en/linux-on-systems?topic=opencryptoki-specific-mechanisms) |
| Ledger Enterprise HSM | — | — | — | — | — | Vendor-signed OS update | [Enterprise HSM cryptographic agility](https://enterprise.ledger.com/news/why-the-nsas-post-quantum-guidance-matters-when-choosing-custody-technology-what-to-ask-your-vendor) |
| Fortanix DSM | Yes | — | — | — | — | Software-defined HSM algorithm extension | [Supported algorithms](https://support.fortanix.com/v1/docs/dsm-algorithm-support), [Plugins](https://support.fortanix.com/docs/fortanix-dsm-plugins-getting-started) |
| AWS CloudHSM | Yes | — | — | — | — | Provider firmware and API changes | [Supported signing algorithms](https://docs.aws.amazon.com/cloudhsm/latest/userguide/openssl-provider-key-types.html) |
| Google Cloud HSM | No (not exposed by API) | — | — | — | — | Provider firmware and API changes | [Supported algorithms](https://docs.cloud.google.com/kms/docs/algorithms), [Algorithm enumeration](https://docs.cloud.google.com/kms/docs/reference/rest/v1/CryptoKeyVersionAlgorithm) |
| Microsoft Azure Key Vault / Managed HSM | Yes | — | — | — | — | Provider firmware and API changes | [Supported algorithms](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/about-keys-details) |
| Yubico YubiHSM 2 | Yes | — | — | — | — | Vendor firmware changes | [Supported curves and signing algorithms](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-core-concepts.html) |

Summary table:

| Signing algorithm | HSM vendors with confirmed support |
|----|---:|
| secp256k1 ECDSA | 13/13 |
| secp256k1 BIP340 Schnorr (native) | 2/13 |
| secp256k1 BIP340 Schnorr (including custom implementations) | 3/13 |
| P-521 ECDSA | 11/13 |
| P-521 Schnorr | 0/13 |
| Waystone-compatible Schnorr | 0/13 |
| bk383 Schnorr | 0/13 |
| bk511 Schnorr | 0/13 |
| SLH-DSA | 6/13 |
| Stateless SHRINCS | 0/13 |
| Stateful SHRINCS | 0/13 |

Note that the list of HSMs I've provided is not exhaustive; I'm aware of things like e.g. PicoHSM and Nitrokey's NetHSM that allow you to 'roll your own' signing code relatively quickly, but I'm unaware of any custodians or exchanges that make use of them. If you have first-hand knowledge of an HSM that is being used by someone in Bitcoin - a private individual, a large institution, anything in between - that I've mistakenly left out, please reply with details and I'll add it to the list(s) above.

If you are a developer that works directly with HSMs, or with vendors or Bitcoin users that rely on HSMs, I'd appreciate any answers you may have to the following three questions (to start):

1. Am I (and rijndael, and conduition) right in thinking that, for an HSM vendor, adding stateless SHRINCs support to an HSM that already supports SLH-DSA  just means enabling signing for a different SLH-DSA parameter set? This is my assumption, and it holds then adding support to HSMs that already support custom parameter sets should be straightforward.

2. It seems that P521-ECDSA will have better support in most HSMs than any flavor of Schnorr - BIP340 or otherwise - deployed or under discussion. If you use HSMs to secure your Bitcoin or know anyone that uses HSMs to secure Bitcoins - does this necessarily imply for you that, all things being equal, you'll be holding off on SHRINCS support and focusing on P521-ECDSA (assuming it's activated)?

I'm curious about this specifically because it seems that the switching costs of moving off of Segwit and on to Taproot addresses are at least partially due to lack of HSM support for BIP-340 compatible Schnorr; in the event that Bitcoin holders feel compelled by other commercial or regulatory concern to migrate away from secp256k1, it would be useful to understand whether they would feel "forced" to choose a curve their HSM supports or would be able to wait for some indefinite amount of time for some form of HSM SHRINCS support. (Note that "switching to a different HSM vendor" and "rejigerring our signing workflow to move away from HSMs entirely" are two entirely different asks, so I presume having even a small handful of HSMs supporting SHRINCS would make a categorical difference for this decision compared to the current across-the-board lack of support.)

3. Is FIPS certification at all a concern? It's one thing to add firmware support for a new set of SLH-DSA parameters to an HSM; that could conceivably take on the order of weeks for a sufficiently motivated vendor that already supports tweaks to existing parameter sets. Getting that same code FIPS 140-3 certified could easily take years.

If you're unable to respond publicly for some reason, please feel free to message and I'll reply to the thread on your behalf.

My hope for this thread is to systematize knowledge of the current state of play of HSM support for the signing algorithms in both the Waystone and Hashcover proposals, to avoid what (appears to have been) one of the stumbling blocks to Taproot adoption this time around.

-------------------------

arbedout | 2026-12-21 00:37:56 UTC | #2

One update and one clarification:

The update: Hashstone was proposed approximately two minutes after I posted this thread, so now both proposals - Hashstone and Waystone - include the 521r curve.

The clarification:

From the Hashstone.org website: "521r curve verification will be added to `CHECKSIG` et al. in tapscript using a Schnorr-based secp521r1 signature scheme".

And from the Waystone thread: "The supported public key type combinations are 1. A `secp521r1` (aka P-521) Schnorr-based signature scheme with 66 byte pubkeys and 131 byte signatures."

I goofed here, neither proposal supports P512-R1 over ECDSA, both are Schnorr only - which makes question 2 obsolete / incoherent, and also makes the situation a bit more concerning, as it seems that whichever of the leading proposals is activated, neither will have out-of-the box HSM support as of today.

A revised question 2, then: "Are you using an HSM that allows for custom code to be deployed (e.g. Securosys with VaultCode, Entrust with CodeSafe? And if so, are you planning on implementing SHRINCS or P512-R1 Schnorr support via these mechanisms?"

(Mea culpa for the error, and thanks to @jonasschnelli for pointing it out).

-------------------------

MattCorallo | 2026-12-21 00:52:38 UTC | #3

[quote="arbedout, post:1, topic:3833"]
and here’s the table for all of the different/larger proposed ECC curves in the Waystone and Hashcover proposals:

[/quote]

Its worth noting that a big challenge with many of these HSMs is that there isn't any BIP 32 derivation support for the larger curves (at least according to some brief research we did last week). Thus, it seems to me that there isn't much reason to think its worth caring about 521r1 (or any larger curve) ECDSA (and, in fact, the current Waystone proposal explicitly doesn't include 521r1 ECDSA). That, of course, doesn't mean we shouldn't care about *software* support for 521r1, which is quite robust and allows for many wallets to do very quick migration from 256k1, but hardware seems likely to lag no matter what. Would love to be proven wrong, however!

-------------------------

arbedout | 2026-12-22 18:45:55 UTC | #4

Thanks Matt! Both for catching my ECDSA/Schnorr goof and for the point about BIP32, which I hadn't considered.

I broadly agree with your points, with one small nit that I think is worth picking: from my POV, HSM support for Taproot hasn't been "lagging" (that just implies it's not moving as fast as we might like) so much as stagnant (as in rigor mortis). My guess is that the benefits of moving from ECDSA to Schnorr didn't justify the switching costs for HSM users, and HSM vendors in turn saw little customer demand for Schnorr support, leading to a sort of circular stalemate.

My hunch is that the commercial demand for "post-quantum, post-AI" signature algorithms will lead to a different dynamic, but I'm not sure what that dynamic will be. Part of what I'm hoping to get out of this thread is a better sense of how HSM vendors and their customers think about these things and what their plans are.

-------------------------

arbedout | 2026-12-27 19:23:34 UTC | #5

A Christmas update:

I've had multiple engineers from large custodians reach out to discuss their employers tentative plans. None of them agreed to be mentioned publicly due to opsec concerns, so I'll summarize the responses here:

1. Everyone that's reached out so far is using HSMs from Thales or Entrust.

2. There's little to no hope amongst respondees of HSM manufacturer support for any non-ECDSA Bitcoin signing algorithms, as although billions of dollars of UTXOs are being secured by these HSMS, that doesn't translate to any increased revenues for the vendors, and thus there is no real way to incentivize or pressure them into supporting Bitcoin-specific signing algorithms

3. Both Thales and Entrust have mechanisms for running custom code; Entrust has [CodeSafe](https://www.entrust.com/products/hsm/codesafe), a "secure application development toolkit that provides the capability to create and execute security-sensitive applications within the protected boundary of a... nShield HSM", while Thales has [Functionality Modules](https://thalesdocs.com/gphsm/luna/7/docs/network/Content/admin_hsm/fms/fms.htm), which "consist of your own custom-developed code, loaded and operating within the logical and physical security of an... HSM as part of the HSM firmware."

4. Adding support for SHRINCS is anticipated to be significantly more complicated than adding support for a new set of SLH-DSA parameters.

5. No agreement yet on whether they'll be working on adding support for Schnorr-based secp521r1 or SHRINCS, only that the mechanism they'll be using will be their manufacturers supported methods for loading custom code onto the HSM.

6. No concerns about FIPS certification.

-------------------------

