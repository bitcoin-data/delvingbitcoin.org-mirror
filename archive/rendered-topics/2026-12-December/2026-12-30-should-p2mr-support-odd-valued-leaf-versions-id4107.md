# Should P2MR support odd-valued leaf versions?

josh | 2026-12-30 20:27:08 UTC | #1

## TLDR 
P2MR uses the same leaf mask as P2TR, reducing the maximum number of leaf versions by ~50%, despite P2MR having no need for a parity bit.

Given recent discussions around using leaf versions to implement tripwires, it seems prudent to maximize the number of available upgrade paths.

***Should P2MR remove the leaf mask and support odd-valued leaf versions?***

### BIP justification
> *Why set the last bit of c\[0\] to one?* Consider a faulty implementation that deserializes the *leaf version* as c\[0\] rather than c\[0\] & 0xfe for both P2TR and P2MR. If they test against P2MR outputs and require that last bit is 1, this deserialization bug will cause an immediate error.

I have a hard time supporting [this rationale](https://github.com/bitcoin/bips/blob/c050b5afcd11571f65e0d3b7cf6a6e5b735c6d79/bip-0360.mediawiki#cite_note-5) for cutting the available leaf versions by 50%.

Consensus implementation is always difficult, but protocol decisions should really be centered around what is best for the protocol. Ultimately, it is the responsibility of the developer to implement the BIP correctly.

Are there any other arguments for using the same leaf mask across P2TR and P2MR?

-------------------------

AntoineP | 2026-12-30 20:53:50 UTC | #2

[quote="josh, post:1, topic:4107"]
***Should P2MR remove the leaf mask and support odd-valued leaf versions?***
[/quote]

Yes: https://github.com/BitcoinWaystone/bips/pull/2. :slight_smile:

-------------------------

