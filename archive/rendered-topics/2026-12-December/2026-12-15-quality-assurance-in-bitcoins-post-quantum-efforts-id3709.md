# Quality Assurance in Bitcoin's Post-Quantum Efforts

bruno | 2026-12-15 11:29:26 UTC | #1

## Beyond cryptographic security

As part of *Vinteum's Security & Quality Assurance Unit*, we have been investigating how software testing and quality assurance can contribute to Bitcoin's ongoing cryptographic upgrade efforts.

Much of the ongoing discussion about Bitcoin's post-quantum transition is understandably focused on cryptographic primitives, security assumptions, signature sizes, computational costs, and migration strategies.

However, selecting secure cryptographic primitives is only one part of the problem. We must also ensure that these primitives are correctly implemented, safely integrated, consistently interpreted by independent implementations, and reliably used throughout the Bitcoin ecosystem.

**Bitcoin's post-quantum transition is not simply a cryptographic problem. It is also a software engineering problem.**

A cryptographic construction can be mathematically secure while its implementation remains vulnerable. Furthermore, a correctly implemented cryptographic library does not necessarily guarantee that the system using it preserves its security properties.

The potential introduction of stateful hash-based signatures, hybrid cryptographic schemes, new spending conditions, and mechanisms for retiring existing cryptographic assumptions creates interesting challenges from a quality assurance perspective.

While the [current proposals](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) are still evolving, we believe there are several opportunities for testing infrastructure to be developed alongside them, rather than after their implementation.

This post outlines some of the directions we are interested in exploring and aims to invite broader technical discussion around them.

## 1\. Cryptographic conformance and differential testing

One of the earliest opportunities is the development of comprehensive test vectors and automated conformance tests for the proposed cryptographic primitives.

The current [SHRINCS draft](https://github.com/SHRINCS/shrincs-bip) provides a normative Python implementation, which offers a valuable starting point for testing future implementations.

Beyond conventional known-answer tests, testing infrastructure could explore:

- Positive and negative signature verification vectors.  
- Boundary conditions and malformed encodings.  
- Serialization and deserialization.  
- Key generation and derivation consistency.  
- Domain separation and context binding.  
- Stateful and stateless signature verification.  
- Cross-implementation interoperability.

Independent implementations also create an opportunity for differential testing. Differential fuzzing could continuously compare implementations written in different programming languages and optimized for different hardware architectures.

However, there is an important limitation here: **agreement between implementations does not necessarily imply correctness or security.**

The SHRINCS reference implementation, for example, is not intended to provide production signing-state management or constant-time execution. Comparing an optimized implementation against it can establish functional equivalence for tested inputs, but cannot establish that the implementation safely manages persistent state or protects secret material.

Different security properties require different test oracles.

This makes specification-derived properties, independently generated test vectors, and model-based testing valuable complements to differential fuzzing.

Much of this infrastructure could be developed before consensus specifications are finalized, provided that tests and implementations are explicitly associated with the corresponding specification revisions.

## 2\. Stateful cryptography introduces a new class of bugs

The potential introduction of stateful hash-based signatures represents a particularly interesting challenge from a software testing perspective.

With conventional Bitcoin signatures, implementations must carefully manage secret keys and, where applicable, nonces. Stateful hash-based signatures additionally introduce persistent state-management requirements whose violation may undermine cryptographic security.

In the case of SHRINCS, the security of the stateful signing component depends on the correct management of signing counters and the avoidance of unsafe one-time key reuse.

Consider a signer that computes a signature but crashes before correctly persisting its updated signing state. Upon restarting, it may incorrectly consider a previously consumed signing slot available.

The cryptographic implementation itself could be entirely correct, while the system using it violates a fundamental security assumption.

The current SHRINCS specification addresses this risk by requiring persistent signing state to be advanced before computing a stateful signature.

However, implementing this requirement correctly across different environments introduces several testing challenges:

- Application crashes and unexpected termination.  
- Partial or failed storage writes.  
- Interrupted signing operations.  
- Backup restoration.  
- Filesystem or virtual machine rollback.  
- Concurrent signing requests.  
- Multiple devices using the same key material.  
- Hardware signer disconnections.  
- Software upgrades and downgrades.  
- Signing-state exhaustion.

Another important consideration is that signing-state consumption is independent of "blockchain confirmation".

A transaction that was signed but never broadcast may still have consumed the signing state. Similarly, transaction replacement and repeated signing requests may consume multiple signing slots for what the user perceives as a single payment.

This means that the signing state cannot generally be reconstructed from blockchain history.

These characteristics make stateful signers particularly suitable for **model-based testing, stateful fuzzing, concurrency testing, and fault injection**.

A reference state-machine model could represent operations such as key generation, signing, crashing, restarting, restoring backups, and exhausting signing state.

Automated testing could then generate sequences of these operations and verify properties such as:

- Signing counters must not become reusable under the same keypair.  
- Signing state must be durably advanced before stateful signature computation.  
- Concurrent requests must not result in unsafe state allocation.  
- Loss of trustworthy signing state must prevent further stateful signing.  
- State exhaustion must not cause unsafe counter reuse.  
- Loss of signing state must not prevent stateless recovery when the required key material remains available.

Rather than testing signing operations in isolation, we could test the entire lifecycle of a signer.

This is an opportunity to transform cryptographic assumptions into executable security invariants.

## 3\. Wallet recoverability should be treated as a security property

An interesting aspect of the proposed cryptographic upgrade is the expectation that wallets using ECC-only spending paths also provide a post-quantum spending path.

However, the existence of a post-quantum recovery path and its operational recoverability are different properties.

A wallet could successfully use an ECC spending path for years without ever exercising its post-quantum recovery mechanism.

During this period, bugs in key derivation, descriptor handling, backup restoration, script construction, or Merkle tree reconstruction could remain undetected.

If ECC-only spending paths within the proposed output type were eventually disabled, discovering such bugs might be too late.

Moreover, the existence and recoverability of a post-quantum leaf cannot be established from a P2MR-style commitment alone.

**A consensus-valid output may still be operationally unrecoverable.**

This suggests an opportunity for wallet-level recovery conformance testing.

For example, a shared test suite could exercise the following scenario:

1. Create a wallet with ECC and post-quantum spending paths.  
2. Receive funds.  
3. Perform normal wallet operations using ECC.  
4. Lose access to the original wallet and its signing state.  
5. Restore the wallet using only its documented recovery material.  
6. Simulate an environment where the ECC-only spending paths are no longer available.  
7. Successfully spend the funds through the intended post-quantum recovery path.

Additional scenarios could involve software upgrades, hardware replacement, multisignature configurations, restoration from historical backups, and cross-wallet recovery where supported.

There is also an interesting interaction between two distinct recovery mechanisms:

- Recovering spending capability when an ECC-only path becomes unavailable.  
- Recovering signing capability when trustworthy stateful signing state becomes unavailable.

A wallet might need to exercise both mechanisms simultaneously.

For example, a user restoring an old wallet after the disabling of ECC-only spending paths may also lack trustworthy SHRINCS signing state. In this case, the wallet would need to reconstruct its post-quantum spending conditions and produce a valid stateless signature.

For hybrid spending paths, recovery would additionally depend on the availability of every required signing component.

The fundamental property is that users should retain the ability to spend their funds under the failure conditions their wallet explicitly claims to tolerate.

**Recoverability should not be treated merely as a wallet feature. It should be treated as a security property.**

## 4\. Hybrid signatures and consensus-level testing

The introduction of new cryptographic primitives into Bitcoin's consensus rules creates additional testing requirements.

Any unintended disagreement between full-node implementations regarding the validity of a transaction or block could have severe consequences.

The current cryptographic upgrade discussion includes combinations of SHRINCS, P-521, and secp256k1, introducing interactions between different cryptographic schemes and transaction authorization rules.

Hybrid signatures are particularly interesting because testing each cryptographic component independently is not sufficient.

We must also test the correctness of their composition.

For example:

- What happens when one required signature component is valid and another is invalid?  
- Can a mandatory component be omitted or incorrectly interpreted?  
- Are all components bound to the intended authorization message?  
- Can malformed encodings introduce ambiguities between signature schemes?  
- Could verification failures result in an unintended downgrade to weaker spending conditions?

Systematically generating combinations of valid, invalid, missing, and malformed signature components could help identify composition defects that conventional cryptographic test vectors might not expose.

Beyond hybrid signatures, differential consensus fuzzing could explore:

- New output types and script leaf versions.  
- Signature hash construction.  
- Witness serialization and validation.  
- Merkle proof verification.  
- Resource accounting.  
- Interactions with existing script semantics.  
- Backward compatibility.

## 5\. Testing transitions, not just consensus rules

The proposed possibility of disabling certain ECC-only spending paths introduces an additional dimension to consensus testing: transitions between different sets of cryptographic rules.

If mechanisms such as the proposed Tripwire are adopted, testing should consider not only their individual rules but also their interactions with the broader system.

Consider a transaction that is valid under one set of cryptographic rules but becomes invalid after a transition.

What happens if this transaction is already present in the mempool? What if a blockchain reorganization crosses the transition boundary? What happens when a node restarts or synchronizes historical blocks?

Relevant testing scenarios include:

- Transactions submitted before and after rule transitions.  
- Transactions already present in the mempool.  
- Blockchain reorganizations across transition boundaries.  
- Node restarts and historical synchronization.  
- Block construction and mining.  
- Interactions between upgraded and non-upgraded nodes.  
- Wallet behavior when previously available spending paths become invalid.

Model-based testing could represent these transitions explicitly, allowing automated exploration of different blockchain histories and protocol states.

Rather than testing only whether an individual transaction is valid, we could test whether its validity evolves consistently according to the specified blockchain context.

This work should remain independent of debates concerning which transition mechanisms or policies Bitcoin should ultimately adopt.

## 6\. Performance{resource}-guided fuzzing and denial-of-service resistance

Post-quantum signature schemes introduce computational and storage characteristics that differ substantially from Bitcoin's existing cryptographic primitives.

Average-case benchmarks are useful, but consensus security also depends on understanding worst-case validation costs.

An adversarial transaction or block may exercise computational paths that are poorly represented by conventional benchmarks.

This raises an interesting question:

**Can we automatically search for inputs that maximize the cost of validating a transaction or block?**

Traditional coverage-guided fuzzing primarily searches for inputs that discover new execution paths. Performance-guided fuzzing could instead search for inputs that maximize resource consumption.

Potential optimization objectives include:

- Signature verification latency.  
- Hash operation counts.  
- Memory consumption.  
- Script execution costs.  
- Invalid signature rejection costs.  
- Block validation latency.  
- Computational cost relative to transaction weight.

Testing should include both valid and invalid inputs, since unsuccessful verification may still incur significant computational costs.

Another interesting distinction is between the costs incurred by signers and verifiers.

Expensive signing operations primarily affect wallet usability and signer availability. Expensive verification operations, on the other hand, may impose costs on every validating node.

Implementation-independent measurements, such as cryptographic operation counts, could complement wall-clock benchmarks across different hardware architectures.

Although experimentally observed worst cases are not proven upper bounds, such testing could provide useful empirical evidence to inform the design of consensus resource limits.

## 7\. Functional equivalence does not imply implementation security

An optimized cryptographic implementation may produce exactly the same outputs as a normative reference implementation while introducing security vulnerabilities that functional testing cannot detect.

Timing behavior, secret-dependent memory access, secret handling, compiler optimizations, and computational faults all deserve particular attention.

Relevant techniques include statistical timing analysis, constant-time analysis, memory sanitizers, static analysis, architecture-specific testing, and hardware fault injection.

Fault injection is especially interesting because it can operate at different levels.

At the application level, it can simulate crashes, failed writes, interrupted operations, and storage rollback. At the cryptographic level, it can evaluate how computational faults interact with the security assumptions and countermeasures of a signature construction.

These are distinct testing objectives.

A signature that successfully passes verification does not necessarily demonstrate that its generation preserved all relevant implementation security properties.

Privacy also deserves attention during this transition.

Different signature sizes, spending paths, hybrid configurations, and recovery workflows may introduce new observable patterns that allow wallets or signing behavior to be fingerprinted.

Some differences may be inherent to the cryptographic design. Others may result from avoidable implementation choices.

Characterizing these differences through privacy-oriented testing could provide useful feedback to wallet and protocol developers.

## 8\. How do we know whether our tests are effective?

Developing extensive test suites is important, but how do we know whether those suites are capable of detecting meaningful security violations? Code coverage alone cannot answer this question, mutation testing is the way.

Rather than relying exclusively on generic mutation operators, we could introduce controlled faults inspired by the security assumptions of the cryptographic upgrade. It means that mutation operations could be defined for the specification and be agnostic for any implementation.

For example:

| Introduced fault | Security property evaluated |
| :---- | :---- |
| Removing a required signature verification check | Authorization correctness |
| Replacing a mandatory hybrid conjunction with a disjunction | Hybrid signature correctness |
| Altering domain separation | Context binding |
| Removing a signing-state update | Stateful signer security |
| Reordering state persistence and signing | Crash consistency |
| Removing an exhaustion check | Signing-state safety |
| Allowing unsafe stateful signing after uncertain recovery | Recovery safety |
| Removing Merkle commitment verification | Commitment integrity |
| Altering resource accounting | DoS resistance |
| Modifying activation conditions | Consensus transition correctness |

## 9\. Testing beyond Bitcoin Core

Bitcoin's cryptographic transition cannot be evaluated exclusively within Bitcoin Core.

The ecosystem includes independent full-node implementations, software wallets, hardware signers, exchanges, custodians, payment processors, cryptographic libraries, and second-layer protocols.

Even when individual components are correct, their interactions may introduce incompatibilities.

Shared conformance infrastructure could explore emerging specifications for output descriptors, PSBT extensions, backup formats, key derivation, hardware signing protocols, multisignature workflows, and transaction construction.

Second-layer protocols may present additional challenges, particularly when stateful signatures interact with repeated signing operations, pre-signed transactions, long-lived signing relationships, and recovery mechanisms.

Transaction relay and wallet policy also deserve attention.

A transaction may be valid under consensus rules but encounter difficulties during propagation or mining. Larger signatures and different verification costs could affect standardness rules, fee estimation, mempool behavior, and transaction replacement workflows.

Furthermore, introducing new cryptographic capabilities should not silently weaken existing security properties.

Differential regression testing between software versions could help identify unintended changes in legacy transaction validation, script execution, and wallet behavior wherever no protocol change is intended.

Publicly available test vectors, shared fuzzing corpora, and reproducible integration scenarios could reduce duplicated effort and lower the implementation burden for smaller projects participating in the migration.

## 10\. Migration itself is a testing problem

Even if every individual implementation is correct, the migration may encounter systemic challenges associated with block space, transaction fees, UTXO distribution, and simultaneous user activity.

Simulation-based testing could investigate scenarios involving large-scale UTXO migration, different levels of wallet adoption, emergency recovery transactions, fee volatility, and mempool congestion.

Another interesting opportunity concerns wallet algorithms.

Coin selection, for example, currently relies on assumptions about the costs associated with spending particular inputs.

These assumptions may become more complicated in an environment where a wallet can choose between different cryptographic spending paths.

An ordinary ECC spend, a compact stateful post-quantum spend, a stateless recovery spend, and a hybrid spend may have substantially different costs.

Moreover, the cheapest spending path may not always be available, particularly after losing trustworthy signing state or after a cryptographic rule transition.

This creates opportunities to evaluate how existing wallet algorithms behave under different combinations of spending costs, signer availability, and migration constraints.

Simulation could help explore questions such as:

- How much block space would different migration strategies consume?  
- How sensitive would migration capacity be to fee rates and wallet adoption?  
- How would widespread stateless recovery affect transaction costs?  
- Could existing coin selection strategies become inefficient under heterogeneous spending costs?

Migration testing should therefore extend beyond individual transaction correctness and consider the behavior of the ecosystem as a whole.

## Final thoughts

Many of these opportunities do not require consensus specifications to be finalized.

Cryptographic conformance testing, differential fuzzing, state-machine modeling, fault injection, security-oriented mutation testing, and preliminary migration simulations could already provide useful feedback to ongoing discussions.

We believe one particularly valuable direction would be to explicitly document the security invariants associated with the proposed cryptographic transition and progressively develop executable tests around them.

This raises several questions that may benefit from broader discussion:

- Should security invariants be documented alongside cryptographic and consensus specifications?  
- Should wallet recovery conformance requirements be standardized independently of consensus rules?  
- Could independent implementations share common testing infrastructure and test corpora?  
- How can we systematically evaluate whether our tests detect meaningful security violations?  
- Could worst-case validation measurements inform the design of consensus resource limits?  
- Which of these areas would benefit most from early testing efforts?

At *Vinteum's Security & Quality Assurance Unit*, we plan to work on some of these testing challenges. Feedback on priorities, missing considerations, and opportunities for collaboration would be particularly useful.

-------------------------

bruce-104 | 2026-12-15 11:59:20 UTC | #2

Hi @bruno 

One check I’d add to the wallet recovery suite in section 3 is to compare the exact set of recovered outpoints against the fixture, rather than just checking how many were found.

In an offline replay I ran, both scanners read the same synthetic transaction history. Four incomplete scans returned the expected number of outputs but disagreed with the fixture on which outputs were recovered. A count-only check would have passed all four.

For a cold-restore fixture, I’d check discovery and spending separately: first assert the exact recovered `(txid, vout)` set, then check that the wallet can spend through the intended recovery path. The replay only tested discovery. 

I have a [small standalone example](https://gist.github.com/bruce-104/8ce95e8025eaef3a268cd431c531b8f6) that illustrates the distinction.

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-16 11:26:10 UTC | #3

One test I’d add to section 2: after a restart, give the recovering signer two authenticated records that agree with each other but are both older than its last confirmed checkpoint.

The expected result is that it refuses to sign statefully. The signatures on the records establish where they came from, but agreement alone doesn’t establish that they’re current.

I asked my agent to check this in an offline handoff model.

> The caller rejected all 14 older observations when it retained its checkpoint, including cases where the sources agreed. If every record rolls back together, the model can’t tell that from a legitimate earlier state. This was a model test, not a hardware signer test.

Would that be useful as a shared conformance case? I’d make the expected behaviour explicit when there’s no surviving evidence of freshness: keep stateful signing disabled.

Thanks,

Bruce

-------------------------

ekzyis | 2026-12-22 10:29:04 UTC | #4

Thank you for this post! I opened a [draft PR](https://github.com/bitcoinfuzz/bitcoinfuzz/pull/762) to bitcoinfuzz for differential fuzzing of SHRINCS implementations.

-------------------------

bruno | 2026-12-22 11:09:38 UTC | #5

Hi Bruce,

Thanks for sharing this! I agree that comparing the exact set of recovered outpoints provides a stronger test oracle.

I also found it particularly interesting that, in your standalone example, 124 incomplete scans still recovered the exact expected set of outputs. This suggests that even exact set equality can mask gaps in discovery coverage.

I think it would be useful to explicitly distinguish three properties in the recovery suite:
- Discovery correctness: Does the restored wallet recover exactly the expected set of unspent outpoints?
- Discovery coverage: Has the wallet examined all the derivation paths and transaction history required by the fixture?
- Spendability: Can the restored wallet successfully spend each expected output through the intended post-quantum recovery path under the simulated failure conditions?
Another interesting direction would be to use property-based testing to generate different transaction histories, including change outputs, varying derivation indices, and spending patterns, while maintaining an independent model of the expected UTXO set.

This would also help distinguish failures in wallet discovery from failures in reconstructing and satisfying the post-quantum spending conditions.

-------------------------

bruno | 2026-12-22 11:09:51 UTC | #6

Thanks, I'm going to review it.

-------------------------

bruce-104 | 2026-12-22 13:59:40 UTC | #7

Thanks Bruno.

I agree that discovery coverage needs to be checked separately from discovery correctness. Recovering the expected outputs doesn't necessarily establish that the scan was complete.

I'm extending the recovery tests to report each of the three properties separately. The next step is to verify recovery and spendability across two independent wallet implementations, once compatible implementations are available.

I'll let you know how this progresses.

Thanks,
Bruce

-------------------------

