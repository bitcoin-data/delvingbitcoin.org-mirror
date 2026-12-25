# Hybrid Post Quantum Lightning Channels

roasbeef | 2026-12-12 04:25:07 UTC | #1

Hi y'all,

<div data-theme-toc="true"> </div>

This is another follow up to my earlier high level post on [what Post Quantum
Lightning would look
like](https://delvingbitcoin.org/t/post-quantum-lightning-layer-by-layer/2479). 

In this post, we'll zoom in a bit on the design space we may inherit when it
comes to the channel construction itself.

As a starting point, I've based these designs on
[t-bast's](https://github.com/lightning/bolts/pull/1330) draft design for zero
fee v3 taproot channels, and Rusty's design for a [simplified commitment update
protocol](https://github.com/lightning/bolts/pull/867).

Other developers have started to prototype designs this area:
  * [George has a
    prototype](https://github.com/lightningnetwork/lnd/pull/11742) (unrelated
    to this proposal) implemented in lnd, that uses SHRINCS only for the
    funding+self outputs, and leaves the HTLCs untouched.

  * [Evan opened+closed a SHRINCS based channel on SHRINCSnet](https://github.com/ZeusLN/py-pqln). Has some
    limitations re fixed fees, doesn't use musig2 amongst other diffs.

Generally the designs here assume:
  * Some form of P2MR Output.
  * A SHRINCS future op code available within P2MR.
  * That a stand alone EC signature op code remains available in P2MR
    (secp256k1/P-521).
  * Possibility of a opt-in (or mandatory) Tripwire-like construct (key
    assumption to allow us to keep costs low while we enjoy ECC for a bit
    longer).


In this post, I'll keep it high-ish level so we can focus on discussion of the
some of the design space tradeoffs therein. Those curious re the concrete
details can check out my [`pq-lightning-channels`
repo](https://github.com/Roasbeef/pq-lightning-channels/tree/main). The repo
includes:

  * [A sample spec for the simplified commitment turn based protocol complete
    with a TLA+
    model](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/spec/turn-protocol.md).

  * [A spec of the concrete channel design, including all scripts and
    weight/vSize costs](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/spec/channel.md).

  * [Machine checked Lean specifications of some of the key security properties
    of the channel design](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/formal/lean/README.md).

  * [A Go implementation of the new modified channel state machine](https://github.com/Roasbeef/pq-lightning-channels/tree/main/chanfsm).

  * [A series of open design
    questions](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/wiki/open-questions.md).

  * [Design notes organized into a wiki format for easy
    navigation](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/wiki/overview.md).


# Hybrid All The Way

To hybrid, or not to hybrid? In this design, we hybrid all the time, at every
possible phase. In fact, in most contexts, we're actually ready to publish up
to _two_ different spends for a given output.

Those two spends (from the PoV of the funding transaction for simplicity)
are:

  1. A musig2 P-521/secp256k1 signature, just like Taproot channels today.

     * This is the happy path! In a world where the system isn't _forced_ to
      consider ECC signatures secure, we can still enjoy compact sigs for a bit
      longer. In this case a P-521 schnorr signature would be ~132 bytes.
      Factoring a 66-byte x-only key for each party, that's 198 bytes total.

  1. A 2-of-2 hybrid P-521/secp256k1 musig2 + SHRINCS signature.


     * The "double bag" hybrid signature. For routine commitment updates, and
      cooperative close, this would use the stateful option. SHRINCS as
      specified gives key generators some freedom w.r.t how the fXMSS part of
      the tree is generated, which lets us tune the cost a bit for our upper
      bound in the number of state updates.

     * As we'll see below, in cases where data loss may have occurred, we'll
      fall back to the stateless variant.


The current draft of the design leaves out a _pure_ SHRINCS path. Earlier
versions had them in but, I couldn't really convince myself that they were more
worth while than the hybrid path.  Does anyone have a strong argument to leave
them in (resulting in 3 spend paths)?

One tradeoff of having musig2 in both classes of spending leaves is that this
means you actually need to run _two_ parallel musig2 sessions, as assuming the
final P2MR BIP copies BIP 342, the tapscript leaf hash is a part of the
sighash. As a result, you need fresh nonces for both spending paths.

If we target ~4 million total signatures for the stateful part of the tree,
then stateful signatures end up being around 800 bytes w/o any special tree
structure. This might not be enough for very heavily utilized channels in the
backbone of the network. I can think of a few ways to offset that:

 * Splice at this interval, can he held off chain.

 * Generate N SHRINCS pubkeys, putting each of them in a new hybrid leaf. Once
   you run out of stateful sigs on one, you can rotate to the other.


Re the second option, it may end up being cheaper to just increase the size of
the fXMSS tree, as each level adds only 16 bytes.

With this assumption in place, it's easy to estimate the total on-chain cost at
the transaction level for various sweeps/spends:

| Transaction | Inputs, outputs | ECC leaves | Hybrid leaves, stateful | Hybrid leaves, stateless |
|---|---|---:|---:|---:|
| Funding | 2 wallet inputs, funding output and change | 297 | 598 | 3,212 |
| Cooperative close | funding input, 2 outputs | 197 | 650 | 3,112 |
| Commitment (no HTLCs) | funding input, `to_local`, `to_remote`, anchor | 210 | 663 | 3,125 |
| Fee-paying child | anchor and 1 wallet input, 1 output | 195 | 346 | 1,653 |
| `to_local` sweep after the delay | 1 input, 1 output | 163 | 313 | 1,621 |
| `to_remote` sweep | 1 input, 1 output | 154 | 304 | 1,612 |

We can also estimate the total cost in vBytes over the lifetime for a channel:

| Path | ECC leaves | Hybrid leaves, stateful | Hybrid leaves, stateless |
|---|---:|---:|---:|
| Open, then cooperative close | 494 | 1,248 | 6,324 |
| Open, then force close | 1,019 | 2,224 | 11,223 |
| Force close alone (commitment, child, both sweeps) | 722 | 1,626 | 8,011 |


# Funding Output Scripts

The funding output script would have the following structure:

```mermaid
flowchart TD
    R["Funding output<br/>Merkle root"]
    E["ECC leaf<br/>P_agg CHECKSIG"]
    H["Hybrid leaf<br/>P_agg CHECKSIGVERIFY<br/>pq_funding_1 CHECKSIGVERIFY<br/>pq_funding_2 CHECKSIG"]
    R --> E
    R --> H
    E -.- EW(["witness: one MuSig2 signature"])
    H -.- HW(["witness: one MuSig2 signature<br/>and two SHRINCS signatures"])
```

Although we have two distinct leaves, _three_ spend paths are possible (hybrid
stateful, hybrid stateless, and pure ECC):

 Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| ECC leaf (MuSig2) | 132 | 68 | 33 | 237 | 60 |
| Hybrid leaf, stateful | 1,838 | 168 | 33 | 2,049 | 513 |
| Hybrid leaf, stateless | 11,686 | 168 | 33 | 11,897 | 2,975 |

This is a simplified version that assumes we won't end up needing N SHRINCS
keys to rotate into once the counter gets close to expiring. At funding time,
you'd sign and exchange signatures for both versions. Optimistically you only
ever need to publish the musig2 signatures, just like Taproot channels today.

# Commitment Transaction & Format

The commitment output looks pretty similar to how it is today with Taproot
channels. We can simplify the script too a bit, as IMO we don't really need to
bother with Script code golf given everything may end up being so large anyway.

The `to_local`+`to_remote` outputs both have an ECC and a hybrid half, just
like the funding output.

## `to_local`

For each spending type for the to local output, we have the normal CSV to-self
delay, and then also a revocation path.

```mermaid
flowchart TD
    R["to_local<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> ED["Delay, ECC<br/>local_delayedpubkey CHECKSIGVERIFY<br/>to_self_delay CSV"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    HH --> HD["Delay, hybrid<br/>local_delayedpubkey CHECKSIGVERIFY<br/>pq_delayed_key CHECKSIGVERIFY<br/>to_self_delay CSV"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

For the ECC side, we can continue to use the various tweak tricks as we use
today. 

However, for the Hybrid side, we can't rely on additive structures any longer,
so instead we'd likely go back to using a SHA-2 pre-image like earlier designs
did. We can still re-use shachain here however, just without the fancy key
derivation at the very end.

## `to_remote`

To remote is simple as there's no CSV delay (unless we want to introduce it on
this layer as proposed the past).

```mermaid
flowchart TD
    R["to_remote<br/>Merkle root"]
    E["Payment, ECC<br/>remotepubkey CHECKSIG"]
    H["Payment, hybrid<br/>remotepubkey CHECKSIGVERIFY<br/>pq_payment_key CHECKSIG"]
    R --> E
    R --> H
```

## Spending Costs

Here's a table of the various spending costs assuming stateful SHRINCS
signatures:
| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| `to_local`, after the delay (ECC) | 132 | 72 | 65 | 273 | 69 |
| `to_local`, after the delay (hybrid) | 680 | 122 | 65 | 874 | 219 |
| `to_local`, revocation by the remote (ECC) | 132 | 68 | 65 | 269 | 68 |
| `to_local`, revocation by the remote (hybrid) | 680 | 153 | 65 | 938 | 235 |
| `to_remote` (ECC) | 132 | 68 | 33 | 237 | 60 |
| `to_remote` (hybrid) | 680 | 118 | 33 | 838 | 210 |

In the off chance that either party is _forced_ to use the stateless portion
instead, then costs are materially increased:
| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| `to_local`, after the delay (hybrid, stateless) | 5,909 | 122 | 65 | 6,103 | 1,526 |
| `to_local`, revocation by the remote (hybrid, stateless) | 5,909 | 153 | 65 | 6,167 | 1,542 |
| `to_remote` (hybrid, stateless) | 5,909 | 118 | 33 | 6,067 | 1,517 |

## Anchor Outputs & TRUC

We also assuming that zero fee TRUC transactions will still be a thing. As a
result, all commitment transactions and second level HTLC transactions are zero
fee. Commitment transactions would rely on the existing P2A anchor, and HTLC
transactions rely on an additional input and/or CPFP to get confirmed in the
chain.

BIP 431 will likely need to be updated as it currently limits the size of
unconfirmed TRUC ancestors:

> 5. A TRUC transaction that has an unconfirmed TRUC ancestor cannot have a
>    sigop-adjusted virtual size larger than 1000 vB. [13]

Given that most transactions will be much larger, this likely changes the
economic feasibility and incentives related to pinning, so maybe we just worry
about that class of attack a bit less?

FWIW, as written, only the stateless spend would rise above the 1000 vB limit
AFAICT.

# Closing Channels

For closing channels, we can re-use simplified close (RBF based close) in its
current form the most part. The happy case is that we just use the ECC musig2
leaf of the funding output. However, we'd still exchange SHRINCS sigs and keep
them off chain as a hedge.

For the stateful signatures, if a key can support `N` signatures, then we could
reserve up to `R` leaves at the very end to allow RBF negotiation. In practice
maybe this only needs a few hundred/thousand leaves at the end, out of the
millions of possibe leaves.

# HTLC Transactions + Scripts

All the HTLC scripts again inherit the dual leaf structure. One notable change
is that we no longer use a layer of RIPEMD-160 on chain for the HTLCs. Instead
we just use plain SHA-256 to retain SHA-256 as the root assumption in protocols
built on top of Bitcoin. 

## Offered HTLC Outputs


```mermaid
flowchart TD
    R["Offered HTLC output<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> EB["branch"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    EB --> ET["Timeout, ECC<br/>local_htlcpubkey CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIG<br/>spent by the HTLC-timeout tx"]
    EB --> ES["Success, ECC<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUAL<br/>spent by the remote directly"]
    HH --> HB["branch"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    HB --> HT["Timeout, hybrid<br/>local_htlcpubkey CHECKSIGVERIFY<br/>local pq_htlc_key CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_htlc_key CHECKSIG<br/>spent by the HTLC-timeout tx"]
    HB --> HS["Success, hybrid<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_payment_key CHECKSIGVERIFY<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUAL<br/>spent by the remote directly"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

## Received HTLC Outputs

```mermaid
flowchart TD
    R["Received HTLC output<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> EB["branch"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    EB --> ES["Success, ECC<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUALVERIFY<br/>local_htlcpubkey CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIG<br/>spent by the HTLC-success tx"]
    EB --> ET["Timeout, ECC<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>cltv_expiry CLTV<br/>spent by the remote directly"]
    HH --> HB["branch"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    HB --> HS["Success, hybrid<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUALVERIFY<br/>local_htlcpubkey CHECKSIGVERIFY<br/>local pq_htlc_key CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_htlc_key CHECKSIG<br/>spent by the HTLC-success tx"]
    HB --> HT["Timeout, hybrid<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_payment_key CHECKSIGVERIFY<br/>cltv_expiry CLTV<br/>spent by the remote directly"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

## Second Level HTLC Outputs

Second level outputs inherit the same mechanical form as everything else. This
says version 3, but we may end up needing a version 4 transaction assuming TRUC
_does_ in fact need to be updated.

```mermaid
flowchart TD
    T["HTLC-timeout or HTLC-success tx<br/>version 3, zero fee, one input, one output"]
    T --> R["Second-level output<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> ED["Delay, ECC<br/>local_delayedpubkey CHECKSIGVERIFY<br/>to_self_delay CSV"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    HH --> HD["Delay, hybrid<br/>local_delayedpubkey CHECKSIGVERIFY<br/>pq_delayed_key CHECKSIGVERIFY<br/>to_self_delay CSV"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| Offered, timeout via HTLC-timeout tx (ECC) | 264 | 136 | 97 | 502 | 126 |
| Offered, timeout via HTLC-timeout tx (hybrid) | 1,474 | 236 | 97 | 1,818 | 455 |
| Offered, success by remote (ECC) | 132 | 107 | 97 | 373 | 94 |
| Offered, success by remote (hybrid) | 680 | 157 | 97 | 974 | 244 |
| Received, success via HTLC-success tx (ECC) | 264 | 175 | 97 | 574 | 144 |
| Received, success via HTLC-success tx (hybrid) | 1,474 | 275 | 97 | 1,892 | 473 |
| Received, timeout by remote (ECC) | 132 | 73 | 97 | 306 | 77 |
| Received, timeout by remote (hybrid) | 680 | 123 | 97 | 907 | 227 |
| Second-level output, after the delay (ECC) | 132 | 72 | 65 | 273 | 69 |
| Second-level output, after the delay (hybrid) | 680 | 122 | 65 | 874 | 219 |

# Revocations


As mentioned all revocation scripts adopt an ECC and a hybrid option. All the
SHRINCS revocation paths utilize the plain ShA-256 preimage instead of the
tweak trick that we use today elsewhere.

| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| `to_local` (ECC) | 132 | 68 | 65 | 269 | 68 |
| `to_local` (hybrid) | 680 | 153 | 65 | 938 | 235 |
| HTLC output (ECC) | 132 | 68 | 65 | 269 | 68 |
| HTLC output (hybrid) | 680 | 153 | 65 | 938 | 235 |
| Second-level output (ECC) | 132 | 68 | 65 | 269 | 68 |
| Second-level output (hybrid) | 680 | 153 | 65 | 938 | 235 |


# Simplified Commitment

As mentioned above, we assume simplified commitment. One motivating factor is
that as we're using the stateful SHRINCS signatures primarily, **both sides
need to agree on what the next state is to avoid leaf re-use**. The existing
protocol is a full duplex protocol where 2+ versions of the commitment
transaction can exist at any given time. If we pasted stateful SHRINCS naively
onto this protocol, then a node could accidentally sign two different
commitments at the same state number (normal operation or after re
transmission). Remember that if we sign two messages with the same leaf, then a
peer could forge out signature (though w/ hybrid we still have the ECC
seatbelt).

With simplified commit, each state number ends up signing just one commitment
per side, sot he state number itself is actually the leaf index. This then
matches up with the commitment number that we encode into the
sequence/locktime.

When we go to broadcast, we don't use the normal leaf range we used for
signing. Instead, similar to the coop close idea, we can reserve `K` leaves
from the upper part of the tree. You only ever go to force close once anyway,
but if you're unsure you have the ECC seat belt, and/or can use the stateless
part.

## [Taking Turns](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/wiki/concepts/turn-taking.md)

Only one side can send updates at any given time. When its your turn, you can
send all your updates, then a single commit sig. The other party then verifies
all the updates, writes to disk, then replies with a revoke, then a sig just as
normal. The initiator then sends its revoke, thus concluding the turn.

After each turn both parties move from SHRINCS leaf `n` to `n+1` in tandem.

We can do a tie breaker to decide which node has a turn first based on the
bytes of its node ID.

If a node wants to have a turn while the other party has the baton but is idle,
then can send `update_noop`. The holder of the baton then sends `yield`, which
then gives the baton to the receiving party.

When we reconnect, we assume that all unsigned updates are forgotten. We then
carry a special flag in `chan_reest` so the nodes can agree on whos turn ti
was.

As we're going zero fee, there's no need for any `update_fee` message which
ends up simplifying things a bit.

Here's a diagram that includes a full transcript of a round:
```mermaid
sequenceDiagram
    participant A as A (holds the turn)
    participant B as B

    Note over A,B: Both current commitments at height n. A is HoldIdle, B is WaitIdle.

    A->>B: update_add_htlc / update_fulfill_htlc / update_fail_htlc
    Note left of A: Building
    Note right of B: Following

    Note left of A: persist, then sign B's commitment n+1<br/>with leaf n+1 of pq_funding_key
    A->>B: commitment_signed (height n+1, ECC-leaf and hybrid-leaf signatures)
    Note left of A: Signed

    Note right of B: verify every signature, persist,<br/>then sign A's commitment n+1 with leaf n+1
    B->>A: revoke_and_ack (revokes B's commitment n)
    B->>A: commitment_signed (height n+1, ECC-leaf and hybrid-leaf signatures)
    Note right of B: Answered

    Note left of A: verify every signature, persist
    A->>B: revoke_and_ack (revokes A's commitment n)
    Note left of A: WaitIdle
    Note right of B: HoldIdle

    Note over A,B: Both at height n+1. The turn has passed to B.

    opt A wants the turn back while B is idle
        A->>B: update_noop
        B->>A: yield
        Note over A,B: A is HoldIdle, B is WaitIdle
    end
```

# Stateless Sigs for Dataloss

Statelss SHRINCS signatures can still be used in the event that a node has no
idea what state it was. This can be the case when it loses data and needs to
reconnect to another node. The penalty in terms of bytes on chain for this is
rather heavy, so this should be 100% a last resort.

In theory a remote node can prove a lower bound on the current state number, as
it can send over your stateful signature, with you able to identify the leaf
number based on the signature itself (which is just a type of merkle proof).

# Formal Modeling

Similar to the `pq-sphinx` repo, I dabbled in formal modeling throughout the
drafting of this design to allow myself and my machine helpers to more
thoroughly think through the various design options.


For example using dependent types, [we can model](https://github.com/Roasbeef/pq-lightning-channels/blob/3e03778c0d8ede9abe03650e5e32983a7668e0d4/docs/formal/lean/PqChannels/Leaf/Counter.lean#L70-L78) the leaf/nonce uniqueness
requirements in the new stateful sig model:

```
structure Sig (D : Type) (leaf : Nat) where
  digest : D

structure Signer (D : Type) where
  next : Nat
  disk : Nat
  log : List ((n : Nat) × Sig D n)
  /-- The counter is above every leaf issued. -/
  fresh : ∀ e ∈ log, e.1 < next
  /-- The disk counter is not below the memory counter. -/
  reserved : next ≤ disk
  /-- No two entries of the log use the same leaf. -/
  once : log.Pairwise (fun a b => a.1 ≠ b.1)
```

This states that a fresh counter is one that has never been used, and that all
the counters on disk are below a fresh counter, and that a counter is never
used more than once.


Signing would then require a proof that the signature wouldn't result in leaf
re-use.

```
def sign (s : Signer D) (d : D) (h : s.next < s.disk) : Signer D where
  next := s.next + 1
  disk := s.disk
  log := ⟨s.next, ⟨d⟩⟩ :: s.log
  ...

theorem no_leaf_reuse {r : Raw D} (h : Reach true r) : NoReuse r.log

theorem sign_first_reuses (d₁ d₂ : D) (hne : d₁ ≠ d₂) :
    ∃ r : Raw D, Reach false r ∧ ¬ NoReuse r.log

theorem ledger_no_leaf_reuse {l : Ledger} {g : List (Nat × Digest)}
    (h : ReachLog l g) : NoReuse g
```

# Open Questions


Some lingering option questions still in my mind after chewing on this design
for a bit:

  1. Is there a strong argument for a pure SHRINCS leaf? It _is_ smaller after
     all compared to hybrid.

  2. Is lowering the max accepted HTLCs to 70-80 fine, or do we just chunk all
     the signatures across many messages?

  3. Is splicing a better option for extending the amount of stateful leaves
     for signing?

  4. Should we try to use musig2 for the second level transactions? 

    * With a turn based protocol, you can exchange all the nonces up front. But
      you need to re-exchange the nonces for each HTLC as long as they live.
      You also need 4 nonces per party.

  5. During coop close, if one party is forced to use a stateless sig, should
     the cost be split at all? Or is it just fine to re-use as we have the ECC
     seatbelt.

  6. How will towers work in this world?

-------------------------

roasbeef | 2026-12-15 04:04:52 UTC | #3

Here's a quick follow up post with some additional information.

First, I've split up some of the specs into logical groups. They're all still
very much WIP, in particular the one on gossip (haven't posted about it here
yet):

| Layer | Spec | Replaces or extends |
|---|---|---|
| Onion routing | [KEM Sphinx](https://github.com/Roasbeef/pq-sphinx/blob/c11fb2d93077e85dcc1efe09542670dd3b72a016/docs/spec/pq-onion-routing.md) | BOLT 4's packet construction: PQ/Hybrid KEM|
| Transport | [pqXK](https://github.com/Roasbeef/pq-bolt-noise/blob/main/docs/spec/pq-transport.md) | BOLT 8: the KEM counterpart of Noise XK |
| Gossip | [Gossip with agile signatures](https://github.com/Roasbeef/pq-lightning-gossip/blob/ca8290df832e2a59d0abf9737fb791a94dd59cc1/docs/spec/pq-gossip.md) | based on BOLT PR 1371, pq hybrid again ofc|
| Channels | [The channel specification](https://github.com/Roasbeef/pq-lightning-channels/blob/1b54dde922340288cfa581b1384fe5526c7b9cb4/docs/spec/README.md) | BOLT 2 and 3 in the form of the simple taproot channels BOLT (PR 1330), plus a turn-taking update protocol |

## Funding Flow

As noted above, the funding output like all others goes PQ hybrid. We have a
`funding_ecc` leaf which is the musig2 of P-521, then the `funding_hybrid`
script which looks something like: `<P_agg> OP_CHECKSIGVERIFY <pq_funding_1>
OP_CHECKSHRINCSSIGVERIFY <pq_funding_2> OP_CHECKSHRINCSSIG,`

This looks something like:

```mermaid
flowchart TD
    root["funding output<br/>&lt;pq_version&gt; &lt;funding_root&gt;"]
    ecc["funding_ecc<br/>P_agg OP_CHECKSIG"]
    hyb["funding_hybrid<br/>P_agg OP_CHECKSIGVERIFY<br/>pq_funding_1 OP_CHECKSIGVERIFY<br/>pq_funding_2 OP_CHECKSIG"]
    root --> ecc
    root --> hyb
```

For simplicity, I'm prototyping by just adding a series of new fields onto the
existing `open_channel/accept_channel` messages. In practice, we'd prob just
make new messages entirely.

Both messages gain 5 or so new TLVs (once again packed in for simplicity):

| TLV | Contents |
|---|---|
| `p521_channel_keys` (40) | Six 67-byte P-521 points: `funding_pubkey`, `revocation_basepoint`, `payment_basepoint`, `delayed_payment_basepoint`, `htlc_basepoint`, `first_per_commitment_point` |
| `pq_channel_keys` (42) | Four 48-byte SHRINCS keys (`pq_funding_key`, `pq_revocation_key`, `pq_delayed_key`, `pq_payment_key`), then one byte, `pq_funding_depth` |
| `per_commitment_hash` (44) | SHA-256 of the per-commitment secret of commitment 0 |
| `next_local_nonce` (4) | 134-byte MuSig2 verification nonce for `funding_ecc` |
| `next_hybrid_nonce` (60) | 134-byte MuSig2 verification nonce for `funding_hybrid` |

The new P-521 keys are fairly straight forward, just the same keys we exchange
elsewhere, but with a bigger curve.

We also add 4 new SHRINCS keys for the purposes of: the funding output, the
revocation key (no additive tricks, just the key then a new revocation
preimage), then two keys for the to local/remote paths.

Our existing `funding_created`+`funding_signed` messages now carry _three_
signatures:
  * a musig2 partial signature for each of the funding leaves (2x)
    * we need two sigs here assuming that P2MR continues to put the tapscript
      leaf hash into the sighash

  * a SHRINCS signature by leaf 0 (XMSS) for the sender's pubkey


The `channel_ready` message then sends the next point, HTLC key and two nonces
(more on the HTLC key later). From there the node with the lower pubkey ID
should start the 1st turn.

Here's the flow in a diagram:

```mermaid
sequenceDiagram
    participant O as Opener
    participant A as Accepter
    O->>A: open_channel (6 P-521 points, 4 SHRINCS keys + depth, hash 0, 2 nonces)
    A->>O: accept_channel (the same fields)
    Note over O: build the funding tree and A's commitment 0
    O->>A: funding_created (2 MuSig2 partial sigs, SHRINCS sig by leaf 0)
    Note over A: verify all three, build O's commitment 0
    A->>O: funding_signed (2 MuSig2 partial sigs, SHRINCS sig by leaf 0)
    Note over O: verify all three, broadcast the funding tx
    O->>A: channel_ready (point, hash, HTLC key, 2 nonces for commitment 1)
    A->>O: channel_ready (the same, for its commitment 1)
    Note over O,A: lesser node id holds the first turn (G1)
```

## Commitment Update Flow & Key Derivation

### SHRINCS HTLC Keys

With respect to the update flow and commitment transaction, one notable
difference is that we rotate HTLC keys similar to the way we do revocations
today. Recall that 2nd level txns need a signature by the proposing party so
the receiving party can broadcast at anytime. 

Assuming we know that max number of HTLCs that can live in a commitment, for
each state, both sides can generate a SHRINCS key that uses a well sized XMSS
tree for the total max number of HTLC slots. They can then send those N
signatures alongside the normal ECC signatures during commitment updates. More
on this later, but you can derive these keys from a known seed, counter, and
commitment digest, such that you can always recover them from your normal seed.

As mentioned in the earlier post, we move to a simple turn based protocol. 

### Update Flow

With that context, here's an updated flow diagram for state updates:

```mermaid
sequenceDiagram
    participant A as A (holder)
    participant B
    A->>B: update_add_htlc (one or more)
    Note over A: persist B's h+1 before signing (S2)
    A->>B: commitment_signed (B's h+1, A's leaf h+1)
    Note over B: check every signature (SG3), persist
    B->>A: revoke_and_ack (B's h: secret, next point, hash, HTLC key, nonces)
    B->>A: commitment_signed (A's h+1, B's leaf h+1)
    Note over A: check every signature, persist
    A->>B: revoke_and_ack (A's h)
    Note over B: B now holds the turn
```

There's no `update_fee` as noted, so the roles are now a bit stricter. The
state machine has 7 logical states: hodl, building, signed+revoked, wait,
following, and answered (along with some error states).

We can lay them all out nicely in a complete state machine diagram like so:


```mermaid
stateDiagram-v2
    [*] --> HoldIdle: lesser node id
    [*] --> WaitIdle: greater node id
    HoldIdle --> Building: send update
    Building --> Building: send update
    Building --> Signed: persist, send commitment_signed
    Signed --> Revoked: receive revoke_and_ack, persist
    Revoked --> WaitIdle: receive commitment_signed, persist, send revoke_and_ack
    HoldIdle --> WaitIdle: receive update_noop, send yield
    WaitIdle --> WaitIdle: send update_noop
    WaitIdle --> HoldIdle: receive yield
    WaitIdle --> Following: receive update
    Following --> Following: receive update
    Following --> Answered: receive commitment_signed, persist, send revoke_and_ack and commitment_signed
    Answered --> HoldIdle: receive revoke_and_ack, persist
```

#### `update_add_htlc`

Our HTLC update message doesn't change much (aside from the onion becoming
massive, see the `pq-sphinx` post for that). With the PTLC fork, we add a TLV
for the 66-byte P-521 point.

#### `commitment_signed`

Commit sig changes quite a bit with some additional new fields. Again we assume
TLV fields added onto the end of it all:


| Field | What | Size |
|---|---|---:|
| `partial_signature_with_nonce` | MuSig2 partial sig + nonce, `funding_ecc` | 200 |
| `hybrid_partial_signature_with_nonce` | MuSig2 partial sig + nonce, `funding_hybrid` | 200 |
| `pq_commitment_signature` | SHRINCS sig, leaf *n* of `pq_funding_key` | 854 at depth 20; 5,777 stateless |
| `pq_htlc_key` | this commitment's fresh SHRINCS HTLC key | 48 |
| `p521_htlc_signatures` | one P-521 sig per HTLC, ECC two-key leaf | 132 each |
| `hybrid_p521_htlc_signatures` | one P-521 sig per HTLC, hybrid two-key leaf | 132 each |
| `pq_htlc_signatures` | one SHRINCS sig per HTLC, leaf *i* signs HTLC *i* | 644 each at depth 7 |

Each additional HTLC adds 910 bytes. The message size itself is a function of
the number of HTLCs `n`: 1424 + 910n. With these constraints, if we don't
chunk, then we limit 70 HTLCs total.

Note that we only send stateful sigs here, if we did stateless it would
increase the message size further and reduce the total allotted amount of
HTLCs.

We send _all_ sigs, but hope to ideally only ever need to publish the ECC sigs.
We make sure we always send the SHRINCS keys to ensure we can close under
future projected chain/consensus conditions

#### `revoke_and_ack`


Our revoke message is mostly the same, but we now add extra values for the n+2
commitment:

* `next_per_commitment_point521`
* `per_commitment_hash`
* `next_pq_htlc_key`
* `next_local_nonces`
* `next_hybrid_nonces`


#### `channel_reestablish`

When we reconnect, if no commit sig had been sent, then we're good
(`Following`). Otherwise if the holder had sent a `commit_sig`
(`HolderSigned`), the holder sets the `turn_unfinished` TLV. If the peer lacks
this (based on its response), then it sends all the same updates and the same
`commitment_signed` again.

If the responder has answered already `ResponderAnswered`, then ti re-sends
their revoke if its woed one, then the same commit sig.

This messages adds the two sets of nonces, and then a new `turn_unfinished`
field that lets the other party know that their turn was cut off midway.

This flow is checked in
[TLA](https://github.com/Roasbeef/pq-lightning-channels/blob/1b54dde922340288cfa581b1384fe5526c7b9cb4/tla/README.md)+[P](https://github.com/Roasbeef/pq-lightning-channels/blob/main/pmodel/README.md)
in the repo for the curious along with the entire turn based state machine.

Note how we require the exact sig be retransmitted (departure from today). As
we're using SHRINCS XMSS leaf `N` to sign commitment `N`, if we signed a
_different_ state, we'd leak enough information to construct the WOTS+C private
key for leaf n.

The existing nonce handling hazards are also inherited here. Clauses KY13+KY12
advise on how to avoid re-use.

## Unbalanced XMSS Trees Can Make Coop Close Cheaper

As I was diving deeper into some more of the fXMSS details, I realized that we
can actually make the main funding tree unbalanced to make coop close cheaper!

A stateful SHRINCS sigs is `531 + ceil(d/8) + 16d` bytes, where `d` is the
leaf’s depth. Each branch is 16 bytes, with the bulk of the sig being the
WOTS+C hash chain and related information. 

The SHRINCS XMSS tree is _flexible_ in that the signer can choose the tree how
ever they see fit as long a it all validates. In the prior post I mentioned
that a proposal was to reserve the top 1024 leaves for closing signatures. In
the happy case, most commitment sigs never hit the chain (force close), but the
closing signatures do. If we like this assumption, we can shift the tree
structure to: make coop close cheaper, and force close slightly more expensive.

The 1st post proposed a structure that looked something like:

```mermaid
flowchart TD
    root["pq_funding_key root"]
    root --> l["left half"]
    root --> r["right half"]
    l --> c["commitment leaves<br/>leaf n signs commitment n<br/>depth 20: 854 bytes"]
    r --> c2["more commitment leaves"]
    r --> res["reserve: top 1,024 leaves<br/>closing signatures<br/>also depth 20: 854 bytes"]
```

We can take that, and join wit with an unbalanced tree to produce:


```mermaid
flowchart TD
    root["pq_funding_key root"]
    root --> bal["Balanced(d)<br/>commitment leaves, one level deeper<br/>d = 20: 870 bytes"]
    root --> u0["Unbalanced chain"]
    u0 --> cl0["closing leaf 0<br/>depth 2: 564 bytes<br/>first close attempt"]
    u0 --> u1[" "]
    u1 --> cl1["closing leaf 1<br/>depth 3: 580 bytes<br/>first RBF"]
    u1 --> u2[" "]
    u2 --> cl2["closing leaf 2<br/>depth 4: 596 bytes"]
    u2 --> more["... each bump 16 bytes more"]
```

So we have the normal depth 20 tree for updates, then an unbalanced chain for
all the closing leaves.

You could go even further and do basic Huffman coding to weight each leaf by
how likely it is to actually hit the chain. Most likely gets the shortest
paths. To aide my prototype, I've [added such an API to btcd's proposed SHRINCS
API](https://github.com/Roasbeef/btcd/pull/43).

Here we compare the raw bytes to close with the proposals:

| Signature, depth-20 key, 8 closing leaves | Balanced | Closing leaves |
|---|---:|---:|
| Commitment | 854 | 870 |
| First closing attempt | 854 | 564 |
| Second (one RBF) | 854 | 580 |
| Eighth | 854 | 660 |


So with this we can see that we can save 145 bytes for a coop close at the cost
of an extra 16 bytes tacked onto some messages. Each fee bump the costs 4 vB
more than the last (assuming RBF). You should stop before you get to 20
attempts as then you don't save any with this.

In a world where we only ever publish the ECC sigs to chain, we don't see
savings (other than the smaller sigs ofc), so this preps for a future in which
we must go hybrid.

## Key Derivation

As mentioned in the 1st post, we split into pure ECC world, and hybrid world:

| Purpose | P-521 | SHRINCS |
|---|---|---|
| Funding | `funding_pubkey`, in the MuSig2 key | `pq_funding_key`, fixed until the next splice |
| Revocation | `revocation_basepoint`, tweaked per commitment | `pq_revocation_key`, fixed, with a hash check |
| Delayed payment | `delayed_payment_basepoint`, tweaked | `pq_delayed_key`, fixed |
| HTLC | `htlc_basepoint`, tweaked | `pq_htlc_key`, fresh for each commitment |
| Payment | `payment_basepoint`, static | `pq_payment_key`, fixed |

The commitment number and the SHRINCS leaf index in the fXMSS tree for both
parties become the same thing. Leaf `n` signs state `n`, etc, etc. All parties
MUST write to disk before signing, and replay exactly.

Revocation for the hybrid part shifts as it uses a normal hash again as:
```
<revocation_pubkey> OP_CHECKSIGVERIFY
OP_SHA256 <per_commitment_hash> OP_EQUALVERIFY
<remote_pq_revocation_key> OP_CHECKSIG
```

With `per_commitment_hash = SHA256(per_commitment_secret)`.

A fresh HTLC key is sent per commitment, just like revocation. As mentioned
above, the key is crafted such that we have a fresh key for all possible HTLCs
in the commitment. After each commitment flow the sender also sends a fresh new
HTLC key so the remote party can use that to construct the commitment
transaction.

-------------------------

roasbeef | 2026-12-23 22:17:24 UTC | #4

This is a follow up post to analyze a PQ channel design that Claude/Anthropic
proposed in [Crypto Note
11](https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000011-bitcoin-upgrade/09-channel.md)
as part of their broader [crypto note
repo](https://github.com/anthropics/crypto-notes/tree/main) that dropped
yesterday.

Their design is very similar to what I've proposed after all, in fact it
explicitly points to this post which is pretty cool. In this post I'll present
an overview of the various forks they took in the design (none too diff from
the earlier posts).

The TL;DR is that:
  * Rather than PQ-hybrid everywhere, they only use ECC leaves for co-op close
    and splices. The designs in this thread use ECC and also a hybrid (P-521 +
    SHRINCS) for every path, and we send both versions with each update.

  * The HTLC signatures proposed above use a single SHRINCS key for all the
    HTLCs in a commitment, stateful only, with one leaf signing each
    HTLC. Instead, their HTLC signatures use a fresh one-time key per
    HTLC, which is derived from a special commitment template hash. This trick
    saves ~96 bytes per HTLC on chain, and 48 bytes over the wire.

  * For the per-HTLC keys, they use a fixed constant for the stateless root,
    which can save a few hundred thousand hashes during key generation (per
    HTLC key). I sorta prefer to keep the stateless part just as a fall back.


# Pure PQ vs Hybrid

The first divergence is the way our designs generate the script leaves for all
scripts. My design goes with a route where we have an ECC path (most likely to
be used), but then _also_ a distinct leaf that's ECC hybrid. They only have PQ
leaves on the commitment and HTLC outputs (ECC is just an optional co-op
close/splice leaf on the funding output). Dropping the hybrid leaf makes things
smaller on chain _if_ you _need_ to use the PQ route. From the PoV of hedging
against the future, I still prefer the hybrid leaf personally.

To compare the two, we can look at the way they construct their HTLC scripts: 

```mermaid
flowchart TD
    t0["crypto-notes: offered HTLC output"] --> t1["timeout<br/>E' + K + expiry"]
    t0 --> t2["success<br/>K' + p"]
    t0 --> t3["penalty<br/>K' + s"]
```

vs mine:

```mermaid
flowchart TD
    o0["ours: offered HTLC output"] --> e["ECC half"]
    o0 --> h["hybrid half"]
    e --> e1["timeout<br/>P-521 local + P-521 remote"]
    e --> e2["success<br/>P-521 remote + p"]
    e --> e3["revoke<br/>P-521 revocation key"]
    h --> h1["timeout<br/>P-521 + per-commitment SHRINCS key, both nodes"]
    h --> h2["success<br/>P-521 remote + pq_payment_key + p"]
    h --> h3["revoke<br/>P-521 revocation key + SHA256(per_commitment_secret) + pq_revocation_key"]
```

The other tradeoff we make is that we send _both_ sets of signatures off-chain.
In fact it's actually 3 sigs, as the design uses distinct musig2 nonces for
each branch.

So the question here is: do we like the extra ECC seatbelt the hybrid path
offers, or should we ditch it, and instead make both leaves "pure"?

# HTLC Key Derivation

The second major divergence is the way that HTLC keys are generated. In my
follow up post, I outlined a design where in `commitment_signed` the
signer sends a special SHRINCS key which is generated per commitment. Only
the stateful path is intended to be used. We
then generate a series of leaves in the tree, one per HTLC, up to the max that
a commitment can fit. This signature ends up being 644 bytes (depth 7 tree).

Crypto Note 11 instead takes a page from this design, but moves to purely
one-time keys to save around a hundred bytes per signature on chain. So instead
of sending a single key, it sends N keys, that are each a stateful SHRINCS key,
but depth 1 instead of 7. This saves extra inclusion proof sibling bytes for
each signature.

Another difference is the way we derive the keys, bound to each commitment.
In both cases a node that restores an old commitment can re-derive the exact
same keys from the commitment itself and secret data. Ours doesn't hash the
funding outpoint though, so during a pending splice the two commitments (same
number, same contents) get the same key, and a leaf signs twice. Their template
binds everything, so it doesn't have this issue.

Their derivation looks like this (per HTLC):

```mermaid
flowchart LR
    T["template t<br/>commitment + scripts + HTLC txs<br/>blanks for every E' and what's computed from it<br/>+ the rules for filling them"] --> H["SHA256(t)"]
    sk["peer's long-term secret sk"] --> P["PRF(sk, SHA256(t), i)"]
    H --> P
    i["i = HTLC's place in t"] --> P
    P --> E["E'_i<br/>2-leaf tree, uses leaf 0"]
    E --> F["fill the blanks,<br/>compute txids"]
    F --> S["E'_i signs HTLC tx i<br/>SINGLE|ANYONECANPAY"]
```

While the design above looks like this (per commitment):

```mermaid
flowchart LR
    seed["channel seed"] --> D["derive"]
    n["commitment number"] --> D
    c["hash of: both balances, and per HTLC<br/>id, direction, amount, payment hash, expiry"] --> D
    D --> K["pq_htlc_key<br/>one tree, leaf per HTLC output, depth 7"]
    K --> S["leaf i signs HTLC tx i"]
```

Here's how the sizes of both approaches differ:

| | crypto-notes | ours |
|---|---:|---:|
| One SHRINCS HTLC signature | 548 B (depth 1) | 644 B (depth 7) |
| Key sent with it | 48 B per HTLC | 48 B per commitment |
| HTLCs per `commitment_signed` | about 100 | 70 |


Part of the diff here is the P-521 signatures that our hybrid route carries
along.

Overall I think the per-HTLC keys might actually be worth it. They bind all
the context using a template that blanks out the HTLC scripts to avoid a
circular dep.

# Forcing Stateful Signing

A SHRINCS key is 48 bytes: `pk_seed || sl_root || sf_root`. `sl_root` is the
root of the stateless tree, which is a mega merkle tree called a hypertree.
Generating this tree can take 10s of ms depending on the implementation. Their
design makes two insights:

  * If we never actually sign with the stateless root (for HTLCs), we can make
    it blank.

  * You can also use Bitcoin Script to force this designation as I noted on [X](https://x.com/roasbeef/status/2132280905117172085?a=ohr5RGuOOvYExxIGYO4&s=20). 

The SHRINCS BIP supports the first idea as you can just make it all zeroes, and
the stateful sig never verifies that root (it just hashes it into the
message digest).

Re the second, not sure we should enforce it at that level per se. I view the
stateless sig still as the expensive fall back option, that's nice to have in
case you're in a pinch. You basically can't go wrong using it, though you'll
pay quite a lot of fees compared to the stateful sigs instead.

# Commitment Sig Structure

The final area both designs diverge is the way we structure the commitment
signatures.

They construct their commitment sigs from the following tapscript tree:

```mermaid
flowchart TD
    F["crypto-notes: funding output"] --> A["Alice's commitment<br/>U_Bob pre-signs, K_Alice signs at broadcast"]
    F --> B["Bob's commitment<br/>U_Alice pre-signs, K_Bob signs at broadcast"]
    F --> C["co-op close / splice<br/>K_Alice + K_Bob, any size"]
```

`U` here is a balanced tree _per party_ of 2^20 leaves (XMSS). `K` is then
another smaller SHRINCS key that's only of size 2^8 re stateful leaves. So all
3 potential spending paths have their own leaf: Alice force close, Bob force
close, coop close and/or splice.

The one in the earlier post looks like this instead:

```mermaid
flowchart TD
    F["ours: funding output"] --> E["funding_ecc<br/>P_agg"]
    F --> H["funding_hybrid<br/>P_agg + pq_funding_A + pq_funding_B"]
    H -.-> T["each pq_funding_key tree:<br/>leaf n signs the peer's commitment n,<br/>reserved leaves sign closes and your own broadcast"]
```

Their design leaves out the ECC musig2 branch for the commitment itself (ECC
is only an optional co-op close/splice leaf). We keep it in as it's the
cheapest closing option still. In the respective SHRINCS keys for
both sides, we reserve N leaves in the tree used for coop close and our own
force close. We can
make this tree unbalanced to save some bytes on exit.

# Aspects Worth Adopting

I think we should adopt their per HTLC key derivation, as it makes force closes
that need to go to the second level cheaper.

We should decide on if we want to use the `OP_SIZE` trick to restrict to
stateful only, and also if we ditch the stateless option for HTLC keys all
together.

-------------------------

GeorgeTsagk | 2026-12-24 12:45:19 UTC | #5

Great work on this, having the spec, the sizes and the models side by side makes the trade-offs easy to reason about.

#### Some thoughts on where the pure curve is worth keeping:

The funding output is the long exposed part of the channel as it sits long-term onchain. This needs SHRINCS / Hybrid more than any other part of the LN channel lifecycle.

HTLC outputs are quite the opposite. They only reach the chain temporarily, in most cases fully resolved within hours. Amounts are usually smaller, plus their keys stay hidden until the sweep is actually broadcast. So for HTLCs it makes sense to keep a pure EC leaf as the economical path and also keep a SHRINCS leaf as a fallback.

#### Killing the pure EC path

Since we most likely won't get a tripwire, picking between the two can be a node level setting. If an ECC break becomes known, operators flip their config and the node only publishes SHRINCS  HTLC sweeps from that point on. The exposed window that remains is an attacker who can break a key while the sweep sits in the mempool, at a time when the break isn't publicly known yet and people haven't changed their config. It is very unlikely that someone who has totally broken ECC is going to go for channel close HTLCs before anything else, which makes this vulnerable window even more questionable.

-------------------------

