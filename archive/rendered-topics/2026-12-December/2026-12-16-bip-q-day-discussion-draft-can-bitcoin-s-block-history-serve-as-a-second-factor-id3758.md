# BIP Q-Day discussion draft: Can Bitcoin’s block history serve as a second factor?

Q-Day | 2026-12-31 07:53:55 UTC | #1

We have tested an experimental implementation based on Bitcoin Core v32.1 in regtest. Under the proposed consensus rules, participating nodes successfully enforced the additional authorization requirements in the tested scenarios.

Eight selected regression test groups passed. Independent cryptographic security review is still pending.

One question I would particularly welcome feedback on is how to minimize the computational and storage overhead of verifying historical authorization commitments.

The implementation, testing and wording were developed with AI assistance.

-------------------------

Faycal | 2026-12-20 00:55:15 UTC | #2

Your draft covers a new opt-in output. For coins that already exist, some of that research is in [What survives an elliptic-curve break?](https://delvingbitcoin.org/t/what-survives-an-elliptic-curve-break-ownership-recovery-and-migration-of-existing-coins/3637), with a holder taxonomy, a 1,000-owner simulation and an exposure census at block 978,959.

On the construction itself, Fawkescoin (Bonneau and Miller, 2014) may be a useful comparison: it also commits to a hash secret and a payment in the chain and reveals the secret later.

-------------------------

cykros | 2026-12-20 10:53:18 UTC | #3

These proposals should never be treated as anything other than academic. The contract made at the time the UTXO's were created must not be modified by anyone other than the one(s) who hold the keys to the existing contract.

You'd be wiping out things like the Bitcoin Puzzle, and in general meddling in property that isn't yours to make decisions about. Coins whose keys can be cracked are salvage.

Market price fluctuation is a terrible reason to undermine the sanctity of property.

-------------------------

Danblitz | 2026-12-20 12:53:14 UTC | #4

[quote="cykros, post:3, topic:3758"]
Market price fluctuation is a terrible reason to undermine the sanctity of property.

[/quote]

Property without security is meaningless, so what if you have a phone if I can just take it from you without any recurse? How is that property? Even Satoshi said that in case of security break everyone will have to move on, how come you know better than him?

-------------------------

Q-Day | 2026-12-22 21:31:50 UTC | #5

thanks for the input

I appreciate all the help I can get. Unfortunately, I ll have to ask AI to compare the proposals because I am not deep enough into the technicals...

-------------------------

Q-Day | 2026-12-22 21:40:10 UTC | #6


[quote="cykros, post:3, topic:3758, full:true"]
These proposals should never be treated as anything other than academic. The contract made at the time the UTXO’s were created must not be modified by anyone other than the one(s) who hold the keys to the existing contract.

You’d be wiping out things like the Bitcoin Puzzle, and in general meddling in property that isn’t yours to make decisions about. Coins whose keys can be cracked are salvage.

Market price fluctuation is a terrible reason to undermine the sanctity of property.

[/quote]

I actually agree with your fundamental principle that the spending conditions of existing UTXOs should not be retroactively modified without the consent of their owners.

However, BIP Q-Day is specifically designed as an opt-in mechanism.

Existing unprotected UTXOs would remain unaffected. There would be no mandatory migration, no freezing of existing coins, and no interference with the Bitcoin Puzzle.

Individual owners would simply have the option to establish additional authorization requirements for funds they voluntarily choose to protect.

The motivation is not to stabilize Bitcoin's market price, but to preserve individual control over funds even if conventional signing keys can eventually be recovered through advances in cryptanalysis.

In that respect, I believe the proposal is consistent with the principle of property rights you are defending.

-------------------------

Q-Day | 2026-12-31 07:54:24 UTC | #7

**Proposal Update: From Concept to Working Regtest Implementation**

## BIP Q-Day – From Concept to Working Prototype

Since the initial proposal was published on 16 December, BIP Q-Day has progressed beyond the theoretical stage.

A working reference implementation based on Bitcoin Core v32.1 has now been developed and successfully tested in a controlled regtest environment. With the proposed consensus changes implemented, participating nodes successfully enforced the additional authorization requirements in the tested scenarios.

This is an important milestone: the results demonstrate the technical feasibility of integrating the proposed authorization mechanism into Bitcoin's existing validation framework.

The implementation has undergone an AI-assisted code review, followed by targeted corrections. All eight selected functional regression test groups passed on the corrected implementation.

The updated public repository includes:

* The protocol draft and implementation patch

* Functional test results

* Reproduction instructions and checksums

* Code review findings and subsequent corrections

* An updated list of open research questions

The next research phase will focus primarily on payment flexibility, privacy, and on-chain data efficiency. Broader network testing through a private Signet is planned for a subsequent phase.

These results demonstrate feasibility in the tested scenarios, not cryptographic security or production readiness. An independent cryptographic security assessment remains outstanding.

Critical feedback, particularly regarding the security assumptions, protocol design, and implications for Bitcoin node validation, is very welcome.

**Updated repository:**

https://github.com/QDAI-bip/BTC-Quantum-and-AI-Attacks

-------------------------

cykros | 2026-12-23 13:54:48 UTC | #8

As an opt in mechanism i have far less concern. I do worry about anything relying on an external trigger. I lean much more to a preference for reverse time locks on specific spend paths (up to n-1 spend paths) that allow users to configure a time period the spend path is valid for, after which it is removed as an option. It seems more generally useful and leaves people able to address different sorts of breaks (and avoids the false-negative scenario, while also acknowledging that it cannot automatically recognize a positive scenario and thus does not try).

-------------------------

Q-Day | 2026-12-25 09:17:26 UTC | #9

Thanks for your feedback.

An important aspect of our proposal is precisely that it does not rely on any external trigger. Neither a quantum attack nor any other cryptographic breakthrough needs to be detected or established. The additional protection is in place from the moment the user opts in and relies entirely on Bitcoin's own blockchain and block heights.

Interestingly, our proposal also relies on predefined time windows, although for a slightly different purpose. Rather than letting a spend path expire, we close the registration window for the additional authorization before that authorization is revealed.

I think our approaches are actually quite close in principle. Both use predefined temporal conditions enforced by Bitcoin itself, without requiring the network to recognize that its cryptography has been compromised.

I therefore see reverse timelocks as a potentially complementary approach rather than a conflicting one.

-------------------------

Q-Day | 2026-12-25 09:18:01 UTC | #10

To be honest, I'm also currently looking for a better name for the proposal. I've been considering **DualProof** or **BlindLink**. If you have any suggestions, I'd be happy to hear

-------------------------

Q-Day | 2026-12-25 09:22:36 UTC | #11

We have also found Sundial, which appears to have arrived at a similar fundamental insight independently: Using the blockchain itself as a defense factor.

However, Sundial takes the concept a step further by dispensing with signatures altogether in its protected spend path. We consider this a somewhat bold design choice particularly in light of potential blockchain reorganization attacks, but promising non the less, especially saving block space.

Our approach, however, is more conservative: we retain the conventional signature and introduce an independent authorization requirement on top of it.

Rather than replacing Bitcoin's existing cryptographic security, we aim to complement it.

-------------------------

mda | 2026-12-25 12:25:20 UTC | #12

I would suggest to call it [2-step transaction](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/218).

-------------------------

system | 2026-12-30 22:41:00 UTC | #13



-------------------------

Q-Day | 2026-12-30 22:50:36 UTC | #14

A brief update on our regtest experiments.

Modified Bitcoin Core nodes can independently verify the relationship between the registration transaction (A), the protected UTXO and the subsequent spending transaction (C). We also tested competing blockchain branches where the required registration was absent.

Under the proposed security assumptions, compromising the signing key after the registration window has closed should be insufficient to redirect the payment.

Inspired by Sundial's hash-chain approach, we further investigated the trade-off between proof size and verification costs. Our current experimental configuration combines 128 hash chains with a seven-level Merkle tree. Compared with 64 chains, this adds 8 vBytes per protected input but halves the maximum number of sequential hash operations.

The main research priorities are now reducing block space consumption, limiting node validation costs and minimizing the required changes to Bitcoin Core.

I would particularly appreciate feedback on what additional block validation overhead would be considered acceptable for full nodes running on modest hardware.

Independent cryptographic review remains outstanding. The research, implementation and wording are AI-assisted.

-------------------------

system | 2026-12-31 07:53:55 UTC | #15



-------------------------

