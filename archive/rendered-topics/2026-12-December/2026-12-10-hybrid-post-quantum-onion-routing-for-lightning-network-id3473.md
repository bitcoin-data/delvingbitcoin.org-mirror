# Hybrid Post Quantum Onion Routing for Lightning Network

roasbeef | 2026-12-10 02:46:23 UTC | #1

Hi y'all,

A few months ago I made an over arching post on the topic of "Post Quantum
Lightning". The post focused mainly on high level concerns: how big would
signatures be, which signatures make sense, etc, etc. Since then, then
landscape has shifted substantially. There's widespread fear in the market that
256-bit curves may actually be weaker than we thought. This has prompted
Bitcoin developers to put forth more concrete proposals, which gives us L2
protocol designers a better idea w.r.t the primitives we may have at our
disposal in the near future.

Over the past few days, I've picked up this line of research more directly to
get a better sense of the various lower level design considerations that would
go into making a PQ Lightning Protocol. This post will focus on some of the
concrete design considerations related to PQ Sphinx. I'll keep this post
slightly higher level, focusoing on the salient traits of the design I'm
currently considering, as well as some of the open design options.

For more
detail, [see this repository on my
Github](https://github.com/Roasbeef/pq-sphinx), which includes:

  * [A complete specification to replace BOLT 4](https://github.com/Roasbeef/pq-sphinx/blob/c11fb2d93077e85dcc1efe09542670dd3b72a016/docs/spec/pq-onion-routing.md).
    * Note that this doesn't yet included: route blinding, Trampoline, or attributable failures.
  * [A generic KEM-Combiner package to explore the design space](https://pkg.go.dev/github.com/roasbeef/pq-sphinx@v0.0.0-20261208015302-4c390a45aef8/kem).
  * [A working PoC implementation using the various KEM Combiner primitives](https://pkg.go.dev/github.com/roasbeef/pq-sphinx).
  * [A wiki that organizes all of the above into an easily navigable form](https://github.com/Roasbeef/pq-sphinx/blob/c11fb2d93077e85dcc1efe09542670dd3b72a016/docs/wiki/overview.md).
  * [A Lean 4 model of the packet format, along with machine-checked proofs of construction + processing round trip. This then also covers KEM encapsulation+decapsulation, for any KEM that can provide a corresponding proof.](https://github.com/Roasbeef/pq-sphinx/blob/c11fb2d93077e85dcc1efe09542670dd3b72a016/docs/formal/lean/README.md).

<div data-theme-toc="true"> </div>

# Post Quantum Onion Routing & KEMs

As mentioned in my earlier post, the primary thing that needs to change when it
comes to BOLT 4 (Sphinx), in a PQ world is the Key Encapsulation Mechanism.
With ML-KEM, we don't get to enjoy the same Non-Interactive Key Exchange
properties we do today with ECDH. In practice, this means that the onion
packets get much larger, as we can no longer include the group element in the
packet with a hop re-randomizing it for the next hop.

Aside from that, pretty much everything can stay the same as we already utilize
stream ciphers and XOFs, which permit us to continue to extract cryptographically
random bytes from the new shared secrets that we'll negotiate.

Here's a diagram that outlines the packet cosntruction process: 
```mermaid
flowchart TD
    A["Route: pk[0..n-1], payload[0..n-1], associated data ad"] --> B

    subgraph KEM["Per hop i: hybrid encapsulation"]
        B["Encaps to pk[i] with fresh randomness"] --> B1["DHKEM half: ct1 = ephemeral point, ss1"]
        B --> B2["Lattice half: ct2 = ML-KEM ciphertext, ss2"]
        B1 --> C["ct[i] = ct1 || ct2"]
        B2 --> C
        C --> D["ss[i] = HMAC(ss1, label || 0x01 || ct[i]) XOR HMAC(ss2, label || 0x02 || ct[i])"]
    end

    D --> E["rho[i] = HMAC('rho', ss[i])<br/>mu[i] = HMAC('mu', ss[i])"]
    E --> F["Compute filler from the rho[0..n-2] streams"]
    F --> G["routing_info = R random bytes<br/>next_hmac = 32 zero bytes"]
    G --> H

    subgraph WRAP["For i = n-1 down to 0"]
        H["Build frame i: length || payload[i] || next_hmac || ct[i+1]<br/>(the last frame has no ciphertext)"] --> I["Shift routing_info right by the frame length, write the frame at the front"]
        I --> J["XOR routing_info with the ChaCha20 stream for rho[i]"]
        J --> K["If i = n-1: overwrite the tail with the filler"]
        K --> L["next_hmac = HMAC(mu[i], version || ct[i] || routing_info || ad)"]
        L -->|"next i"| H
    end

    L --> M["Packet = version || ct[0] || routing_info || next_hmac"]
```

Here's what processing would look like at each hop:

```mermaid
flowchart TD
    A["Receive: version || kem_ciphertext || routing_info || hmac"] --> B{"Length is 1 + C + R + 32<br/>and version is known?"}
    B -->|no| X["Reject"]
    B -->|yes| C

    subgraph KEM["Hybrid decapsulation with the hop's key"]
        C["Split kem_ciphertext into ct1 || ct2"] --> C1["DHKEM half: ss1"]
        C --> C2["Lattice half: ss2"]
        C1 --> D["ss = HMAC(ss1, label || 0x01 || ct) XOR HMAC(ss2, label || 0x02 || ct)"]
        C2 --> D
    end

    D --> E["mu = HMAC('mu', ss)<br/>rho = HMAC('rho', ss)"]
    E --> F{"HMAC(mu, version || kem_ciphertext || routing_info || ad)<br/>equals hmac, and Decaps succeeded?"}
    F -->|no| X
    F -->|yes| G["XOR routing_info with the ChaCha20 stream for rho"]
    G --> H{"Frame at the front parses<br/>and fits in R bytes?"}
    H -->|no| X
    H -->|yes| I{"Replay tag already seen?"}
    I -->|yes| X
    I -->|no| J["Record the replay tag"]
    J --> K{"next_hmac all zero?"}
    K -->|yes| L["Final node: deliver the payload"]
    K -->|no| M["Forward: version || next_kem_ciphertext ||<br/>remaining routing_info extended with rho stream bytes || next_hmac"]
```

## ML-KEM

ML-KEM is the current widely used and NIST standardized KEM. It's based on hard
problems related to structure lattices like ML-DSA.

The ciphertext (think of it like hybrid encryption) for an ML-KEM key comes out
to ~1.2 KB, compared to just 33/32-bytes for the existing ECDH system that we
use today. If we return to the question if we should deploy a hybrid option or
not (ofc we should!), then comparing these two values, we don't really lose
much at all by using a hybrid KEM combiner.

If we assume P-521+ML-KEM-768, then each hop now requires 1,287 bytes, which is
already nearly larger than the existing Sphinx packet format deployed today
(for 20 hops). If we want to scale that up to 6 hops, we get up to 7,755 bytes,
and 25,773 bytes for 20 hops. If we maxxed out the 65 KB packet, then we'd get
up to 50 hops, but I don't think we need anywhere near that much.

## Kaiburr + FrodoKEM

Recent papers published by the major AI Labs in the U.S have caused some to
question the true security of lattice based schemes like ML-KEM based on
structured lattices. Luckily an alternative lattice based KEM, called
[FrodoKEM](https://frodokem.org/) is also undergoing standardization as an
alternative that instead relies on _unstructured_ lattices.

[Kairburr](https://eprint.iacr.org/2026/2730) proposes a modification to the
base ML-KEM, scaling to much larger module ranks, to give additional breathing
room w.r.t security compared to the base ML-KEM. The tradeoff is that the
[public keys and ciphertexts are 2-6x as
large](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/wiki/concepts/packet-sizes.md#the-tables).

FWIW, Kaiburr is rather new compared to ML-KEM, and lack mature implementations
compared to ML-KEM. As an example, the [Go standard library ships today with an
implementation of ML-KEM that can be used out of the
box](https://pkg.go.dev/crypto/mlkem).

The Lean model, written spec, and sample Go code in my `pq-sphinx` repo
contains a generic Hybrid KEM combiner that's capable of slotting in any
combination of these schemes (eg: can combine Kaiburr and FrodoKEM into a
composite KEM). FrodoKEM isn't implemented in the repo today, but it's modeled.

With all that said, I think a reasonable first deployment would start with
ML-KEM at a reasonable security level (eg: ML-768). 

The next operative question is: what KEM combiner should we use?


# KEMs and KEM Combiners

[KEM combiners](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/wiki/concepts/hybrid-kems.md)
can be used to combine two KEMs into a single one, such that the strength of
the KEM is upheld if _either_ of the schemes are strong. This can be applied to
`>` 2 KEM as well depending on the scheme. 

The process of constructing a secure KEM combiner is somewhat suprisingly
difficult. As an example, a simple KEM Combiner you might think of like XOR'ing
the two outputs isn't CCA secure. Therefore, it's best that we reach for
existing secure KEM combiner protocols.

In the `pq-sphinx` repo uses the scheme published in the [KEM Combiners paper
by Giacon, Heuer and Poettering](https://eprint.iacr.org/2018/024).

If `ct1` is ephemeral ECDH key, `ct2` is the KEM ciphertext, `ss1` is the ECDH
shared secret, `ss2` is the decapsulated KEM secret, then we arrive at a final
shared secret via:
```
ct = ct1 || ct2
ss = HMAC-SHA256(key = ss1, "pq-sphinx/hybrid/" || name || 0x01 || ct)
 XOR HMAC-SHA256(key = ss2, "pq-sphinx/hybrid/" || name || 0x02 || ct)
```

This gives us a KEM that retains IND-CCA2 security if at least one of the KEMs
retains this property.

On the wire, we transmit both KEM ciphertexts alongside in the Sphinx packet. A
node derives the shared secret, checks the HMAC, then processes as normal.

# Blinded Paths & Trampoline

As as the Sphinx packet and processing is roughly the same aside from the KEM
step, route blinded also carries over rather easily. However, given that we
lose our base NIKE (replaced with the Hybrid KEM), we can't rely on the
existing trick where the receiver is able to derive blinding tweaks, that are
used to randomize the true public keys of the nodes in the final route.

Just like before, we can't rely on the per-hop re-randomization like we did.
Instead, we need to explicitly drop off a KEM key pair for each hop. Within
this paradigm, we actually have a few options.

### [Delegated Key](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/wiki/concepts/route-blinding.md#construction-a-a-delegated-key)

With this option, the receiver derives a fresh KEM ciphertext, for each hop. It
then uses the shared secret (encrypted in the ciphertext) to drive a new key
pair for the target node based on the shared secret (doesn't factor in the key
of the node itself, as there's no additive homomorphism). This new key pair
becomes the blinded node ID. A hop then decapsulates the KEM ciphertext with
its node key, drives the secret key to the blinded node ID, then processes as
normal.

The tradeoff here is that now the recipient can decrypt all the blinded path
hop data if it happened to come across the final packet. This is a step
backwards compared to BOLT 4, as only the routing node could derive the shared
secret the sender would use for the given hop.

Trampoline should apply pretty much as is, just with massive packet sizes due
to the nesting.

## Alternative Blinded Paths Options

I worked out two other options for blinded paths, Option B+C. I think the
Delegated Key option is superior, as it gets the closest to the security
properties that we have with blinded paths today.

[Option
B](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/wiki/concepts/route-blinding.md#construction-b-a-delegated-seed)
would have the receiver put a seed dervied from the shared secret in the
blinded path to the sender. The _sender_ dervies the key pair from the included
seed, and then encapsulates it to the public key for a given node. Processing
by a hop in unchanged. The savings here is that we can exclude the public key.
The main drawback here is that anyone with the path can derive the blinded
private key and decrypt the layer for that hop.

[Option C](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/wiki/concepts/route-blinding.md#construction-c-the-recipients-ciphertext-as-the-onions-ciphertext)
would include the KEM ciphertext similar to Option A and _also_ include a new
seed derived from the shared secret. A nonce counter (to ensure uniqueness for
each hop) along with a fresh random seed from the sender is then used to derive
the hop key for each node. This has the same drawback as Option B.


# Packet Format+Size & Parameterization

Here's an updated table with various packet sizes based on:

| Scheme | Public key | Ciphertext | Per hop | 4 hops | 8 hops | 10 hops | 20 hops | Max hops |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Classical Sphinx (BOLT 4) | 33 | n/a | 65 | 1,366 | 1,366 | 1,366 | 1,366 | 20 |
| ML-KEM-512 | 800 | 768 | 900 | 3,633 | 7,233 | 9,033 | 18,033 | 72 |
| ML-KEM-768 | 1,184 | 1,088 | 1,220 | 4,913 | 9,793 | 12,233 | 24,433 | 53 |
| ML-KEM-1024 | 1,568 | 1,568 | 1,700 | 6,833 | 13,633 | 17,033 | 34,033 | 38 |
| Kaiburr-1792 | 2,720 | 3,072 | 3,204 | 12,849 | 25,665 | 32,073 | 64,113 | 20 |
| Kaiburr-4608 | 6,944 | 7,296 | 7,428 | 29,745 | 59,457 | - | - | 8 |
| Kaiburr-6144 | 9,248 | 9,600 | 9,732 | 38,961 | - | - | - | 6 |
| DHKEM-secp256k1+ML-KEM-768 | 1,217 | 1,121 | 1,253 | 5,045 | 10,057 | 12,563 | 25,093 | 52 |
| DHKEM-Finney384+ML-KEM-768 | 1,232 | 1,136 | 1,268 | 5,105 | 10,177 | 12,713 | 25,393 | 51 |
| DHKEM-Finney384+ML-KEM-1024 | 1,616 | 1,616 | 1,748 | 7,025 | 14,017 | 17,513 | 34,993 | 37 |
| DHKEM-Finney512+ML-KEM-768 | 1,248 | 1,152 | 1,284 | 5,169 | 10,305 | 12,873 | 25,713 | 50 |
| DHKEM-Finney512+ML-KEM-1024 | 1,632 | 1,632 | 1,764 | 7,089 | 14,145 | 17,673 | 35,313 | 37 |
| DHKEM-P521+ML-KEM-768 | 1,251 | 1,155 | 1,287 | 5,181 | 10,329 | 12,903 | 25,773 | 50 |
| DHKEM-P521+ML-KEM-1024 | 1,635 | 1,635 | 1,767 | 7,101 | 14,169 | 17,703 | 35,373 | 37 |
| DHKEM-secp256k1+Kaiburr-1792 | 2,753 | 3,105 | 3,237 | 12,981 | 25,929 | 32,403 | 64,773 | 20 |
| DHKEM-Finney384+Kaiburr-1792 | 2,768 | 3,120 | 3,252 | 13,041 | 26,049 | 32,553 | 65,073 | 20 |
| DHKEM-Finney384+Kaiburr-4608 | 6,992 | 7,344 | 7,476 | 29,937 | 59,841 | - | - | 8 |


# Formal Tooling

Like the rest of the Internets, I've been dabbling more in formal methods, as
agents make them more much approachable and less laborious. In particular,
Lean's dependent types are great for formalizing a protocol specification, as
the types state key properties of security, with concrete instantiations
needing to provide proofs that those properties are upheld.

## KEM Correctness

For example, here's the [KEM definition](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/formal/lean/PqSphinx/Kem.lean#L37-L58):
```lean
structure KEM where
  PublicKey : Type
  SecretKey : Type
  ctSize : Nat
  keySeedSize : Nat
  encSeedSize : Nat
  keygen : Bytes → Option (PublicKey × SecretKey)
  encaps : PublicKey → Bytes → Option (Bytes × Bytes)
  decaps : SecretKey → Bytes → Option Bytes
  /-- Every ciphertext has the scheme's size. -/
  encaps_ct : ∀ pk seed ct ss, encaps pk seed = some (ct, ss) → ct.length = ctSize

/-- A perfectly correct KEM: every encapsulation to a derived key pair round
trips, for every key seed and every encapsulation seed. -/
structure CorrectKEM extends KEM where
  correct : ∀ keySeed pk sk, keygen keySeed = some (pk, sk) →
    ∀ seed, toKEM.RoundTrips pk sk seed
```

A correct KEM is one where for all possible inputs a full KEM round trip
arrives back at the derived shared secret.

## Hybrid KEM Composition

KEMS](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/formal/lean/PqSphinx/Kem.lean#L91-L124):
We then also model the [composition of two
```lean
def hybrid (A B : KEM) (comb : Bytes → Bytes → Bytes → Bytes) : KEM where
  PublicKey := A.PublicKey × B.PublicKey
  SecretKey := A.SecretKey × B.SecretKey
  ctSize := A.ctSize + B.ctSize
  ...

def hybridCorrect (A B : CorrectKEM) (comb : Bytes → Bytes → Bytes → Bytes) :
    CorrectKEM where
  toKEM := hybrid A.toKEM B.toKEM comb
  correct := by ...
```

Given a `CorrectKEM` it shows that a hybrid of two KEMs is itself a CorrectKEM
[for any combiner](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/formal/lean/PqSphinx/Kem.lean#L165-L182).


## Packet Round Trip Correctness

[We then model a packet based on its corresponding KEM](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/formal/lean/PqSphinx/KemPacket.lean#L281-L294).
We then show that when creating a new Sphinx packet for the entire route,
processing each hop one by one with the proper secret keys delivers each
payload:
```Lean
theorem deliverKEM_newPacket_correct (K : CorrectKEM) (pad : Bytes)
    (route : List (Target K.toKEM)) (sks : List K.SecretKey) (p : Packet)
    (hC : g.C = K.ctSize) ...
    (hd : DerivedAll K.toKEM route sks)
    (hp : newPacket g K.toKEM S pad route = some p) :
    deliverKEM g K.toKEM S p sks = some (route.map (·.payload))
```

## IND-CCA Security of the Combiners

Finally we use [VCV-io](https://eprint.iacr.org/2026/899) to construct
game-based cryptographic proofs of the construction. It shows that for any
adversary, the advantage against the hybrid scheme is at most the first KEM's
IND-CCAs advantage, [plus the advantage of a PRF adversary against the keyed
function](https://github.com/Roasbeef/pq-sphinx/blob/babef676c3fe23648dbfd27d705c6ad66de8c44f/docs/formal/vcvio/PqSphinxHybrid/Main.lean#L161-L206):
```Lean
theorem splitKey_ind_cca_left (prf₁ : PRFScheme K₁ D R) (F₂ : K₂ → D → R)
    (hkey : prf₁.UniformKey)
    (dec : SK₁ → C₁ → Option K₁) (hdet : ∀ sk c, kem₁.decaps sk c = pure (dec sk c))
    (hinj : Function.Injective in₁) (hop : ∀ m : R, Function.Bijective fun y => op y m)
    (A : (hybrid kem₁ kem₂ (splitKey prf₁.eval F₂ in₁ in₂ op)).IND_CCA_Adversary) :
    (hybrid kem₁ kem₂ (splitKey prf₁.eval F₂ in₁ in₂ op)).IND_CCA_Advantage
        ProbCompRuntime.probComp A ≤
      corrError kem₁ +
        (kem₁.IND_CCA_Advantage ProbCompRuntime.probComp (redB ... true A) +
          prf₁.prfAdvantage (advD ... true A)) +
      (corrError kem₁ +
        (kem₁.IND_CCA_Advantage ProbCompRuntime.probComp (redB ... false A) +
          prf₁.prfAdvantage (advD ... false A)))
```

-------------------------

