# TREADSTONE - Maximal optionality with supreme security via decentralized tripwires!

kryptomacht | 2026-12-31 12:26:33 UTC | #1

# TREADSTONE | Decentralized Cryptographic Tripwires

*Decentralized tripwires. No central command. No master switch. The key owner gives the order.*

I believe Bitcoin Core should remain neutral regarding which supported cryptographic protocols Bitcoin users choose to secure their funds with. Pending any real, verifiable evidence that can be independently reviewed & confirmed by the Bitcoin Community. Bitcoin Core has always done a great job with security along with our cryptographic protocol secp256k1, Schnorr and SHA256. We have remained immune from any of the recent AI, SI and AGI attacks that have paralyzed the financial institutions and other cryptocurrencies. There are concerns by the investment side of the house when it comes to Bitcoin and to every investor out there, this is why we are implementing SHRINCS. Additionally SHRINCS provides some tools for investors to use Bitcoin in very interesting ways that I hope they can accomplish whatever their goals are with that. ***On the same hand there is extreme consensus on keeping secp256k1, Schnorr & SHA256 as options because they are battle tested, proven & you don't mess up a good thing.*** This point of view is shared among ordinary Bitcoin users, a majority of economic nodes and I was not able to personally find any miner from any of the pools who disagreed with that perspective. Bitcoin users want options so they can make the decisions, not be told by anybody what they can or can't do with Bitcoin. This is reasonable and something I think most Bitcoiners appreciate & agree with.

Another issue with a centralized tripwire is the rapid advancement of AI, it is becoming increasingly easy to be fooled by convincing mathematical arguments that are fundamentally flawed. I don't believe it would be possible to safely or fairly implement a centralized tripwire that determines when an entire network should abandon a particular cryptographic system. The ability for a person to control their own destiny is extremely important in the Bitcoin world and something we can never lose sight of. I'm also proposing that **Hashstone be merged into TREADSTONE**, combining cryptographic optionality with independently controlled revocation mechanisms.

UPDATE:

**TREADSTONE decentralized trip wires have to be soft fork, but SHRINCS+P-521 are OPT-IN only. We removed qsecp512k1, but will be submitting this as a BIP by the end of the week. This is the best solution for everybody because it gives everybody the option in a very interesting way to protect their own keys.**

## How would it work?

Users could configure independent tripwires when creating their wallets.

| Tripwire | Function |
|----|----|
| A | Disable secp256k1 |
| B | Disable P-521 |
|  |  |
| C | Disable SHRINCS |
| D | Disable all elliptic curve cryptography |
| E | Disable all ordinary spending |
| F | Revoke custodian spending authority |

Each tripwire could be controlled by a separate revocation key, an implementation would involve creating a small, dedicated UTXO for each tripwire. Spending that UTXO would permanently disable the associated spending paths across every output previously linked to it.

## Example

Suppose I have 10 BTC secured by three independent spending paths and have become concerned about the security of P-521. I can simply activate it's tripwire & now spending on P-521 is disabled.

| Spending method | Before | After |
|----|----|----|
| secp256k1 | Valid | Valid |
| P-521 | Valid | Disabled |
|  |  |  |
| SHRINCS | Valid | Valid |
| Balance | 10 BTC | 10 BTC |

My Bitcoin hasn't moved. I've simply revoked one method of spending it. If I subsequently disable every available spending path, my coins become permanently un-spendable under these rules.

## Potential applications

* Suspected private key compromise.
* Hardware wallet vulnerabilities.
* Emergency cryptographic migration.
* Revoking third-party custody arrangements.
* Protecting thousands of UTXOs through a single transaction.
* Voluntarily and permanently immobilizing Bitcoin.

Another interesting application is the separation of spending authority from revocation authority. An individual or institution could give someone the ability to disable a compromised spending method without ever giving them the ability to spend the underlying Bitcoin.

## The underlying principle

Every Bitcoin user has a different risk tolerance. Someone may have sufficient reason to abandon a cryptographic system long before the rest of the network reaches the same conclusion. TREADSTONE provides them that choice and the ability to control their own destiny, but a question I would ask the naysayers:

**If we have sovereignty over our private keys, shouldn't we also have sovereignty over their continued validity?**

-------------------------

kryptomacht | 2026-12-31 13:02:32 UTC | #3

![image|690x422](upload://mWyT7aS35aoiYXGlz8R6YeSGfq0.png)

-------------------------

