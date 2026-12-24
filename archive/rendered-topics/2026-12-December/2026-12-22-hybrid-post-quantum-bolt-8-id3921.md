# Hybrid Post-Quantum BOLT 8

roasbeef | 2026-12-22 06:01:33 UTC | #1

This post continues my existing series on exploring some concrete designs to
make LN fully PQ/hybrid. This is the 3rd post in this series, the first covered
[onion
routing](https://delvingbitcoin.org/t/hybrid-post-quantum-onion-routing-for-lightning-network/3473),
and the second [covered various channel
designs](https://delvingbitcoin.org/t/hybrid-post-quantum-lightning-channels/3575).

Compared to the others this one is pretty short as there isn't really a huge
design space here.

The TL;DR is that:
  * We can just use [Post Quantum
    Noise](https://github.com/noiseprotocol/noise_update/blob/10c739fd65b4492fd78fb3823957d6a3e35a6cd2/NoiseMLKEM.md)
    out of the box.

  * Combined pubkeys are ~1.2 KB each so we'll likely start to refer to
    nodes as the tagged hash of their keys. Two potential options for that.

  * We can also enable nodes to rotate their transport key, depending on which
    option we pick re tagged hash above.

For those curious re the raw details, see this draft specification for a [drop
in replacement for BOLT
8](https://github.com/Roasbeef/pq-bolt-noise/blob/90a81450ac17d5774c5ead893cf52bcee02533c5/docs/spec/pq-transport.md).
The repo also includes: a [Go
implementation](https://github.com/Roasbeef/pq-bolt-noise/blob/90a81450ac17d5774c5ead893cf52bcee02533c5/machine.go#L118)
that matches lnd's existing `brontide.Machine`, and an [executable Lean version
of the modified
handshake](https://github.com/Roasbeef/pq-bolt-noise/tree/main/docs/formal/lean).

# BOLT 8 Today

As a quick refresher, today we use `Noise_XK_secp256k1_ChaChaPoly_SHA256`,
which is a standard noise handshake, using Bitcoin's existing favorite hash
function and curve. The `XK` portion gives us some additional information here,
namely that: the responder's static key is known to the initiator already (`K`)
and that the initiator's static key is transmitted in an encrypted form during
the handshake (`X`).

Using the Noise handshake language we can write out the protocol execution as
so:

```text
XK:
  <- s
  ...
  -> e, es
  <- e, ee
  -> s, se
```
Briefly, each token above denotes a particular operation involving DH
operations and hashing into a running shared transcript:
  * `s`: static key of the sender
  * `e`: fresh ephemeral key
  * `es`, `ee`, `se`: ECDH with the denoted keys


# PQ Noise: ML-KEM Handshake Modifications

[As Moxie explained recently ML-KEM isn't a drop in
replacement](https://confer.to/blog/2026/12/hybrid-noise/). ECDH is
non-interactive, if two parties know each other's pubkeys, then they can arrive
at a fresh shared secret w/o any further communication. A KEM on the other hand
is basically hybrid encryption: one side encrypts a secret to the other, it's
no longer symmetric. 

To update Noise to be PQ Hybrid, all `e` and `s` keys now become _PQ hybrid_
public keys. Each DH token is now replaced by a KEM token: the sender
encapsulates a fresh secret to the receiver's KEM public key, then sends over
the ciphertext. Each secret is mixed into the running chaining key (while the
transcript hashes in each message) to incrementally derive a stronger
authenticated shared secret.

# PQ Hybrid BOLT 8

In my earlier [post back in May](https://delvingbitcoin.org/t/2479) I proposed
that we either just do a PQ handshake inside of the existing noise channel, or
figure out a combined hybrid scheme. Since then we now have an early draft of
[ML-KEM for
Noise](https://github.com/noiseprotocol/noise_update/blob/10c739fd65b4492fd78fb3823957d6a3e35a6cd2/NoiseMLKEM.md).
It has basically every thing we need, so rather than roll something fresh, we
can just use it entirely as drafted.

As a bonus, compared to the PQ in classical route, authentication will now be
PQ from the very start. If we went with PQ _within_ classical, then it'd be
possible for a quantum attacker to impersonate an existing node.


## Attempt 1: Direct Translation

Luckily, there's a direct translation of our existing `XK` handshake to PQ
Noise, `X1Kmlkem`:

```text
X1Kmlkem:
  <- s
  ...
  -> e, skem
  <- ekem
  -> s
  <- skem
```

This looks very similar to the existing handshake, but we've done away with the
prior plain DH tokens, for our new KEM versions:
  * `ekem` sends a KEM ciphertext using the receiver's ephemeral key
  * `skem` sends a KEM ciphertext using the receiver's static key

For the most part, this just works. However if you glance at it a bit more
closely, the `<- s` sticks out a bit. Remember that in PQ Hybrid land when it
comes to transport encryption, we no longer have small keys. Indeed the
combined hybrid key with P521 and ML-KEM-768 is 1.2 KB. Today with lnd you can
connect to another node on the CLI with `lncli connect pubkey@host:port`. If
`pubkey` is now 1.2 KB, then UX is pretty horrible as now you need to paste in
a massive string, display that on explorers, etc, etc. 

Instead of needing to know the entire key ahead of time, I propose that the
initiator only needs to know a hash of it. This lets us use a more relaxed
handshake pattern, yet still maintain our identity hiding feature (prevents a
3rd party from enumerating which keys you might know of).

## Connection w/ a Key Hash

By itself, a KEM can't authenticate with just a hash, so we'll shift to a model
where the responder actually sends its full key during the handshake (opposite
of how it is now). Once again we can just select an existing handshake that
does this for us: `X1X1mlkem`. If we stop here, then we'd give up the identity
hiding property that we have today. Luckily we can fix this just by adding a PSK
(pre-shared key) which is mixed into the handshake right at the start (it's
never actually sent over the wire). In our case the PSK will just be the hash
of the node's transport key (which is itself two keys, remember we're in PQ
Hybrid land).

The final handshake ends up looking something like:

```text
X1X1psk0+mlkem:
  -> psk, r, e
  <- ekem, s
  -> skem, s
  <- skem
```

We'd then derive `psk` as a tagged hash that we'll call the transport ID:
```text
transport_id = H_tag("lightning/transport_id", transport_pubkey)  
```

The extra `r` is just a random nonce selected for each connection. As the PSK
is public, and the same for every connection to a given node, w/o `r` the key
used for the act 1 tag would be identical across connections, so we'd end up
re-using the same key+nonce each time.

Using an existing cut out in the handshake, we ensure that if the initiator
doesn't actually know the transport ID, then the connection just hangs up w/o
revealing any further information. The transport ID is easily computable from
the transport key from the existing gossip network.

Finally note that compared to BOLT 8 we add an extra act, Act 4, as the
responder needs to send over a secret encapsulated with the initiator's long
term static key.

The BOLT 8 handshake messages have an existing 1 byte version prepended to each
message, so we have a clear update path. With the extra required checks, the
final handshake looks something like:

```mermaid
sequenceDiagram
    participant I as Initiator
    participant R as Responder
    Note over I: only knows the transport ID
    I->>R: Act 1: version | r | ephemeral pk | tag
    Note over R: wrong transport ID? hang up, send nothing
    R->>I: Act 2: version | ct to initiator ephemeral | enc(responder static pk) | tag
    Note over I: hash the key, check it against the transport ID BEFORE act 3
    I->>R: Act 3: version | enc(ct to responder static) | enc(initiator static pk) | tag
    Note over R: learns who the initiator CLAIMS to be
    R->>I: Act 4: version | enc(ct to initiator static) | tag
    Note over I: responder is authenticated
    R->>I: init (can go in the same flight as act 4)
    I->>R: init
    Note over R: initiator is authenticated
```

If we parameterize with ML-KEM-768 and P-521, then the entire handshake takes
around ~7.3 KB. Such is the price of post quantum hybrid security...

| Scheme | Public key | Ciphertext | Act 1 | Act 2 | Act 3 | Act 4 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| BOLT 8 today | 33 | - | 50 | 50 | 66 | - | 166 |
| **ML-KEM-768 + P-521** | 1,250 | 1,154 | 1,283 | 2,437 | 2,453 | 1,187 | **7,360** |

So we go from just under 200 bytes instead to ~7 KB!


Following all the dictated naming conventions for Noise, we end up with our
final handshake protocol name:

  * `Noise_X1X1psk0+mlkem_MLKEM768+P521packed_ChaChaPoly_SHA256`

# Open Questions

1. Do we want to key off a different hash instead? Or even do away with the
   transport ID hash all together?

2. Do we need any extra protocol level negotiation beyond the existing unused
   version byte in the handshake messages?

3. The version byte isn't actually hashed into the final transcript today,
   should we include it in the 1st tag/AD?

4. Is ML-KEM-768 the right level? If we were to match the existing security
   level of say secp256k1, then we'd map to ML-KEM-512.

-------------------------

ahmet-kurt | 2026-12-22 18:17:14 UTC | #2

Hi Laolu,
I find it a little surprising that there is no mention of PQLN in any of your posts regarding post-quantum Lightning. We proposed PQ versions of 5 off-chain layers of Lightning and later, I even ran 2 PQLN nodes on mainnet (I posted on my X acc). You commented on my initial delving bitcoin post but I think no one else gave any further comments on the thread. I invite all (you first) to dig into PQLN and compare it with your proposal so we can decide on the best way forward!

-------------------------

kaloudis | 2026-12-24 04:31:29 UTC | #3

Hey Laolu, greatly appreciate all your write-ups on Delving and prototypes.

We implemented `pq-bolt-noise` and `pq-sphinx` in Rust and verified byte-for-byte against your `testdata/vectors.json` for ML-KEM-768+P521packed (all 4 acts plus the 500/1000-message key rotations) as well as all three `pq-sphinx` suites (ML-KEM-768, DHKEM-secp256k1+ML-KEM-768, and DHKEM-P521+ML-KEM-768).

X1X1psk0+mlkem works cleanly in practice: mutual PQ auth in Act 4, 32-byte `transport_id` URIs, and deferred responder authentication until the first transport header decrypts all coexist smoothly with classical BOLT 8 on the same port.

A few concrete interop points from implementing all three layers together:

1. **Unifying P-521 encoding**: ML-KEM-768+P521packed, your channel draft, and bip-p521-schnorr (`0xc2`) all use 66-byte P521packed, whereas DHKEM-P521+ML-KEM-768 still uses 67-byte SEC 1 compressed and puts the DHKEM half first instead of ML-KEM first. Moving DHKEM-P521+ML-KEM-768 to P521packed (with matching half ordering) would let implementations share one P-521 codec across L1 script, channels, BOLT 8, and BOLT 4.

2. **Version byte in Act 1 AD (Open Question #3)**: +1 to hashing the 1-byte version prefix into Act 1's transcript/AD so it matches `pq-sphinx` binding `version` into every hop's onion HMAC.

3. **Draft version bytes & TLV assignments (ADR-004 key separation)**: Keeping separate static keys for BOLT 8 transport, BOLT 4 onion, and gossip is clean, and deterministic seed derivation via SHAKE-256 makes mobile restore straightforward without separate key backups. If you have preferred placeholder values for the non-zero handshake/onion version bytes and `node_announcement` / `update_add_htlc` odd TLVs, happy to align on those early.

4. **Channels**: For channels we are negotiating a 2-tier P2MR (`0xc2`) ladder, preferring secp256k1 + P-521 fast / triple-bagged secp256k1 + P-521 + SHRINCS emergency, with a fallback to your 2-leaf P-521 / P-521 + SHRINCS tree for interop. Part of me thinks there will be demand for single-leaf 'triple-bagged' channels, for those who don't want an ECC-only fast leaf exposed if ECC breaks. I appreciate all efforts to minimize fingerprinting, but I think some flexibility should be considered given the uncertainty and speculation.

Would love to run a live cross-implementation handshake, PQ Sphinx, and channel interop test against your Go prototypes once you have a test peer up, whether it be on [SHRINCSnet](https://shrincsnet.com/) or another test network that emerges.

-------------------------

