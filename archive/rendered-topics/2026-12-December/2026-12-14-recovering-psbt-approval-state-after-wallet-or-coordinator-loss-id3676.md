# Recovering PSBT approval state after wallet or coordinator loss

bruce-104 | 2026-12-14 14:05:05 UTC | #1

Hi all,

A wallet can rediscover the right outputs and still be missing a decision about one of them.

Suppose your wallet coordinator is lost immediately after requesting a signature. You restore from an earlier backup, the input remains unspent, and the same unsigned PSBT is presented again.

How does the replacement wallet determine whether the original signing request was completed?

This question came up while I was testing post-quantum wallet recovery and interoperability using synthetic ML-DSA-44 keys and the BIP PQDESC draft.

Although the original research concerned post-quantum wallets, I think the underlying question applies more broadly to existing Bitcoin wallets, hardware signers and multisig coordinators.

## A small recovery experiment

I constructed a synthetic wallet history containing receive and change outputs, PSBTv0 and PSBTv2 requests, and a separate record of approval decisions.

During testing, the coordinator assigned two distinct approval IDs, A and B, to requests containing identical 1,518-byte unsigned PSBTv0 data.

Request A was recorded as closed without handoff. Later, the same input was reserved for request B.

| Local revision | Status of request B | Unspent outputs |
|----|----|----|
| 8 | No request yet | 8 |
| 9 | Pending approval | 8 |
| 10 | Handoff recorded | 8 |

A handoff represents a simulated event in which a signed copy has been released to another participant.

The blockchain history, outpoints, scripts and amounts remained identical across all three revisions.

Now consider two recovery scenarios.

* **Scenario 1.** The coordinator is lost after revision 9, while request B is pending.
* **Scenario 2.** The coordinator is lost after revision 10, after the handoff has been recorded.

Both replacement wallets receive the same revision 8 backup, the same independently retained revision record, the same blockchain history and the same unsigned PSBT.

**The replacement wallets have identical observable evidence, yet the actual approval states differ.**

A digest of the PSBT identifies its serialized contents. Both requests A and B have that digest. A unique approval identifier distinguishes the two decisions, but it cannot recover an approval record missing from every surviving copy.

I appreciate that signing an identical transaction again does not inherently result in a duplicate payment. What interests me is how implementations recover the history of authorization decisions and determine whether their signing policies have been satisfied.

## Related discussions

There's two related discussions here;

* [BIP Proposal: Stateless PSBT Coordination (Blind Relay)](https://delvingbitcoin.org/t/bip-proposal-stateless-psbt-coordination-blind-relay/2369)
* [File Format for Recovering Descriptor Wallets](https://delvingbitcoin.org/t/file-format-for-recovering-descriptor-wallets/1115)

The audit log described in the Blind Relay discussion is particularly interesting in this context.

A cryptographically verifiable audit log may establish the integrity of the available records. How does a recovering participant establish that they possess the latest complete version of that log?

## Open questions

I'd be interested to hear how wallet developers and signing device manufacturers currently approach this.

* Would your implementation treat the recovered PSBT as a retry, a new request or an unresolved previous authorization?
* Where would the evidence needed to make that distinction survive the loss of the original coordinator?
* If both the backup and its independently retained revision record are stale, what evidence would be sufficient to safely resume approvals?
* Would there be value in a common recovery test covering this scenario across different wallet implementations?

I'm particularly interested in existing implementations that already address this problem, alternative approaches and counterexamples to the assumptions in my testing.

*I want to make it clear that I'm **not claiming that there's a vulnerability in existing wallets or signature schemes**.*

I look forward to hearing your feedback.

Thanks,

Bruce

-------------------------

