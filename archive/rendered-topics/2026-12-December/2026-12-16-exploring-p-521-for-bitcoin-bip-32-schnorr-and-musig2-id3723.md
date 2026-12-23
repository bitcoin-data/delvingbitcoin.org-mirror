# Exploring P-521 for Bitcoin: BIP 32, Schnorr, and MuSig2

roasbeef | 2026-12-16 05:24:55 UTC | #1

Hi y'all, 

Like many other devs, a few days ago I started to ask myself: "ok what would it
actually take for us to be able to use P-521 in Bitcoin wallets the way we do
for secp256k1 today?". To help answer that question, I've been working on
[libp521](https://github.com/Roasbeef/libp521) which is an experimental
library that contains a new pure Go implementation of `secp521r1`, alongside
_adapted_ code+specs for the following (I'm using [PR #14](https://github.com/Roasbeef/libp521/pull/14) here):
  * [BIP 32](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#hd-derivation)
  * [BIP 340](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#schnorr-and-batch-verification)
  * [BIP 327](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#musig2).

<div data-theme-toc="true"> </div>

The repo also includes a few levels of Lean formalization for the
implementation, and the implemented cryptographic schemes:
 * https://github.com/Roasbeef/libp521/tree/codex/packed66/lean-goose#following-a-go-function-into-lean
 * https://github.com/Roasbeef/libp521/tree/codex/packed66/lean-vcv
 * https://github.com/Roasbeef/libp521/tree/codex/packed66/lean#p-521-in-lean

When thinking about this translation conceptually, the 1st thing that popped
into my mind was the impact of the larger scalar size in P-521 on standards
like BIP 32. Today BIP 32 derives a tweak and a chaincode from a single 64-byte
HMAC result. On secp521r1, the scalar itself is 66 bytes! So clearly something
needs to change here. If you walk through the algos for Bitcoin's schnorr sigs
and musig2, you quickly run into similar situations that require a change. In this post we'll go through all the changes required in series, explaining what/why needs to change along the way.


# Field Prime: `secp521r1` vs `secp256k1`

The [same document](https://www.secg.org/sec2-v2.pdf) that specifies
`secp256k1` also specifies are larger `secp521r1` curve (a.k.a P-521). Both
curves are of prime order, and have a cofactor of one. The curve equations
differ as well, but for our concerns as implement's, the deference in the size
of the prime field is more salient.

Let's start by comparing the tangible impact of this larger curve when it comes
to the bits/bytes:

| Property | secp256k1 | P-521 / secp521r1 |
|---|---:|---:|
| Curve equation modulo $p$ | $y^2=x^3+7$ | $y^2=x^3-3x+b$ |
| Field prime $p$ | $2^{256}-2^{32}-977$ | $2^{521}-1$ |
| Group order $n$ (hex, read down each column) | `FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFE`<br>`BAAEDCE6AF48A03BBFD25E8CD0364141` | `01FFFFFFFFFFFFFFFFFFFFFFFFFFFFFF`<br>`FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF`<br>`FFFA51868783BF2F966B7FCC0148F709`<br>`A5D03BB5C9B8899C47AEBB6FB71E9138`<br>`6409` |
| Gap from the next power of two to $n$ | $2^{256}-n\approx 2^{128.35}$ | $2^{521}-n\approx 2^{258.51}$ |
| 64-bit words per field element or scalar in a full-word layout | 4 | 9, with 9 bits in the top word |
| Conventional classical strength estimate | 128 bits | 256 bits |
| Scalar | 32 bytes | 66 bytes |
| SEC compressed point | 33 bytes | 67 bytes |
| Schnorr verification key | 32 bytes (x-only) | 66 bytes (packed) |
| Schnorr signature | 64 bytes | 132 bytes |
| Verification key plus signature | 96 bytes | 198 bytes |
| MuSig2 public nonce pair | 66 bytes | 132 bytes |


## Seven Spare Bits

So on the surface, the sizes of the data we typically care about have all
roughly doubled. If we zoom closer at the implementation level, we'll see
that if we plainly encode the x-coordinate of a point on the wire, then we actually have 7
spare bits compared to secp256k1

```
secp256k1 — 256 bits
[ xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx ]
  No spare bits.

P-521 — 521 bits in 528 bits
[ 0000000x ][ xxxxxxxxxx ... xxxxxxxxxxxxxxxx ]
  ^^^^^^^
  Seven spare bits.
```

This is because 521 isn't a multiple of 8 (which makes it kinda hard to dictate
on conversation tbh). 

As I get to below, this has some interesting implications as it gives us some
room to encode additional information in the pubkey serialization _without_ any
extra overhead.

This brings along with it some additional implementation concerns. For
example, when handling a schnorr signature $(r,s)$, as [BIP 340](https://bips.dev/340/#verification) dictates,
we need to ensure that $s < n$, where $n$ is the order of the curve.

Remember that:
$$
(s + n)G = sG
$$

From this, it's easy to see that if an implementation naively reduced the
scalar mod $n$ when parsing the sig, then we'd introduce signature malleability.

When I stumbled onto this my first thought was: ok why doesn't this affect
secp256k1 in the same way? Well it does, but $s+n$ only fits in 32 bytes if
$s < 2^{256}-n$. With secp521r1, you can add $n$ _at least 127_ times to
any valid $s$, with it still fitting in 66 bytes (naive encoding).

FWIW, this isn't a huge deal though. We can address it by mandating a
canonical scalar encoding, so we force that $s < n$. This forces all 7 upper
bits to be zero. Just checking those bits isn't enough though, as $n$ itself
also has those 7 bits clear.

Now let's return to the point above, what can we use these extra 7 bits for?

## To x-only or not to x-only

Let's bring back the comparison of secp256k1 vs secp521r1 x-coordinates:

```
secp256k1 — 256 bits
[ xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx ]
  No spare bits.

P-521 — 521 bits in 528 bits
[ 0000000x ][ xxxxxxxxxx ... xxxxxxxxxxxxxxxx ]
  ^^^^^^^
  Seven spare bits.
```

As you can see we have seven spare bits that will always be available in our
canonical encoding. SO MUCH ROOM FOR ACTIVITIES!

Historically Bitcoin went w/ 32-byte x-only pubkeys in Taproot as it let us save
a byte on chain, and it's "easy" to [lift x to the point with even Y](https://bips.dev/340/#specification).
That may be the negation of the original point! In theory this was "easy", but IMO it's caused
Bitcoin devs countless hours of heisenbug debugging (well really 50% of the
time) due to mishandling of encoding, which can cause 1 bit of information to
be dropped which then quickly propagates and leads to invalid signatures
somewhere down the line!

Thankfully with secp521r1, we don't need to worry about any of that. We can
simply use 1 of the spare bits to encode the Y parity:

```
P-521 packed — 528 bits
[ y000000x ][ xxxxxxxxxx ... xxxxxxxxxxxxxxxx ]
  ^
  Y parity.
```

Elsewhere [Gmaxwell](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12) picked up on the same encoding freedom and suggested that
perhaps it could be used to encode an opt-in Tripwire system. What other uses
would we have for such additional bits? For example, they could carry along
other consensus rules... For now our [encoding](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#point-encoding) requires the other 6 bits to be zero.

# Bigger Curve Means More Bytes: Introducing a New XOF 

Let's return back to the larger curve order, as that has some additional
implications.

## Why SHA-512 Isn't Enough

For example in [BIP-32](https://bips.dev/32/#master-key-generation), we split the HMAC-SHA512 output into a
key and a chain code. However in our case, that key is now > 512 bits! Even
if we used _all_ 512 bits for the scalar, the top 9 of the 521 bits would
always be zero. So we'd only ever hit about 1 out of every 512 scalars.
Reducing mod $n$ doesn't change anything here.

If we did this for our signing nonces, then the bias could leak the secret key
after enough signatures. [This happened to PuTTY w/ P-521 ECDSA](https://www.chiark.greenend.org.uk/~sgtatham/putty/wishlist/vuln-p521-bias.html).

Thankfully, this is pretty easy to handle. Just draw more bytes!

## SHAKE256 + Alternatives

Enter [SHAKE256](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.202.pdf).
SHAKE256 is an Extendable-output function (XOF). Basically it's a special
construction that permits arbitrarily long output from fixed input. So in our
case, if we simply sample 66 bytes (528 bits), all the possible scalars are
within reach. So we'll sample 528 bits, then reduce modulo $n$. This still has
some inherent bias as we'll see shortly below, but it's below our $2^{-256}$
target per draw.

If we refer back to that table above, we'll see that depending on the case,
we'll need to extract a varying amount of bytes from our XOF. 

Let $F(x)$ denote a length-prefixed encoding of a byte string, $x$. Then:
$$
F(x)=\mathrm{U64}(|x|)\parallel x
$$

This helps us to implement domain separation, as we can distinguish ("ab", "c")
from ("a", "bc").

Using that we'll define our expansion function as:
```
D(L, tag, inputs...) = SHAKE256(
    F("libp521/v4") || F("SHAKE256") || F(tag) || U64(L) ||
    F(input_1) || ... || F(input_m), L bytes
)
```

Where $L$ and $|x|$ are lengths in bytes, and U64 is 8 bytes, big-endian.

So now when we need to derive some scalar, value, we compose another function
on top of $D$, which views the results as a big-endian integer, then reduces it
modulo the group order:
$$
H(\mathrm{tag},x_1,\ldots,x_m)=
\mathrm{int}_{\mathrm{be}}(D(66,\mathrm{tag},x_1,\ldots,x_m))\bmod n
$$

As an application, our adapted BIP 340 uses $D$ to mask the secret key
before deriving the nonce, and $H$ to construct the challenge, $e$. Here $S$
encodes a scalar and $C$ packs a point, both in 66 bytes:
```
t = S(d) XOR D(66, "schnorr/aux", aux)
e = H("schnorr/challenge", C(R), C(P), m)
```

Both operations re-use our functions in a slightly different way. The 1st wants
all 528 bits as a mask for the serialized secret key, while the other wants a
scalar in the range $[0,n)$.


### SHAKE256 Alternatives

I chose SHAKE256 as it's just the 1st XOF that popped into my head. Some other
options include:
  * [HKDF-SHA512](https://www.rfc-editor.org/info/rfc5869/)
  * [cSHAKE256](https://csrc.nist.gov/pubs/sp/800/185/final)
  * [KMACXOF256](https://csrc.nist.gov/pubs/sp/800/185/final)

HKDF-SHA512 lets an implementation re-use existing HMAC implementations (tho
they're pretty tiny).

cSHAKE256 has a nice built-in customization mode that maybe is useful for other
tings. Perhaps some primitives are better for other use cases than others.

## 66 bytes vs 98 bytes

So my initial implementation started with 98 bytes using the generic sizing
rule in [RFC 9380](https://www.rfc-editor.org/rfc/rfc9380.html#section-5). Since then my little
machine intelligence helpers have actually convinced me that [_66_ bytes may
actually be enough, and come with a nice speed
up](https://github.com/Roasbeef/libp521/pull/12).

The key part of RFC 9380 worth paying attention to here is the sizing rule
for hash_to_field. We can apply it to the scalar field to get a statistical
distance from uniform below
$2^{-256}$ (our target here).

If we plug in their formula in our case, then we get:
$$
L=\left\lceil\frac{521+256}{8}\right\rceil=98.
$$

So you'd read 784 bits, then reduce. 

If we plug in this map this out to some potential candidates and compare with
secp256k1, we get the following table:
Method | One-draw distance, rounded | Consequence |
|---|---:|---|
| secp256k1, 256 bits reduced mod its order | $2^{-127.65}$ | Useful reference for BIP 340 |
| P-521, low 521 bits reduced mod $n$ | $2^{-262.49}$ | Uses the special shape of $n$ |
| P-521, 66 full bytes reduced mod $n$ | $2^{-262.49}$ | Draft 4 uses all 528 bits |
| P-521, 98 full bytes reduced mod $n$ | $2^{-265.04}$ | Original draft, generic bound below $2^{-263}$

So looking at this, reducing 66 bytes vs 98 bytes gets you a distance that's
actually pretty damn close. [That's due to how close $n$ is to $2^{521}$](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#why-66-bytes).
Both 66 and 98 bytes fit in a single 136-byte SHAKE256 output block. Where
we save a squeeze is BIP-32. Add a 64-byte chain code and we're at 130
bytes vs 162 bytes.

I benchmarked this on my M4 Max laptop, with Go 1.27.3. For these BIP-32
inputs the optimization saves us about 135 ns per SHAKE256 call:

Preframed input | Original 162 bytes | Shorter 130 bytes | Time saved |
|---|---:|---:|---:|
| Master | 298.4 ns | 162.2 ns | 45.65% |
| Hardened child | 432.9 ns | 300.0 ns | 30.70% |
| Normal child | 433.8 ns | 299.7 ns | 30.90%

This zooms in a bit and excludes some other aspects of framing, the reduction,
point operations. Just to see the savings we can have on the hash side.


# Updating Bitcoin's Core Cryptographic Primitives

With the baseline knowledge laid out above let's take a tour through the
popular crytographic primitives used in Bitcoin, and how we'd need to update
them to work with secp521r1.

## [BIP-32](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#hd-derivation)

As noted above, BIP-32 splits the output of HMAC-SHA512 into two halves. Our
draft keeps the same child key arithmetic. We replace the expansion, the
scalar mapping, and the point encoding, and go from a 32 to 64 byte chain code.

For a 32-64 byte seed, we'll use modified master tag:
```
master      D(130, "hd/master",   seed)
```

For a normal child, if $k$ is the parent secret, $K=kG$, and $c$ is the 64-byte
chain code we'll use the following mapping tag:
```
normal      D(130, "hd/normal",   c, C(K), U32(i))
```

A hardened child utilize a modified form of: 
```
hardened    D(130, "hd/hardened", c, S(k), U32(i))
```

We then derive the child chaincode as:
```
t = int_be(output[0:66]) mod n
child_chain_code = output[66:130]
```

Above $S$ encodes the scalar in 66-bytes, and $C$ packs the point into 66
bytes. For the master, $t$ is the secret key. For a child, it's the tweak,
so the child key is $(k+t) \bmod n$. We reject a zero master or child key.
A zero tweak is fine.

## [BIP 340 (Schnorr)](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#schnorr-and-batch-verification)

We'll keep the trait of BIP 340 where it XORs a hash of aux input along with a
secret. As noted above, if we're doing away with x-only keys, then we can
actually simplify some key areas of the spec.

If we wrote things assuming x-only keys, then our mapping would look something
like this (in both versions we reject a zero nonce):

```
P  = d'G
d  = d' if has_even_y(P) else n - d'

t  = S(d) XOR D(66, "schnorr/aux", aux32)
k' = H("schnorr/nonce", t, X(P), m)
R  = k'G
k  = k' if has_even_y(R) else n - k'

e  = H("schnorr/challenge", X(R), X(P), m)
s  = (k + e*d) mod n

signature = X(R) || S(s)
```

However if we ditch x-only keys (no bytes savings to be had), we can use this
simplified form:

```
P  = dG

t  = S(d) XOR D(66, "schnorr/aux", aux32)
k  = H("schnorr/nonce", t, C(P), m)
R  = kG

e  = H("schnorr/challenge", C(R), C(P), m)
s  = (k + e*d) mod n

signature = C(R) || S(s)
```

Here's a table that shows some of the existing required checks/operations we
can drop by ditching x-only:
| | X-only | Packed |
|---|---:|---:|
| Public key size | 66 bytes | 66 bytes |
| Signature size | 132 bytes | 132 bytes |
| Secret key normalization | Required | Eliminated |
| Nonce normalization | Required | Eliminated |
| Even-y verification rule | Required | Eliminated |
| Public key matches HD-derived point | Sometimes | Always |

So for a single signer, we can ditch two conditional scalar negations in most
cases. If we look ahead to Musig2, then we can have additional savings as the
protocol today needs to track various parities to make sure everyone derives the
same points.

In our draft spec, we've also updated the [Batch
Verification](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/implementation/batch.md)
technique as well to account for the larger curve.


## [BIP 327 (Musig2)](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#musig2)

Next musig2. Musig2 builds on BIP 340, so just about all our modifications
above also apply here. If we're dropping x-only pub keys and the required
parity tracking, then we can also make some changes to: key agg, nonce
generation, and partial sig algos.

### Key Aggregation

Musig2 lets us combine $u$ keys into one, commonly called key aggregation:
$$
Q = \sum_{i=1}^{u} a_i P_i
$$

We use an ordered list of distinct pubkeys (sorting is optional). As in
[BIP 327](https://bips.dev/327/#key-aggregation), the 2nd distinct key gets a coefficient of 1.
So 1st, we'll adapt `KeyAgg` to use our new expansion functions:
```
L = D(64, "musig/list", C(P_1) || ... || C(P_u))

a_i = 1 if i == 2 else H("musig/weight", L, C(P_i))

Q = a_1*P_1 + ... + a_u*P_u
```

Now the aggregate key `Q` is just a normal pubkey. Our draft rejects a
zero weight or an aggregate key at infinity.

### Nonce Generation and Aggregation


In musig2, each signer generates two secret nonces, $k_{i,1}$ and $k_{i,2}$.
In our draft we can [generate these before we know the other keys or the
message](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#reserving-before-the-roster-is-known).

Each participant then publishes two points:
$$
R_{i,1}=k_{i,1}G,\qquad R_{i,2}=k_{i,2}G
$$

These two points together are now 132 bytes with our point encoding, vs the
66 bytes we enjoy today with secp256k1. We sum each column of points to get
$R_1$ and $R_2$. Our draft rejects infinity for either sum or the final $R$.

We can then compute the nonce coefficient, final agg nonce, and schnorr
challenge as:
```
b = H("musig/binding", C(R_1), C(R_2), C(Q), m)

R = R_1 + b*R_2

e = H("schnorr/challenge", C(R), C(Q), m)
```

### Simplifications Gained by Ditching X-only

By ditching x-only in our modified BIP-340 algo, we're able to get rid of two
conditional negations.

In the multiparty case with musig2, each participant needs to account for
the parity of the aggregate key and aggregate nonce.

If we ignore the key tweaks for a moment, then the two parity corrections we
need to make during BIP 327 are:
$$
g =
\begin{cases}
1 & \text{if } Q \text{ has even y}\\
-1 & \text{otherwise}
\end{cases}
\qquad
h =
\begin{cases}
1 & \text{if } R \text{ has even y}\\
-1 & \text{otherwise}
\end{cases}
$$

Each party will then compute their partial signature as: 
$$
s_i \equiv
h(k_{i,1}+bk_{i,2})+ega_id_i \pmod n
$$

We then need to account for the parity corrections once again when we go to
verify a partial signature:
$$
s_iG =
h(R_{i,1}+bR_{i,2})+ega_iP_i
$$

However with our packed encoding that ditches the x-only trait, we can
_eliminate_ both of these parity accumulators all together!

Our `Sign` just becomes:
$$
s_i = \left(k_{i,1} + b k_{i,2} + e a_i d_i\right) \bmod n
$$

Then `PartialSigVerify` is just:
$$
s_i G \stackrel{?}{=} R_{i,1} + b R_{i,2} + e a_i P_i
$$

Then after verification partial sig agg is:
$$
s=\left(\sum_i s_i\right)\bmod n
$$

If we sum up all the equations, it's easy to see how this works:
$$
\begin{aligned}
sG
&=\sum_i s_iG\\
&=\sum_i(R_{i,1}+bR_{i,2}+ea_iP_i)\\
&=R_1+bR_2+eQ\\
&=R+eQ
\end{aligned}
$$

If we add in [plain key tweaks](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#applying-aggregate-key-tweaks)
that sum to $T$, we use $Q+TG$ in both hashes above and add $eT$ to the sum
of the partial sigs _once_, mod $n$.

We've [proven in Lean](https://github.com/Roasbeef/libp521/blob/codex/packed66/lean/PackedProofs.lean#L61-L75)
that these modifications still satisfy the schnorr verification equation
(more on formal verification later).

We can make a similar set of implications for adaptor signatures too. This post
is pretty long, so I'll leave that out, check out the [proposed spec for more
details](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/specs/packed.md#adaptor-signatures).

# Implementation Consideration

## Mersenne Prime

secp521r1 has a particular prime a [Mersenne
prime](https://en.wikipedia.org/wiki/Mersenne_prime), which is a prime that is
one less than a power of two. If we store a field element in 9 64-bit words,
then only 9 bits of the last word are actually used.

Let's say we multiply two field elements and split the product at bit 521:
$$
xy=L+2^{521}H\equiv L+H\pmod p
$$

So we can actually reduce the product by adding the high part into the low
part, folding in any carry, then checking at the end to see if we need a
final correction or not. My prototype implementation [uses fixed limbs all the
way](https://github.com/Roasbeef/libp521/blob/codex/packed66/internal/curve/field.go).

## Scalar Arithmetic and Montgomery Multiplcation

Things are a bit different when it comes to the scalar operations. For these
products, my implementation uses [Montgomery multiplication](https://github.com/Roasbeef/libp521/blob/codex/packed66/internal/curve/mont.go)
with an optimization from [Botrel and El
Housni](https://doi.org/10.46586/tches.v2023.i3.504-521). You can see the [delta from the
original implementation here](https://github.com/Roasbeef/libp521/pull/9).

## Performance vs Go's stdlib and btcd's secp256k1

With the [point optimizations](https://github.com/Roasbeef/libp521/pull/11) as well, we get a nice speed up compared
to the Go stdlib on my M4 Max. One thing to note w/ [these benchmarks](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/implementation/benchmarks.md#combined-scalar-and-point-operations)
is that we're using decoded limbs, while Go's [elliptic.P521()](https://go.dev/src/crypto/elliptic/nistec.go)
uses big ints at the API boundary and fixed-size arithmetic internally.

| Operation | libp521 | Go P-521 | btcec secp256k1 |
|---|---:|---:|---:|
| Addition | 23.00 µs | 29.14 µs | 8.53 µs |
| Doubling | 22.67 µs | 28.28 µs | 8.44 µs |
| \(kG\) | 113.21 µs | 188.22 µs | 20.77 µs |
| \(kP\) | 470.79 µs | 651.33 µs | 72.96 µs |

I compare against _btcd's_ implementation of secp256k1 to get a sense of what
the larger curve costs us. I'm sure the wizard maintainers of libsecp256k1 can
push things even further re optimizations.

# Formal Verification

During the research and implementation phase I used Lean 4 extensively to
increase my confidence in the implementation, and also modifications to each of
the protocols.

Question | What we check | What could still go wrong |
|---|---|---|
| Is the math right? | Lean 4 maps the fixed-lib arithmetic and group law formulas to field operations. We then run the executable specs against Go. | Algebra can be correct but we implement the wrong transcript. |
| Does the Go code implement it? | Goose translates Go into a form of Lean. Perennial proofs then track ownership, carries, return values, etc. | Anything that has I/O can deviate, compiler timing, etc are open. |
| What does an adaptive peer learn? | [VCVio](https://github.com/Verified-zkEVM/VCVio) lets us define cryptographic security games in Lean 4.| The game may omit a capability or use some idealism or bad reduction not properly bounded|

## Specifying Protocols in Lean

For example if we return to the `Musig2` operations above, we want to show that
if Alice computes her share as dictated, then it satisfies Bob's
`PartialSigVerify` equation. In addition, we want to show that if every share
_does_ verify, then their sum satisfies the normal schnorr equation (assuming
no tweaks here).

The repo contains a Lean proof for the first and second properties:
  * https://github.com/Roasbeef/libp521/blob/codex/packed66/lean/PackedProofs.lean#L61-L65
  * https://github.com/Roasbeef/libp521/blob/codex/packed66/lean/Coordinates.lean#L111-L120

As a first step, I then [used Lean to generate test vectors](https://github.com/Roasbeef/libp521/blob/codex/packed66/lean/MuSigExtensions.lean#L49-L65) to [compare to the Go
implementation](https://github.com/Roasbeef/libp521/blob/codex/packed66/protocols_test.go#L226-L314),
down to [each participant's public nonce pair and partial signature](https://github.com/Roasbeef/libp521/blob/codex/packed66/testdata/packed66/tweaked.txt).
One thing most people don't realize is that Lean 4 is a full blown programming
language! So I can [take/call the
specs](https://github.com/Roasbeef/libp521/blob/codex/packed66/lean/Vectors.lean#L47-L62)
like you would a normal function in a programming langauge to generate all the
vectors.


## Proving the Go Implementation w/ Goose

Using test vectors from the Lean spec is nice and all, but what if we got all
the math right, but then had a bug in our Go implementation that messed up
somewhere on all the bit twiddling? To avoid this drift, we've gone a step
further and utilized Goose.

[Goose translates Go functions into a
form](https://github.com/Roasbeef/libp521/blob/codex/packed66/lean-goose/README.md)
that we can reason about in the context of Lean! This has quickly become one of
my new favorite projects. 

Throughout the repo we use this to connect individual Go functions to the Lean
specification. [Perennial](https://github.com/mit-pdos/perennial/tree/4b18a8f4bb14e57a2eec31007f881afa45711f2e)
lets us reason about the word operations and other lower level items.
There's still some work to do here to [connect all the pieces](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/verification/coverage.md).

## Game-Based Security Proofs w/ VCVio

To further increase confidence that our new protocols are sound, we used
[VCVio](https://github.com/Verified-zkEVM/VCVio), which is a Lean library for
machine-checked cryptographic security proofs [to model our modified
protocols](https://github.com/Roasbeef/libp521/blob/codex/packed66/lean-vcv/README.md).

For example what if Bob chooses his own key, does a bunch of signing rounds,
then gets to decide what to do based on Alice's replies. What can he get her to
sign? What would count as a forgery?

VCVio lets us express these kinds of security games in Lean. In the
[MuSig2 unforgeability game](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/verification/vcvio.md#can-bob-sign-without-alice),
one way to define a forgery is a valid sig for a list of keys including
Alice's, on a message she never released a partial sig for w/ that list.
Just sending her public nonces doesn't count.

We can even [quantify the bias](https://github.com/Roasbeef/libp521/blob/codex/packed66/lean-vcv/P521WideChallenge.lean)
from that decision to move from 98 to 66 bytes.

For those curious to see how existing security games you may know map to VCVio, [check out this walkthrough](https://github.com/Roasbeef/libp521/blob/codex/proof-gaps/docs/wiki/verification/vcvio.md). 

FWIW, there're still some [gaps in our security
proofs](https://github.com/Roasbeef/libp521/blob/codex/packed66/docs/wiki/open-questions.md#security-proof-gaps).
For example, the [Schnorr reduction](https://github.com/Roasbeef/libp521/blob/codex/packed66/lean-vcv/SchnorrEnd.lean#L109-L120)
is for [EUF-CMA](https://csrc.nist.gov/glossary/term/euf_cma) in the ideal XOF model.
For musig2, we still need to get from the aggregate secret to Alice's secret.
The current game also assumes we know the roster at nonce generation time
and doesn't yet cover key tweaks.

# Open Questions

1. Do we want to go with the 66 byte or 98 byte reductions?
2. Should we use SHAKE256 or something else? 
3. Is there a strong reason to actually keep x-only keys?
4. Is there any reason to prefer something like rejection sampling instead of modular reduction? 
5. Should we use the same XOF across all 3 protocols? 
6. Are there any other useful uses of the remaining 6 bits in the point encoding?

-------------------------

arminsdev | 2026-12-16 15:58:32 UTC | #2

Hi @roasbeef,

Thanks for starting these discussions.

Re: BIP32, a few of us have started working through what it would take to support multiple signing algorithms in a BIP32-like derivation scheme. Very much a WIP.

https://github.com/mit-dci/P2MR-Wallet-Proposals/pull/2

The premise is to generalize the secp256k1 specific parts of BIP32 and have each signing algorithm define its specific components in a separate spec, e.g., key length or how to combine parent key material with the PRF output.

> Bigger Curve Means More Bytes: Introducing a New XOF

Key expansion is one of these components. SHAKE is probably the most pragmatic choice, but hardware support seems minimal. So we're looking at HKDF expand instead, since wallets already use HMAC as their PRF. Balancing compatibility with a more idiomatic design appears to be the tough part. Have you looked into how hard it would be to implement or use SHAKE in existing wallet software? Perhaps multi-coin wallets might have the advantage here.

-------------------------

nothingmuch | 2026-12-16 16:36:48 UTC | #3

Expanding a bit on Armin's reply (I'm one of "a few of us")

[quote="roasbeef, post:1, topic:3723"]
1. Do we want to go with the 66 byte or 98 byte reductions?
4. Is there any reason to prefer something like rejection sampling instead of modular reduction?
[/quote]

Rejection sampling should succeed the first trial with overwhelming probability so it seems simpler, more efficient, but perhaps most importantly, secure element SDKs don't seem to provide a reasonable way to reduce mod n, so if rejection sampling is instead preferred it would mean that at least hardened derivation would be possible to do in the SE as opposed to happenning on a general MCU with an SE encrypted secret

I'd advocate not only for rejection sampling but removing the entire modular reduction assumption from the KDF parts of this, so that

[quote="roasbeef, post:1, topic:3723"]
3. Should we use SHAKE256 or something else?
5. Should we use the same XOF across all 3 protocols?
[/quote]

IMO if SHAKE based, KMACXOF256 makes the most sense and is generally available where SHAKE is, as well as reccomended for this purpose, which also supports domain separation if the same XOF is used

However, support for SHA3 in general is not as widespread, so its a tradeoff, HMAC/HKDF would be more compatible but involve many more hashing steps (HKDF means 2x HMAC which itself means 2x SHA512)

If Keccak permutation is available (seems like only in ST33K1M5C), then I personally think a STROBE based alternative to BIP 85 would be a nicer start point since that takes care of KDF *and* provides straightforward AEAD for things like encrypted descriptors with just one hash primitives as opposed to BIP 85's two, it can handle all hardened derivations and by composing with an arbitrary homomorphic key format and taproot commitment.

Pushing the KEM specific details like modular reduction down into the specialized formats would allow watch only support based only on the security assumptions of the signature algorithm. For example, suppose we get isogeny based pubkeys in the future, the same KDF can be used to derive tweaks or hardened child keys, by just shifting the modular reduction step for ECC based schemes to be part of this specialized watch only support, while keeping the KDF for both watch only and hardened derivations uniform (just domain separation and an XOF)

[quote="roasbeef, post:1, topic:3723"]
4. Is there a strong reason to actually keep x-only keys?
[/quote]

Personally I can only see strong reasons to *avoid* x-only (while the rest of the reply is focusing on key derivation, this opinion applies to all of the p521 support)

-------------------------

sipa | 2026-12-16 19:10:10 UTC | #4

Thank you for investigating this! I have been thinking through a few of the same issues.

[quote="roasbeef, post:1, topic:3723"]
1. Do we want to go with the 66 byte or 98 byte reductions?
[/quote]

I see no reason to do anything but generate 521 bits and use it directly. It's true that that relies on the fact that `secp521r1`'s order is so close to a power of two, but the same is true for `secp256k1` and we rely on it there too.

A bias of $2^{-262.49}$ is far more than uniform enough. Even with a bias of $2^{-128}$ it is practically unobservable (you'd need to see over $2^{64}$ cases to distinguish it from uniform).

Specifying rejection sampling is adding complexity for something nobody will ever encounter, and almost nobody is going to test. The modular reduction $\bmod n$ happens inside the signing/tweaking algorithm anyway when arithmetic with it is done, so I don't think there is a meaningful complexity reduction by avoiding it.

[quote="roasbeef, post:1, topic:3723"]
2. Should we use SHAKE256 or something else?
[/quote]

Using SHAKE256 here is very elegant, as it's exactly the kind of primitive we want for generating cryptographic 521-bit uniform values. We can create a tagged variant like we did for SHA-256 in BIP-340 (by prefixing a 136-byte hash of a tag), or using one of the variants with built-in domain separation.

The departure from SHA256 feels unnecessary though, because we don't actually need that much entropy. A possibility would be to leave `t` (in the Schnorr nonce computation) as 256-bit, using 256-bit hashes, but then use a 521-bit expansion/hash to determine the actual nonce `k`.

Aside, the challenge hash `e` in the Schnorr variant should likely stay 256-bit as well; doing so is a pretty dramatic performance increase (prototype based on a libsecp256k1 gains some ~40%. We're looking into whether not using a full-range hash breaks any security proofs.

[quote="roasbeef, post:1, topic:3723"]
3. Is there a strong reason to actually keep x-only keys?
[/quote]

No. I believe the only reason to do so would be to keep things similar to BIP-340 (and everything built on top). I don't think this is a very good reason given how much else (the curve, the hash functions, the nonce generation, the byte encoding, ...) will need to change anyway.

[quote="roasbeef, post:1, topic:3723"]
4. Is there any reason to prefer something like rejection sampling instead of modular reduction?
[/quote]

Do neither. Nobody will ever hit them.

[quote="roasbeef, post:1, topic:3723"]
5. Should we use the same XOF across all 3 protocols?
[/quote]

I think it would be good to use a single construction here, yes.

[quote="roasbeef, post:1, topic:3723"]
6. Are there any other useful uses of the remaining 6 bits in the point encoding?
[/quote]

In the scheme we're considering (https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) public keys would get a prefix byte to indicate their type and hybridization. It is possible to pack those in the same bit, but I'd rather not, as it is a layer violation.

I do think we should bitpack so signatures are 131 bytes instead of 132 bytes, though.

-------------------------

Davidson | 2026-12-16 19:38:52 UTC | #5

Hey @roasbeef. Thank you for your post!

On the implementation side, I’ve been studying P-521, and it looks like there is still room to get good results. I spent some time building a basic C99 [library](http://github.com/davidson-Souza/p521-exp) in a libsecp256k1-inspired style, primarily focused on public verification and double-scalar multiplication.

The main points are variable-time public aG + bP multiplication with independent compile-time generator and arbitrary-point windows. Both are configurable from 2 to 16 bits, with G6/P5 as the defaults. The implementation uses explicit Jacobian formulas: `dbl-2001-b` for doubling   and `madd-2004-hmv` for mixed addition. Their field-operation counts are fairly compact, especially compared with what I initially expected. Arbitrary-point precomputation is performed in projective coordinates for repeated additions, while generator multiples are precomputed during context initialization. The double-scalar multiplication path uses signed-window, wNAF-style scalar recoding. This is pretty close to what `libsecp` already does.

In a preliminary benchmark on a Ryzen 9 9950X3D with 128 GB of DDR5, my implementation and OpenSSL 4.1.1 were in the same range for aG + bP, at approximately 180 microseconds per operation, or roughly 5,400 to 5,600 operations per second. The exact comparison still needs a larger, controlled run with matching compiler flags, sample counts, input corpus, and timing scope.

I’ve also written differential fuzzing checks against OpenSSL, along with cross-checks between the two field backends. So far I haven’t observed any discrepancies, but this is testing evidence, not a security audit or a proof of correctness.

-------------------------

sipa | 2026-12-16 19:39:20 UTC | #6

[quote="nothingmuch, post:3, topic:3723"]
If Keccak permutation is available (seems like only in ST33K1M5C)
[/quote]

Does hardware acceleration support in such devices matter? Is this a performance critical operation for signing devices?

-------------------------

sipa | 2026-12-16 19:51:07 UTC | #7

Very preliminary vibecoded numbers, but this is what I get with a pure-C libsecp256k1-based implementation. I'll publish the code when it's had some human eyes. 

Microseconds per operation, GCC, Zen5. Verification includes pubkey parsing.

| | **256-bit ECDSA** | **256-bit Schnorr** | **521-bit Schnorr** |
|:-|-:|-:|-:|
| **Verify** | 20.84 | 21.04 | 73.36 |
| **Sign** | 11.45 | 8.80 | 33.76 |

-------------------------

edil.medeiros | 2026-12-16 20:07:27 UTC | #8

[quote="sipa, post:7, topic:3723"]
Very preliminary vibecoded numbers

[/quote]

If this is intended to be the embrio of an implementation for deploying the consensus change proposal, I can gather a couple of Vinteum folks that have been reviewing libsecp256k1 during the year to go over it and help move it forward.

-------------------------

Davidson | 2026-12-16 20:07:44 UTC | #9

Nice! I didn't claim any number for the high-level protocols because I also want to take a closer look at whatever the AI did. The preliminary on Zen 5 for mine is \~160ms per op, so clearly much worse than yours.

> I’ll publish the code when it’s had some human eyes.

I would love to take a look.

-------------------------

nothingmuch | 2026-12-16 20:10:57 UTC | #10

[quote="sipa, post:6, topic:3723"]
Does hardware acceleration support in such devices matter? Is this a performance critical operation for signing devices?
[/quote]

I don't know, the reason that compelled me to look into was to find out if commonly used SEs could do the derivation, instead of merely binding an encrypted secret to it and doing the derivation on a general MCU as is the current status quo

-------------------------

jla | 2026-12-16 20:56:06 UTC | #11

[quote="sipa, post:7, topic:3723"]
I’ll publish the code when it’s had some human eyes.

[/quote]

Would love to take a look too (mostly out of curiosity rather than expecting to provide useful feedback).

-------------------------

pzafonte | 2026-12-16 21:48:31 UTC | #12

[quote="sipa, post:7, topic:3723"]
I’ll publish the code when it’s had some human eyes.

[/quote]

Interested in this. Happy to review as well.

-------------------------

aphanley | 2026-12-17 07:26:58 UTC | #13

One severe limitation of BIP32 that might be worth addressing as part of this is that hardened derivation requires access to the full secret key to include in the hash. This is a big problem for multisig using Musig2 or FROST where the group secret key is not any single device or place by design.

This means that neither FROST nor MuSig2 can currently perform BIP32 hardened derivation at the group key level without reconstructing the secret key on a single device, defeating the entire point of the distributed security of multisig.

If we're revisiting the design of BIP32 for a new curve anyway, perhaps this is a good opportunity to consider using a threshold-compatible PRF for hardened derivation, such that the same derivation standard can be used across single-sig, FROST and MuSig2 wallets.

One possible approach would be to use elliptic curve scalar multiplication as the underlying one-way function for hardened derivation. Its homomorphic properties would allow devices holding shares of the secret key to cooperatively evaluate the function without ever reconstructing the group secret key.

Ideally, there would be no distinction in the derivation scheme between a private key held by a single device and one distributed across multiple devices.

-------------------------

sipa | 2026-12-17 20:18:51 UTC | #14

[quote="aphanley, post:13, topic:3723"]
One severe limitation of BIP32 that might be worth addressing as part of this is that hardened derivation requires access to the full secret key to include in the hash.
[/quote]

Trust me, if we could, we would! But it does not appear possible to avoid this, without pairing-based cryptography. And we're certainly not going to adopt that.

-------------------------

roasbeef | 2026-12-18 03:38:55 UTC | #15

[quote="arminsdev, post:2, topic:3723"]
Have you looked into how hard it would be to implement or use SHAKE in existing wallet software?
[/quote]


No, not yet. I agree that HKDF could be easier for wallets that already have HMAC-SHA512. FWIW the Go stdlib ships with both a [SHAKE256](https://pkg.go.dev/crypto/sha3) and [HKDF](https://pkg.go.dev/crypto/hkdf) implementation. SHAKE256 is also more efficient relative to HKDF-SHA512 re the amount of required compression blocks. 

[quote="nothingmuch, post:3, topic:3723"]
so if rejection sampling is instead preferred it would mean that at least hardened derivation would be possible to do in the SE as opposed to happenning on a general MCU with an SE encrypted secret
[/quote]

TBH, I'm not super familiar with the capabilties of Secure Elements. Given that they've been used to support ECDSA signatures on Bitcoin in the past, wouldn't this entail that they do have the ability to compute modular reductions already? Or that they don't expose arbitrary modular reduction via nice APIs? 

[quote="sipa, post:4, topic:3723"]
I see no reason to do anything but generate 521 bits and use it directly.
[/quote]

Yeah I think that would serve to simplify things a bit, and result in a further speed up. 

So IIUC we'd go from this (pseudo-Go):
```go
func hashScalar(tag string, inputs ...[]byte) Scalar {
    buf := expand(66, tag, inputs...)

    return reduceWide(buf)
}
```

to this:
```go
func hash521(tag string, inputs ...[]byte) [66]byte {
    buf := expand(66, tag, inputs...)

    buf[0] &= 0x01

    return [66]byte(buf)
}
```

A basic benchmark against my repo yields a around a 10% performance improvement, on a busy machine so could yield even better results (for the BIP hardened hash+split). 

[quote="sipa, post:4, topic:3723"]
Aside, the challenge hash `e` in the Schnorr variant should likely stay 256-bit as well; doing so is a pretty dramatic performance increase (prototype based on a libsecp256k1 gains some \~40%. We’re looking into whether not using a full-range hash breaks any security proofs
[/quote]

Indeed, I'm able to reproducible a speed up within that magnitude as well. 

[quote="sipa, post:4, topic:3723"]
We’re looking into whether not using a full-range hash breaks any security proofs.
[/quote]

[I took a crack at updating the mechanized VCVio EUF-CMA security proof in the repo](https://github.com/Roasbeef/libp521/blob/schnorr/short-challenge/docs/wiki/verification/schnorr-short.md). It appears that the existing single signer reduction still works with the 256-bit challenge. Needs more expert eyes, would consider it to be complementary to security proofs produced by actual domain experts. 

[quote="sipa, post:4, topic:3723"]
I do think we should bitpack so signatures are 131 bytes instead of 132 bytes, though.
[/quote]

So basically we combine the two "headers" for R+S into one? 

Visualizing the difference as I understand it: 
```
132 bytes: [y000000x][65 bytes of x][0000000s][65 bytes of s]
131 bytes: [y00000sx][65 bytes of x]           [65 bytes of s]
```

We'd want to make it still canonical though,  so we'd require those 5 empty bits to be empty during parsing.

-------------------------

darioAnongba | 2026-12-18 15:26:38 UTC | #16

@roasbeef, I've been working on an independent Rust implementation of the P-521 wallet primitives proposed here, using RustCrypto's `p521` crate as the arithmetic backend. Basically a port of your Go lib in rust.

https://github.com/darioAnongba/libp521-rs

The goal was to have a second implementation to test the proposed specifications against.

It currently implements:

* Schnorr signing and randomized batch verification.
* BIP32-style private and public derivation.
* MuSig2 with additive tweaks, preprocessing and early nonce reservations.
* Adaptor signatures.

I've also been testing interoperability directly against the Go implementation, with one signer in Rust and another in Go, exchanging nonces and partial signatures. Both implementations independently assemble and verify the same final signature.

A few observations:

**SHAKE256**

On the Rust side, integrating SHAKE256 was fairly straightforward using RustCrypto's existing `sha3` crate. I can't speak to hardware wallet constraints yet.

**256-bit challenges**

Interestingly, I didn't observe a significant verification speedup from shortening the challenge alone. RustCrypto's generic scalar multiplication still iterates over the full scalar width, so taking advantage of this would require a specialized multiplication path.

**131-byte signatures**

I'd independently implemented the same packing suggested by @sipa and now proposed in your [#17](https://github.com/Roasbeef/libp521/pull/17). All seven compact signature vectors matched byte for byte.

**Benchmark**: [see here](https://github.com/darioAnongba/libp521-rs/blob/eab84052a6eb30df05830a699bbc02b09aaf773b/BENCHMARKS.md)

| **Operation** | **Rust µs** | **Go µs** | **Rust / Go** |
|----|----|----|----|
| adaptor/pre-sign | 431.93 | 829.91 | 0.52× |
| batch/verify-8 | 813.17 | 3570.54 | 0.23× |
| hd/hardened-private | 0.97 | 0.62 | 1.56× |
| hd/normal-private | 71.97 | 112.21 | 0.64× |
| musig2/two-party-round | 3066.93 | 7180.59 | 0.43× |
| schnorr/sign+self-verify | 440.03 | 792.64 | 0.56× |
| schnorr/verify | 297.75 | 586.62 | 0.51× |

(*produced with GPT Astra 6.3*).

Happy to keep tracking the evolving drafts.

-------------------------

sanket1729 | 2026-12-20 06:45:42 UTC | #17

[quote="nothingmuch, post:3, topic:3723"]
Personally I can only see strong reasons to *avoid* x-only (while the rest of the reply is focusing on key derivation, this opinion applies to all of the p521 support)

[/quote]

Strong agree. I’m strongly in favor of keeping the y-parity bit for P-521. I’ve worked on Taproot tooling in the `rust-bitcoin` and `rust-miniscript` ecosystem, including MuSig2 descriptors, and x-only keys have been a major headache. The tricky part is keeping track of which point a key represents as it moves through derivation, aggregation, and Taproot tweaking.

[BIP 327](https://bips.dev/327/#applying-tweaks) is a good example of that dance. You start with compressed individual keys, then distinguish between plain tweaks and x-only tweaks on the aggregate key. An x-only tweak can require negating the aggregate point before applying the tweak, and that sign change has to be carried forward. When you finally sign, you have to account for the parity of the tweaked aggregate key and, separately, the parity of the aggregate nonce. I found that sequence genuinely difficult to reason about, especially when tracing a descriptor all the way through to signing.

-------------------------

eigmax | 2026-12-23 00:27:57 UTC | #18

I looked at the multisignature side of this question: two-round MuSig2 on P-521 where the challenge is a 256-bit integer used without reduction.

**Paper:** [A 256-Bit Challenge for Two-Round Schnorr Multisignatures on P-521](https://github.com/GOATNetwork/MuSig2-P521/blob/main/docs/paper/MuSig2-P521.pdf)

**Why the existing MuSig2 proof doesn't carry over directly.** The MuSig2 paper by Nick, Ruffing and Seurin ([NRS](https://eprint.iacr.org/2020/1261)) proves security in two steps:

- **Theorem 2** covers plain MuSig2, where every key gets a random weight.
- **Theorem 3** covers MuSig2\*, the variant used by BIP 327 and libp521, where the second key gets weight 1. It does this by reduction to Theorem 2: rescale the aggregate key by some nonzero $t$ and the challenge by $t^{-1}$. The verification equation is unchanged, and the simulation relies on a uniform challenge in $\mathbb{F}_n$ still being uniform after multiplying by $t^{-1}$.

With a 256-bit challenge that last step fails. A uniform integer in $[0, 2^{256})$ multiplied by $t^{-1}$ is not uniform in $[0, 2^{256})$; it is spread over a different subset of $\mathbb{F}_n$. So Theorem 3 cannot be reused. The paper instead adapts the Theorem 2 argument to handle the weight-1 key directly, without ever rescaling the challenge. Single-signer Schnorr has no key aggregation and no such rescaling step, so this is consistent with the single-signer result above.

**What is analyzed.** Untweaked, two-nonce MuSig2:

- ordered lists of distinct keys, with a 512-bit list digest;
- 528-bit weights and binding values reduced mod $n$, with weight 1 at the second position;
- a 256-bit challenge.

In the security game the adversary sees each session's nonce pair before choosing that session's list and message. The honest key may sit at any position, including the unit-weight one. Nonces are ideal and independent. The reduction extracts the honest signer's own secret key.

**Result.** For a classical algebraic adversary in the ROM with at most $s$ signing sessions, there is an AOMDL solver with $2s+1$ challenges and at most $2s$ logarithm queries such that

$$\mathrm{Adv}^{\mathrm{EUF\text{-}CMA}} \le \mathrm{Adv}^{\mathrm{AOMDL}} + \Delta.$$

The challenge width contributes exactly

$$C(s + sB + 1)\cdot 2^{-256},$$

where $B$ and $C$ bound binding and challenge records, including private reads. The remaining terms cost about $2^{-512}$ to $2^{-521}$ per target, so this term dominates $\Delta$.

The main technical point: a fresh binding value triggers a nested challenge read. The proof shows that scanning only earlier challenge records suffices for the final rank argument, and that every target a fresh challenge could hit is fixed before that challenge is drawn.

**Reading the bound.** Like NRS Theorem 2, this is a reduction, not a bit-security number. A number comes from plugging in a hardness assumption for AOMDL on P-521 and query budgets; Corollary 1 does this transfer. The challenge term grows roughly like $s\,Q^2/2^{256}$ for $Q$ hash queries and $s$ sessions. It reaches 1 near $Q \approx 2^{128}$ for one session, $2^{113}$ for $2^{30}$ sessions, and $2^{96}$ for $2^{64}$ sessions. So with a 256-bit challenge the reduction supports roughly a 128-bit-class guarantee, not the nominal 256 bits of P-521. For comparison, NRS's $26q^3/2^{256}$ for secp256k1 MuSig2 reaches 1 near $q \approx 2^{84}$. The proofs have different shapes, so this is only an order-of-magnitude comparison. These are losses in the reduction, not known attacks.

**What it does not cover.** The theorem excludes:

- concrete nonce derivation;
- tweaks, adaptor signatures and repeated keys;
- randomized batch verification;
- adversaries working on raw bytes. The game is stated over typed group elements and scalars with no raw hash port, so the 132- vs 131-byte encoding is also outside it.

**Lean.** The [Lean development](https://github.com/GOATNetwork/MuSig2-P521/blob/main/formal/lean/README.md) uses Lean 4 with no external libraries and only the standard axioms. It checks:

- the correspondence between the typed simulator states and the abstract machine, with the step count of Lemma 7;
- the inequality of Theorem 1, with the same $\Delta$, as a finite counting statement over an abstract group of order $n$ with $2^{528} \le 129n$. The adversary is deterministic, stays within the budgets, and supplies valid algebraic representations;
- Corollary 1 for that instance;
- the same inequality for a group of order $n$ equal to the order of secp521r1, after proving $n$ prime in Lean with Pocklington's criterion.

Points are opaque names with a logarithm, so the curve arithmetic itself is not modelled. For the byte encoding, Lean proves only that typed hash inputs with the same encoding are equal; there is no byte-level adversary. Section 8 of the paper lists exactly what is covered.

-------------------------

