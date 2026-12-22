# SIGHASH_NOFEE: Safer Signatures in a PQAI world

JeremyRubin | 2026-12-22 04:09:06 UTC | #1

I'd like think through, as we're working on new signatures and keytypes for Bitcoin, if we can add a sighash field for fees and SIGHASH_NOFEE to restore legacy behavior.

SIGHASH_NOFEE is quite simple. All it does is _not_ commit in the sighash the exact amount of fees in the transaction. 

Makes anyonecanpay applications safer! Makes wallets safer! Plays nice with ephemeral anchors.


alternative design would be SIGHASH_SUMINPUTS | SIGHASH_SUMOUTPUTS, which lets you do in amounts, out amounts, or both. In some ways this is the same, but less flexible. see also https://delvingbitcoin.org/t/sighash-outputdeltabounds/504 


cc @instagibbs @ZmnSCPxj i feel like this is up your alley

-------------------------

