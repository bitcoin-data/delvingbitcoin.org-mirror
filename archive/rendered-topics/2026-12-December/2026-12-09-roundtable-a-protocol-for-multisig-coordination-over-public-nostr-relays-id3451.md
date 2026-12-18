# RoundTable: a protocol for multisig coordination over public Nostr relays

jarolrod | 2026-12-09 17:50:06 UTC | #1

RoundTable is a protocol for coordinating multisig wallets over ordinary Nostr relays. It eliminates the need for a central coordinator server for multisigs: each wallet is its own local coordinator. It covers the whole lifecycle in one design: setup, review, signing, broadcast and recovery. Each member's RoundTable enabled wallet recomputes the setup, and each wallet rebuilds every spend from its own view of the chain before signing. One trust remains: the member who creates the group hands out the invitations.

The reference implementation is a browser web app allowing you to construct and coordinate P2WSH, MuSig2 and FROST multisigs over Nostr, live on mutinynet at [https://roundtable.getcofund.com](https://roundtable.getcofund.com/). It's a research preview for test funds, and the code is at https://github.com/cofund-org/roundtable.

This work stems from the deep research done into Bitcoin multisig at [Cofund](https://getcofund.com).

## How it works: Overview

Each member's wallet is its own local multisig coordinator, built from two parts:

1. **RoundTable** is the communication and transport layer: it reaches the relays, keeps the group's shared state (the setup, open proposals, declines and nonce checkpoints), checks who wrote each message, and holds only Nostr-side keys. 
2. **The wallet** holds the Bitcoin keys, keeps its own view of the chain, builds and checks each transaction, and signs. RoundTable never holds a Bitcoin key, share or secret nonce, and reaches the signer only through a narrow interface; the wallet never talks to relays.

Take a 2-of-3 table: Alice creates it, and Bob and Carol join.

### Setup.

* **RoundTable:** Alice's RoundTable signs the table's parameters, including the relays, and makes one invitation per seat, which Alice delivers out of band. Each member's RoundTable publishes a signed claim and an offer carrying the account xpub its wallet provides. Every RoundTable runs the same deterministic selection over all the offers, and accepts Alice's candidate configuration only if it equals its own result. Every seat signs the same configuration id, and setup is unanimous.
* **Wallet:** each wallet derives the descriptor from the agreed configuration and registers it. No descriptor is ever sent.

Alice generated every invitation, so Alice could keep Carol's and take that seat. Bob finds out only by checking with Carol, out of band, that they see the same first receive address. This is a part of the design that can use refinement.

**Review.** Alice proposes a payment, and Alice's RoundTable publishes it with a stamp binding the txid to this table.

* **RoundTable:** Bob's RoundTable checks that a member of this table wrote it, and never treats anything it receives as Bob's approval.
* **Wallet:** Bob's wallet resolves the inputs from its own view of the chain, never from the PSBT, so a peer can't misstate what they're worth. The review it builds shows the fee, the change and every other output, and each output must be a script type the table allows.
* **Owner:** Bob approves or declines the review Bob's own wallet built.

**Signing.**

* **P2WSH:** RoundTable journals Bob's exact approval, then asks the wallet to sign. The wallet checks each input against its own UTXO view and returns signatures, and RoundTable verifies them before publishing.
* **MuSig2 and FROST:** members publish nonces in advance, so Bob signs in one visit, even with Carol offline. Before Bob's wallet may use a nonce, RoundTable publishes a checkpoint marking it as used and reads it back from every relay. Keys, shares and secret nonces stay inside the wallet. Once Bob has approved a payment, RoundTable joins later signing sessions for that same txid without asking again.

**Broadcast.** Any member whose RoundTable holds enough signatures assembles the transaction, and that member's wallet broadcasts it through its own chain source. A proposal can name the stuck payment it replaces, and members − threshold + 1 signed declines close a proposal.

**Recovery.** Bob restores the wallet's keys and the table's signed setup archive, and Bob's RoundTable reads the history back from the relays.


## How it works: RoundTable and the wallet

**The protocol fixes what a member checks, and when.** Before signing, every member's wallet:
- builds its own review of the transaction, and approves only that review;
- takes previous outputs from its own view of the chain, never from a peer's PSBT;
- requires fresh chain data showing every input still spendable;
- records its approval before any signature exists;
- for MuSig2 and FROST, uses a pre-published nonce only after its checkpoint is on every relay.

How RoundTable and a wallet talk to each other is left to implementations.

**In the reference implementation,** the RoundTable library calls the wallet through five operations:

| Call | The wallet's answer |
|---|---|
| Resolve an input | The coin's value and script, and the keychain and index that derive it, or "not mine" |
| Observe the chain | From a fresh read: whether a transaction or its inputs are confirmed, spent or spendable |
| Sign P2WSH inputs | One ECDSA signature per named input, `SIGHASH_ALL` |
| Make a MuSig2 or FROST nonce | A single-use nonce object that exposes its public half and signs one session |
| Broadcast | Accepted, rejected or unknown. Unknown means possibly sent |

The library never holds a Bitcoin key, FROST share or secret nonce, and the wallet never talks to a relay. The reference wallet answers these calls with BDK and an Electrum client.

**A payment, from relay to signature:**
1. **Receive.** RoundTable validates the event, checks the origin stamp against the roster and stores the proposal. Nothing is signed.
2. **Resolve.** RoundTable asks the wallet about each input. An input the wallet can't resolve leaves the proposal unsignable until the wallet syncs.
3. **Review.** RoundTable builds the review from the wallet's answers. It shows the fee, the change and every other output with its script type, and flags any competing proposal for the same coins.
4. **Decide.** The owner approves or declines. A decline is signed and published.
5. **Commit.** On approval, RoundTable re-derives the review, requires it to match what the owner saw, gets a fresh chain read and journals the approval.

What follows depends on the wallet type:
- **P2WSH.** The proposal arrives already signed by its proposer. The wallet signs each input with `SIGHASH_ALL` in the same step, and RoundTable verifies the signatures against the scripts and amounts the wallet resolved, then publishes the PSBT with every signature it holds. When every input has enough signatures, any member finalizes the transaction and its wallet broadcasts it.
- **MuSig2 and FROST.** The proposal arrives as a signing session: the transaction, the pre-published nonces each co-signer must use, and the proposer's partial signature. Approval records consent; signing follows. RoundTable confirms the nonce checkpoint on every relay, then the wallet produces one partial signature per input and signer group with those nonces, and RoundTable publishes them. Any member holding enough partial signatures aggregates them into one key-path signature, publishes the finished transaction, and its wallet broadcasts it.

Before any broadcast, RoundTable records the attempt, so an unanswered broadcast is treated as possibly sent.

## How it works: the Nostr layer

The use of Nostr is meant to be invisible here. A member never sees or has to think about Nostr, a Nostr key, a relay identity or an event. It works because the Nostr keys come from the same backup as the Bitcoin keys, and each table gets its own. Any NIP-01 relay that stores regular events of up to about 55 KB works unmodified.

RoundTable defines one new event, **Kind 9389**: a regular kind that carries every RoundTable message.

[Protocol, sections 5 and 6](https://github.com/cofund-org/roundtable/blob/f72015d6a5efe2dd69e6489b40abeacd83c84fa7/docs/protocol.md#5-secrets-and-keys) specify every format.

### Lineage

The transport adapts Concord's [private streams](https://github.com/concord-protocol/concord/blob/7e4eb233e057d32c7a2dce72abfcac05f54e0692/01.md) (CORD-01): a shared stream key, a self-ECDH conversation key for every layer and the author's signature in an encrypted kind 20013 seal. It follows [Marmot](https://github.com/marmot-protocol/marmot) in separating money keys from messaging keys, delivering to every relay and minimizing metadata. It does not use MLS: a fixed signer set rebuilds its state from relay history alone, at the cost of forward secrecy. [Smart Vaults](https://github.com/smartvaults/smartvaults) first encrypted PSBT proposals under a shared key on Nostr, in 2023. RoundTable adds the setup, attribution, review and signing-safety rules.

### The stream event

Every message is three nested layers:

| Layer | Kind | Signed by | Holds |
|---|---|---|---|
| Wrap | 9389 | The sender's per-table publisher key | The encrypted seal |
| Seal | 20013 | The author's coordination key | The encrypted rumor |
| Rumor | 78 | Nobody | The payload, bound to one table by its tags and padded to 5,007, 10,383 or 21,135 bytes |

Both encrypted layers use NIP-44 v2 under one stream key, with the conversation key of that key with itself.

<details><summary>The full event</summary>

```text
{
  "id": "<id>",
  "kind": 9389,
  "pubkey": "<sender's per-table publisher key>",
  "created_at": 1765000000,
  "tags": [],
  "content": nip44_encrypt(conv_key, {
    "id": "<id>",
    "kind": 20013,
    "pubkey": "<author's coordination key>",
    "created_at": 1765000000,
    "tags": [],
    "content": nip44_encrypt(conv_key, {
      "kind": 78,
      "created_at": 1765000000,
      "tags": [["d", "roundtable"], ["w", "<wallet id>"], ["e", "0"]],
      "content": "<base64 frame, zero-padded to 5,007, 10,383 or 21,135 bytes>"
    }),
    "sig": "<author's signature>"
  }),
  "sig": "<publisher key's signature>"
}
```

Every `content` is base64.

</details>

How it differs from NIP-59 and Concord:
- **A fixed author.** NIP-59 wraps with a one-time key and a randomized timestamp. RoundTable wraps with a stable per-table key and the real time, so relays serve by author and receivers drop strangers before decrypting.
- **Its own kind.** Kind 9389 is a regular kind with no `p` tag. Relays store it like any other event. It isn't yet in the NIPs registry.
- **Two kinds of author.** During setup, everyone on a lane signs with one shared key, so relays can't tell participants apart. After setup, each member signs with its own publisher key.
- **Authorship inside.** The seal carries the author's signature, so a message keeps its author when another member re-sends it. It shares the wrap's key, so it adds authorship, not secrecy. Its kind is in the ephemeral range, as in Concord, so it never exists as a standalone event.
- **Findable checkpoints.** A nonce checkpoint's wrap carries a `["c", <slot>]` tag, so the newest one comes back from a `limit: 1` query.

The key derivations differ from Concord's, so the two aren't byte-compatible.

### Keys

Each member holds two sets of keys: Bitcoin keys in the wallet, and Nostr keys in RoundTable. The two are separate by design. A Nostr signature never authorizes a spend.

**Each member's keys:**

| Key | Does | Visible to |
|---|---|---|
| Bitcoin key or FROST share | Signs spends | The wallet only |
| Coordination key | The member's identity: signs seals, setup messages, origin stamps and declines | Members only, inside the ciphertext |
| Publisher key | Signs the member's outer events, and answers NIP-42. Derived per table | Relays |

**The table's keys and secrets, all from the founder:**

| Key | Does | Visible to |
|---|---|---|
| Invitation key | Lets its holder claim one seat | Members |
| Formation secret | Keys the setup stream. It travels in each invitation | Members |
| Table root | Keys the table stream. Each seat receives it encrypted to its coordination key | Members |

A stream's key is derived from its secret with HKDF, and its NIP-44 key is that key's conversation key with itself. Stream keys never rotate.

**From the words to every key, in the reference wallet:**

```text
12 words ─┬─ m/48'/1'/0'/2' ───────────────────────────────────────────▶ Bitcoin account key
          └─ m/48'/1'/0'/3' ─ signs "RoundTable identity v1" ─ HMAC ─▶ coordination key
                                                                             │
                                                        HKDF over each table's setup id
                                                                             ▼
                                                                  publisher key, per table
```

One backup restores every key, and a member never handles an nsec. The identity signature is deterministic (RFC 6979, low-S, no low-R grinding), so any signer that signs messages the same way derives the same identity. The protocol itself needs only a coordination key per member; other wallets may derive it differently.

### Validating events

Relays are untrusted, so every receiver validates every event itself. Outsiders are rejected before any decryption, an accepted message is proven authentic and bound to its table, and a redelivery changes nothing. The checks run in four stages, cheapest first, and an event is dropped at the first failure:
1. **The wrap:** the right size, shape and kind; a timestamp from two hours before the table's creation to 30 minutes ahead; an author in the stream's author set; a valid id and signature; not seen before.
2. **The seal:** decrypts, is kind 20013, is canonical and carries a valid signature.
3. **The rumor:** decrypts, is kind 78, names this table and epoch, and holds a well-formed, zero-padded frame.
4. **The sender:** the seal's author may send that payload. A seal already held is a redelivery and changes nothing.

Each turn opens at most 64 events, and at most 16 from one publisher. Every object has exactly one valid encoding, so ids, signatures and deduplication agree across implementations; [protocol section 6](https://github.com/cofund-org/roundtable/blob/f72015d6a5efe2dd69e6489b40abeacd83c84fa7/docs/protocol.md#6-events) has the byte layouts.

### Delivery

- **Publishing.** Every event goes to every relay on the table's list, which holds 1 to 8 relays, fixed at setup. It counts as published once all of them accept it. The outbox resends the exact bytes. Authentication, rate-limit and transient errors are retried; any other refusal is final for that relay.
- **Reading history.** Plain NIP-01 filters by author and kind, plus `#c` for checkpoints. A returning member fetches each author's newest event, pages back to what it already holds, then stays subscribed. NIP-42 is answered when a relay asks.
- **Duplicates.** Dropped by event id and by seal id. Members re-publish open proposals as fresh wraps around the same seal, so no single relay can lose them.

### What relays see

- **They see** publisher keys, timing, size classes, checkpoint tags, IP addresses, and from subscription filters, which keys share a table.
- **They can't** read content, see coordination keys, or produce an event a wallet accepts.
- **They can** drop, delay, reorder, replay or refuse events. RoundTable never treats a relay's answer as proof that history is complete.

## How it works: Tally, the nonce management engine

A table gives a fixed set of signers a durable, shared channel, and that makes more than coordination possible. RoundTable uses it to make MuSig2 and FROST signing non-interactive. Both normally need a round of nonce exchange before anyone signs. With nonce preprocessing, each member publishes nonces to the table in advance, so a co-signer signs in one visit and no two signers need to be online together. Tally is the nonce management engine: it attempts to guarantee that a pre-published nonce is never used twice, even by a wallet whose storage has been rolled back.

**This construction needs more review before it can be declared safe to use.**

### The problem

A secret nonce is never stored. It is re-derived from a random per-table secret held in local storage, the batch it belongs to and its position. So only recorded state prevents a second use.
- **A restore from the words is safe.** It doesn't bring the per-table secret back, so old nonces can't be derived again.
- **A rolled-back copy of storage is the danger.** A device backup, a cloud sync or a browser-profile snapshot still holds the secret and a record saying a used nonce is unused. Signing two different transactions with one nonce reveals the key or share.

The record of use therefore has to live somewhere a rollback can't reach: on the relays.

### Three pieces

| Piece | What it is |
|---|---|
| Nonce window | A signed batch of up to 32 public nonce pairs, published by one member for one other member to use as proposer. It is tied to the block it was created at, can be named in new sessions for about three days and used for about four |
| Checkpoint | One signed record per member, on every relay, listing each active window with a bitmask of positions no longer available. Each new checkpoint carries every earlier bit forward and links to its predecessor |
| Burn before compute | Before any signing call with a pre-published nonce, the member marks those exact positions in a new checkpoint and confirms it on every relay |

The proposer signs with fresh nonces. Only co-signers use pre-published ones.

### Before a co-signer signs

1. **Read.** Fetch its own checkpoint from every relay, and adopt any burn it didn't know about.
2. **Reserve.** Check that every assigned position is free in the checkpoint, the journal and the local marker, then journal the reservation. From here the attempt can't be resumed.
3. **Publish.** Send a successor checkpoint naming exactly those positions to every relay. Every relay must accept it.
4. **Read back, then sign.** Every relay must return that exact event as the newest. Only then does each signing call run, once.

Bob holds a window of 8 pairs for Alice. Positions 0 and 1 are used, and Alice's session assigns him 2 and 3:

```text
before   sequence 7   window W1   unavailable 00000011
after    sequence 8   window W1   unavailable 00001111   this attempt 00001100
```

### What it guarantees

Each pre-published nonce enters a signing call at most once, including after local storage is rolled back to an older, consistent copy. That holds under four assumptions:
- each member has one active signing installation;
- at least one relay keeps each checkpoint until its window expires;
- the wallet has a fresh, verified view of the chain;
- the code is correct.

Two cases fall outside it. Two copies of one member running at once can both claim the same positions, and the conflict is detected only afterwards. And if every relay loses the newer checkpoints while local storage is also rolled back, nothing is left to compare against.

### What it costs

- **One unreachable relay blocks signing.** Every relay takes part in every read, publish and readback, so a relay that keeps its checkpoints is always consulted. There's no quorum.
- **An interrupted attempt is forfeited.** Its positions stay burned: a nonce can be wasted, never reused.
- **One 30-second exchange covers the whole attempt,** every input and signer group included.
- **Co-signers refresh their supply about every three days,** or the others can't start a payment that needs them.
- **FROST names every signer group containing the proposer,** up to six in 3-of-5, so whichever co-signers show up can finish. That costs up to three times the nonces per co-signer.
- **Sizes.** A checkpoint is at most 3,291 bytes, a 32-pair window at most 3,547 bytes, and each member keeps 96 available pairs per proposer.

In the reference wallet, the local marker lives outside each table's folder, so it catches a table rolled back on its own. A whole browser-profile rollback takes the marker with it, and protection then rests on the relays alone. [docs/tally.md](https://github.com/cofund-org/roundtable/blob/f72015d6a5efe2dd69e6489b40abeacd83c84fa7/docs/tally.md) has the full specification and safety argument.

## The open questions, and RoundTable's answers

Over the last few months, several threads here have each taken on one part of the coordinator problem: multisig removes the single trusted party, and coordinating it puts one back. Each left questions open. Here they are by stage, with RoundTable's answer to each.

| Stage | Open question | RoundTable's answer | Status |
|---|---|---|---|
| Setup | Can a relay split the group into separate sessions? (@benjaminevans, [MSP](https://delvingbitcoin.org/t/multisig-session-protocol-draft-spec-for-remote-multisig-setup-and-signing-needs-review/3103/2)) | Every seat signs one configuration id covering all seats, so a split group never finishes setup | Answered |
| Setup | Can the first message be authenticated without a guessable code? (@hellostranger, [MSP](https://delvingbitcoin.org/t/multisig-session-protocol-draft-spec-for-remote-multisig-setup-and-signing-needs-review/3103/4)) | Invitations carry high-entropy secrets, delivered out of band | Answered |
| Setup | How does each member know who holds each seat? ([MSP](https://github.com/KeylayBTC/msp)) | Only by trusting the founder, and comparing the first address out of band | Open |
| Transport | Is client sequencing safe under at-least-once delivery? (@rafaelturon, [#2852](https://delvingbitcoin.org/t/psbt-musig2-coordination-over-nostr-relays-transport-invariants-for-nonce-safety-under-at-least-once-delivery/2852/1)) | Each message is identified by its seal, so duplicates and reordering are harmless | Answered |
| Transport | Can relays stay blind without carrying spam? ([#2852](https://delvingbitcoin.org/t/psbt-musig2-coordination-over-nostr-relays-transport-invariants-for-nonce-safety-under-at-least-once-delivery/2852/1)) | Events from unknown authors are dropped before decrypting | Answered |
| Transport | Can misbehaviour be proven without a global log? ([#2852](https://delvingbitcoin.org/t/psbt-musig2-coordination-over-nostr-relays-transport-invariants-for-nonce-safety-under-at-least-once-delivery/2852/1)) | Seals, stamps, declines and checkpoints are signed evidence. A relay that withholds can't be proven to | Partly |
| Review | Must signers trust the coordinator's fee and change? ([BTSL](https://delvingbitcoin.org/t/btsl-bitcoin-transaction-schema-language-a-declarative-validation-schema-for-psbt-workflows/2338)) | Each wallet takes input values from its own chain view and computes fee and change itself | Answered |
| Signing | Can a restore, a sync or a rolled-back device reuse a nonce? (@rafaelturon [#2852](https://delvingbitcoin.org/t/psbt-musig2-coordination-over-nostr-relays-transport-invariants-for-nonce-safety-under-at-least-once-delivery/2852/10), @benjaminevans [#626](https://delvingbitcoin.org/t/state-minimization-in-musig2-signing-sessions/626/12), @davelund110 [#2395](https://delvingbitcoin.org/t/towards-a-k-of-n-lightning-network-node/2395/12)) | Tally keeps the record of use on every relay and reads it back before any signing call | Answered, if one relay keeps each checkpoint |
| Signing | Can pre-generated nonces fit BIP-373 PSBT fields? (@salvatoshi, [#626](https://delvingbitcoin.org/t/state-minimization-in-musig2-signing-sessions/626/11)) | Not yet. Nonce batches use RoundTable's own format | Open |
| Broadcast | Who broadcasts, and how are fees bumped? | Any member holding the complete transaction. A proposal can name the payment it replaces | Answered |
| Recovery | Can co-signers still spend if the coordinator disappears? (@Anzus_GemWallet, [#2957](https://delvingbitcoin.org/t/open-source-bitcoin-multisig-coordinator-shared-signing-queue-hardware-wallets-live-signet-demo/2957/2), [#2768](https://delvingbitcoin.org/t/towards-new-self-custody-best-practices/2768/4)) | There is no coordinator. A seat restores from its keys and setup archive, and reads its history from the relays | Answered |
| Interop | Can it use BIP-388 policies and standard PSBT fields? ([MSP](https://delvingbitcoin.org/t/multisig-session-protocol-draft-spec-for-remote-multisig-setup-and-signing-needs-review/3103/4), [#626](https://delvingbitcoin.org/t/state-minimization-in-musig2-signing-sessions/626), [#2960](https://delvingbitcoin.org/t/silent-payments-for-multiparty-wallets/2960)) | Not yet. RoundTable uses its own canonical formats | Open |

Three questions remain open: who holds each seat, a PSBT form for pre-published nonces, and standard formats.

## A way forward

RoundTable proposes a spec in five layers, each adoptable on its own:
1. **Envelope and transport:** the three layers, padding, deduplication and all-relay publication, as the normative invariants #2852 called for.
2. **Setup:** intent, claims, offers, candidate and configuration id, with BIP-388 wallet policies.
3. **Proposals and declines:** origin stamps, declines and closure, carrying standard PSBTs.
4. **Nonce checkpoints:** Tally, plus a PSBT form for pre-generated nonces beside BIP-373's fields.
5. **Recovery archive:** the signed setup record, aligned with BIP-138 where it can be.


## Trust and limits

| Party | Trusted for | Can | Can't |
|---|---|---|---|
| Relays | Availability. For MuSig2 and FROST, also keeping each member's newest checkpoint | Drop, delay, reorder, replay or refuse events | Read content or forge an event |
| A member | Its own approvals | Read all table traffic, withhold its own messages, decline | Spend below the threshold |
| The founder | Parameters, relays, and delivering each invitation to the right person | Keep an invitation and take that seat; reject setup in any seat's name | Change the configuration the other seats compute |
| The chain source | Correct chain data | Mislead the wallet only as far as the wallet's own checks allow | |

The limits, most serious first:
- **Fixed relays.** A relay lost for good stops MuSig2 and FROST signing for good. The design chooses safety over liveness.
- **No key rotation.** A leaked invitation decrypts the setup conversation, xpubs included, for as long as relays keep it.
- **One writer per member.** Two running copies of one member can reuse a nonce. Tally detects it only afterwards.

## Toward a standard

RoundTable is a work in progress. The goal is to develop it into a standard for multisig coordination, so that every wallet gets what it enables:

* **Easy multisig creation.** A group forms a wallet from invitations. Nobody copies xpubs or descriptors by hand.
* **Custody across institutions.** Each party keeps its own keys, chain view and approval, and no party coordinates for the others.
* **Privacy.** Relays never see an xpub, an amount or a transaction.
* **No coordinator server.** Ordinary Nostr relays carry the table, and any member can propose, sign, broadcast or recover.

Reaching that standard takes review and collaboration. Review the protocol, try to break Tally, and help turn the five layers above into a specification that is rock solid for everyone to build on.

**Jarol Rodriguez**

**[Cofund Research](https://getcofund.com/research)**

-------------------------

Anzus_GemWallet | 2026-12-10 01:40:41 UTC | #2

Thanks for picking up the recovery question. One follow-up from the user side: what happens if a member still has their keys but has lost the setup archive? Can they get it back from the relays or from the other members, or is it as important to back up as the seed?

-------------------------

rafaelturon | 2026-12-10 13:16:14 UTC | #3

[quote="jarolrod, post:1, topic:3451"]
* **Easy multisig creation.** A group forms a wallet from invitations. Nobody copies xpubs or descriptors by hand.
* **Custody across institutions.** Each party keeps its own keys, chain view and approval, and no party coordinates for the others.
* **Privacy.** Relays never see an xpub, an amount or a transaction.
* **No coordinator server.** Ordinary Nostr relays carry the table, and any member can propose, sign, broadcast or recover.

Reaching that standard takes review and collaboration. Review the protocol, try to break Tally, and help turn the five layers above into a specification that is rock solid for everyone to build on.

**Jarol Rodrigue**
[/quote]

Thanks for building against the three questions. I read protocol.md, tally.md,
architecture.md and preview-limits.md before writing this. Burn before compute
is the write-ahead rule from my thread, moved to where a rollback cannot reach,
and that is the right move. Notes in decreasing order of how much I think they
matter.

**1. Tally's liveness failures have no way out on a key-path-only descriptor.**
The wallet is a key-path-only Taproot descriptor, `tr(<aggregate xpub>)` for
MuSig2 and `tr(<group xpub>)` for FROST, with no script tree. Three things then
stop signing with nothing behind them: a relay "lost for good", since every
relay must take part and the relay list is inside the configuration id; a
recorded checkpoint conflict, which is never cleared automatically; and the
unbacked seat you already list. The second is reachable by an honest user. A
restore onto a new device while the old one still runs puts two installations
on one checkpoint slot, and supply maintenance runs every 60 seconds and on
every block, so both start writing to it without anyone trying to sign. In
n-of-n, one member's stop is everyone's.

For MuSig2, a script-path leaf with plain per-key signatures over the account
keys each seat already has would cover the first two. It needs no pre-published
nonce, so no Tally and no checkpoint. It costs weight and reveals the policy,
but only when the key path has failed. FROST would need per-seat spending keys
for the same thing. Did you consider it, or is an all-online round with fresh
nonces, outside Tally, meant to be the way out? And for the conflict case, what
is the manual path back into service?

**2. The relay count pulls safety and liveness in opposite directions.** With
all-of-n participation, each added relay makes the retention assumption easier
to satisfy and signing easier to block. One relay is the best case for liveness
and makes the rollback guarantee that relay's honesty. Did you weigh write and
read quorums of n − f with n ≥ 3f + 1, so that any read meets any write in at
least one honest relay? Safety drops from "one honest relay" to "at most f
faulty", and signing survives f outages. Four relays tolerate one, seven
tolerate two, both inside your current limit of eight.

**3. Signing a later manifest without asking (§8.9).** A proposer's marker
binds one manifest per txid, so a second manifest from the same proposer seat
for the same txid means either equivocation or a restored or second
installation of that proposer. With one copy of the co-signer it is harmless,
because the positions are burned. With two copies live in the same exchange
window, two manifests with different proposer nonces put two challenges against
one nonce position, and that is the one lever a co-member has. It is narrow.
But an honest proposer with one installation cannot emit a second manifest
anyway, and a blocked session is restarted by another seat. So limiting the
no-ask rule to a different proposer seat costs nothing in the normal case, and
one extra prompt after a proposer restore. Both manifests are signed by that
seat, so surfacing the pair is also evidence.

**4. The marker contract.** The installation binding is the device-local rule I
would have asked for, and you state its browser limit honestly. I would make it
part of the `NonceMarker` contract that a native host backs the installation
root with a non-exportable platform key.

**5. The table.** On my first question the honest summary is "no, so we do not
rely on it": the table stream is order-independent and nonce uniqueness is
Tally's job. That is a more useful answer than "Answered". The blind-relay
answer is fair: stable publisher keys and NIP-42 give a relay something to
filter on without reading content, at the linkage cost you already list.

-------------------------

