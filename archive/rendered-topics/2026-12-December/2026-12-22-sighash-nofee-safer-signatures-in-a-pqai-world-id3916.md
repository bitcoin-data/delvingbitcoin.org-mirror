# SIGHASH_NOFEE: Safer Signatures in a PQAI world

JeremyRubin | 2026-12-22 04:09:06 UTC | #1

I'd like think through, as we're working on new signatures and keytypes for Bitcoin, if we can add a sighash field for fees and SIGHASH_NOFEE to restore legacy behavior.

SIGHASH_NOFEE is quite simple. All it does is _not_ commit in the sighash the exact amount of fees in the transaction. 

Makes anyonecanpay applications safer! Makes wallets safer! Plays nice with ephemeral anchors.


alternative design would be SIGHASH_SUMINPUTS | SIGHASH_SUMOUTPUTS, which lets you do in amounts, out amounts, or both. In some ways this is the same, but less flexible. see also https://delvingbitcoin.org/t/sighash-outputdeltabounds/504 


cc @instagibbs @ZmnSCPxj i feel like this is up your alley

-------------------------

instagibbs | 2026-12-22 12:58:30 UTC | #2

[quote="JeremyRubin, post:1, topic:3916"]
Makes anyonecanpay applications safer! Makes wallets safer! Plays nice with ephemeral anchors.

[/quote]

Probably need a second cup of coffee, but can you spell these benefits out more

-------------------------

JeremyRubin | 2026-12-22 19:37:12 UTC | #3

https://mirror.b10c.me/lists/bitcoindev/CAPg%2BsBiu0BjZEtz-t7m3M%2BTnAEDG_k1GKtxwkOKh6qrSezUO7g@mail.gmail.com/

@sipa proposed NOFEE back in the day, maybe he can shed light on why it didn't reach the final draft?

There is a fairly straightforward HSM policy argument that favors having NOFEE. Suppose I have an HSM (or e.g. airgapped laptop) managing a large amount of funds. I want to categorically prohibit the HSM from signing any transaction which pays fees. All fees must come from a separately managed wallet via e.g. an ephemeral anchor.

I'd like this policy to be enforced regardless of which other sighash modes my application requires (other than requiring FEE of course)

With FEE being committed in the sighash, my HSM can enforce this by simply always signing for fees of 0 (and refusing `SIGHASH_NOFEE`).

-------------------------

