# Should BTC still use/trust SHA-256 since NSA don't LIKE it 11 years ago？

hitomi | 2026-12-31 14:48:50 UTC | #1


I just read some discussion about SHA-256 about "https://csrc.nist.gov/projects/crypto-transitions"

and found sources below:

https://blog.cryptographyengineering.com/2015/10/22/a-riddle-wrapped-in-curve/

https://www.fredericjacobs.com/blog/2016/01/27/NSA-QC/

The FAQ claims that the timing of the Suite B updates was an opportune moment to make the announcement about Quantum resistance but no particular breakthrough motivated the update of the recommendations.

## Primitives

The current Suite B recommendations are:

* RSA 3072-bit or larger
* DH 3072-bit or larger
* ECDH and ECDSA with NIST P-384
* SHA-384
* AES-256

with the note:

> *NSA prefers the use of ECDH with P-384 and 3072-bit DH for key establishment.*

And the document explicitly says the following primitives should no longer be used for NSS:

* ECDH and ECDSA with NIST P-256
* SHA-256
* AES-128
* RSA with 2048-bit keys
* DH with 2048-bit keys

We all know In a reply on June 14, 2010, Satoshi Nakamoto stated that SHA-256 is very strong , things have changed 5 years laters and is changing much more dramatically 11 years later.

If NSA did not so like it 11/12 years ago ,should we trust it anymore, we all know **[SHRINCS](https://delvingbitcoin.org/t/predicated-shrincs/4111)** is build on SHA-256

I am not a tech gay but just curious about the basic cryptography ,or this thing has been discussed many times,could somebody tell me if my worry is irrelevant, thank you!

IF necessary maybe now is best opportunity to upgrade SHA-256 to SHA-512 or something stronger?

-------------------------

Jkk | 2026-12-31 16:39:20 UTC | #2

SHA-256 is hard to upgrade due to the asic miners and the security their provide, that being said, is not even clear that SHA-512 is more secure since is faster in many cases. Unless AI finds that N=NP there's no fundamental mathematical weakness to it.

-------------------------

