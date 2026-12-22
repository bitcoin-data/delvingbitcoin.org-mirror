# Querying For Balances Without Public Keys

shinobi | 2026-12-20 18:38:09 UTC | #1

The security risks of leaking public keys to third parties has been repeatedly used as a counter-argument for including secp256k1 as a standalone option in the new output type proposed by Waystone.

I believe, if you take the threat of *either* a quantum computer or a classical break of ECC security assumptions brought about by AI-powered mathematics breakthroughs, this risk is also present for secp521r1 as a standalone spending option. The only difference is a matter of computational costs and (assumed) timelines.

As such regardless of whether secp256k1 is included in whatever proposal is activated at the end of this, I view the ability of wallets to ascertain user balances without the use of public keys as a necessity.

This is a first pass at a BIP draft for hardware devices to support a new watch-only export flow using batches of individual addresses rather than xpubs or descriptors including public key materials.

## Caveats:

* This was LLM generated, so use that to inform your decisions on how to spend your time. I have gone through it to at least ascertain that the big picture conceptual flow accomplishes what it attempts to, but I am certain that there are many possible gaps such as being able to compose with existing descriptor formats without including public keys, the possibility of using the current PSBT spec without explicit field modifications, etc. None of any such design choices in the BIP are opinionated decisions, but simply the result of attempting to get this slopped together to get something published to have a discussion and consider feedback on the idea in a simple isolated scope.
* This does have subtle implications in the context of multiparty multisig. The two design choices i see are 1) accept the introduction of trust in parties public keys are shared with, 2) utilize tapscript to emulate a P2PKH style script in tapscript allowing sharing of public key hashes to be enough to construct the multisig scripts. It is **very important to note** in the case of 2, that in the event of an ECC break this introduces subtle attack possibilities. One quorum member could in theory initiate signing to receive the public key/signature from one member and withhold their own, resulting in a asymmetric directional leak of public key material. This wouldn't be that problematic in my opinion in a collaborative custody situation where the owner is a majority keyholder. Service providers could be required to sign first, ensuring the directional leak can only flow towards the legitimate owner, presenting a marginal new security risk of host compromise. In the context of more diverse quorums without a majority keyholder, this can become very problematic to the point that the scheme is simply not viable in those contexts.
* In the context of pure software wallets, private key material already exists on the device, meaning the presence of public key material presents no change in security model, and the use of Electrum protocol for balance querying is sufficient alone.

I am mostly interested in feedback from hardware wallet developers and wallet application developers designing tools meant to be used as an airgapped/isolated signing tool.

The draft is here:

https://github.com/Shitnobi/bips/blob/923a30f53fdedf8c1435b1e6dcba1b2dd0f3674d/bip-hashstone-watch-export.mediawiki

[details="Summary"]
<pre>
  BIP: <to be assigned>
  Layer: Applications
  Title: Hashstone Watch-Only Address Export and Address-Indexed PSBT Signing
  Author: <author>
  Status: Draft
  Type: Specification
  Assigned: 2026-12-19
  License: BSD-3-Clause
  Requires: 174, 340, 341, 342, 360, 370, 371
</pre>

==Introduction==

===Abstract===

This document defines a watch-only export format, a balance-query model, and
PSBT extensions for hardware wallets and other signing devices using
\[\[#references|Hashstone\]\] outputs. Hashstone combines
\[\[bip-0360.mediawiki|BIP 360\]\] Pay-to-Merkle-Root (P2MR) outputs with:

* SHRINCS signature verification through dedicated tapscript opcodes
  `OP_CHECKSHRINCS`, `OP_CHECKSHRINCSVERIFY`, and
  `OP_CHECKSHRINCSADD`;
* Schnorr-based secp521r1 (521r) verification added to the existing
  `OP_CHECKSIG*` opcodes by overloading a 66-byte public key;
* unchanged standalone secp256k1 `OP_CHECKSIG*` verification.

All Hashstone leaves run under BIP 342 tapscript, leaf version
`0xc0`. Hashstone does not add a new leaf version or blessed
combined key types; schemes are composed in ordinary script.

A hardware wallet exports only records of the form

<pre>
(profile, network, account, change, index, commitment) [+ address]
</pre>

It does not export extended public keys, chain codes, descriptors containing
keys, scripts, trees, or any elliptic-curve public key. The commitment is the
32-byte P2MR Merkle root. The `profile` identifies a fixed two-leaf
tree and its script template. Defined profiles use a SHRINCS leaf as one
spending path and either a secp256k1 leaf, a 521r leaf, or a secp256k1 + 521r
composite ECC leaf as the other. The two paths have OR semantics: the user
chooses at spend time whether to spend with ECC or with SHRINCS.

Because no xpub or descriptor is exported, the wallet tracks balances by
querying individual scriptPubKeys. The Electrum protocol's script-hash methods
are the required baseline: the wallet computes
`scripthash = reverse(SHA256(scriptPubKey))` and queries
`blockchain.scripthash.get_balance`,
`get_history`, `listunspent`, and
`subscribe`.

A PSBT identifies an input by its profile and address index. The wallet needs
only the prevout scriptPubKey and the index. The signing device reconstructs
the two leaf scripts, verifies that the reconstructed Merkle root matches the
prevout witness program, fills in the public key(s) in the selected leaf, and
signs. Public keys of a spending path never leave the device until a
transaction using that path is signed; they then appear only in that input's
witness script (and in the signed PSBT fields that carry it).

===Motivation===

Watch-only wallets normally import an extended public key or a descriptor.
Both expose elliptic-curve public keys and a chain code for an unlimited time.
A script-tree output address commits only to a hash of the script tree and
reveals no public key until a spend.

Hashstone gives users three choices inside P2MR outputs without giving up
existing Bitcoin primitives:

* a SHRINCS leaf, whose security rests only on SHA-256 and which remains usable
  if elliptic-curve cryptography breaks;
* a standalone secp256k1 leaf, retaining the efficient existing signing path
  for users who consider it safe;
* a secp521r1 leaf, or a composite leaf requiring both secp256k1 and 521r
  signatures, for users who want a larger classical curve or additive ECC
  security.

A separate SHRINCS leaf next to an ECC leaf gives the user a fallback that does
not require the ECC key to remain hidden or unbroken. The user can spend through
the efficient ECC leaf today and still retain a SHRINCS escape path for the
same UTXO, as long as the ECC leaf script is not revealed before they decide to
use it.

For this to work with a hardware wallet:

# the wallet software must track balances and select coins without receiving

an xpub or any public key;

# the PSBT creator must be able to request a signature for a UTXO knowing only

its P2MR address;

# the device must reconstruct the exact Hashstone leaf scripts from an index,

verify the commitment, and reveal only the public key(s) of the leaf it
actually signs.

This BIP specifies those three parts for Hashstone.

===Conventions===

* Multi-byte integers are little-endian unless stated otherwise.
* `||` denotes concatenation.
* `ser32(i)` is the 4-byte big-endian encoding used in BIP 32 paths.
* `compact_size(n)` is the CompactSize encoding of BIP 174.
* Tagged hashes `hash`<sub>TapLeaf</sub> and
  `hash`<sub>TapBranch</sub> are those of
  \[\[bip-0341.mediawiki|BIP 341\]\].
* `OP_CHECKSIG` is `0xac`,
  `OP_CHECKSIGVERIFY` is `0xad`,
  `OP_CHECKSHRINCS` is `0xd2`,
  `OP_CHECKSHRINCSVERIFY` is `0xd3`, and
  `OP_CHECKSHRINCSADD` is `0xd4`.
* A script push of `n` bytes (`1 ≤ n ≤ 75`) is
  the single byte `n` followed by the bytes.
* "Device" means the component holding the seed and signing keys, typically a
  hardware wallet. "Wallet" means the watch-only coordinator that tracks
  balances and builds PSBTs.
* Hashstone's consensus rules for P2MR, the SHRINCS opcodes, and the 521r
  `OP_CHECKSIG*` overload are normative for those primitives. This
  BIP specifies the address export, balance query, and PSBT protocol built on
  them.

==Specification==

===Hashstone output and leaf rules===

A Hashstone output is a \[\[bip-0360.mediawiki|BIP 360\]\] P2MR output:

<pre>
scriptPubKey = OP_2 OP_PUSHBYTES_32 root = 0x52 0x20 || root
</pre>

where `root` is the 32-byte Merkle root of the script tree. Its
address is the bech32m encoding of witness version 2 and `root`
(`bc1z...`, `tb1z...`, `bcrt1z...`).

Every leaf in the profiles below uses tapscript leaf version
`0xc0` and BIP 342 execution rules, with the Hashstone extensions:

* '''secp256k1 key:''' a 32-byte x-only key verified by the existing
  `OP_CHECKSIG*` rules (BIP 340/BIP 342).
* '''521r key:''' a 66-byte x-only secp521r1 key. Hashstone overloads
  `OP_CHECKSIG*` by public-key size: a 66-byte key selects the
  Schnorr-based 521r verification rules. The signature encoding, hash-type
  byte rule, and `key_version` are those of the Hashstone 521r
  specification. Hashstone documents 66-byte public keys and 132-byte
  signatures on `hashstone.org`; the initial Delving post says
  131-byte signatures, so implementations MUST follow the final Hashstone BIP
  for the exact signature length and encoding.
* '''SHRINCS key:''' a bare 48-byte SHRINCS public key verified by
  `OP_CHECKSHRINCS*`. SHRINCS signatures use
  *key_version* `0x03` and context
  `"bitcoin/tapscript"`. The SHRINCS indicator byte fixes the
  signature length, so the trailing hash-type byte is optional as in BIP 342:
  a signature of the exact SHRINCS length means `SIGHASH_DEFAULT`;
  a signature one byte longer carries a non-zero hash-type byte. In a script
  containing any `OP_CHECKSHRINCS*` opcode, the tapscript element
  and push limit is raised to 6,000 bytes by the Hashstone SHRINCS rule.

Hashstone deliberately has no prefixed key type byte and no combined
"blessed" key type. Combinations are written as ordinary script, for example
`<pk_K1> OP_CHECKSIGVERIFY <pk_521> OP_CHECKSIG`.

===Spending policy profiles===

A *profile* identifies a fixed tree shape and leaf script template. An
implementation assigns one profile to each exported address record. Defined
profiles all have two leaves at depth 1 and OR semantics. Leaf 1 is always the
SHRINCS path; leaf 2 is the ECC path.

{| class="wikitable"
|-
! Profile
! Name
! Leaf 1 (SHRINCS)
! Leaf 2 (ECC)
|-
| `0x01` || SHRINCS + k1 ||
`<pk`<sub>S</sub>`> OP_CHECKSHRINCS` ||
`<pk`<sub>K1</sub>`> OP_CHECKSIG`
|-
| `0x02` || SHRINCS + 521r ||
`<pk`<sub>S</sub>`> OP_CHECKSHRINCS` ||
`<pk`<sub>521</sub>`> OP_CHECKSIG` (66-byte key)
|-
| `0x03` || SHRINCS + k1+521r composite ||
`<pk`<sub>S</sub>`> OP_CHECKSHRINCS` ||
`<pk`<sub>K1</sub>`> OP_CHECKSIGVERIFY <pk`<sub>521</sub>`> OP_CHECKSIG`
|-
| `0x04`–`0x7f` || reserved || defined by a future profile || defined by it
|-
| `0x80`–`0xff` || reserved || — || —
|}

For a given `(profile, account, change, index)` the device derives:

* a 48-byte SHRINCS public key `pk`<sub>S</sub>;
* for profiles `0x01` and `0x03`, a 32-byte x-only
  secp256k1 public key `pk`<sub>K1</sub>;
* for profiles `0x02` and `0x03`, a 66-byte x-only
  secp521r1 public key `pk`<sub>521</sub>.

The leaf scripts are:

<pre>
script<sub>1</sub> = 0x30 || pk<sub>S</sub> || 0xd2
script<sub>2</sub> (profile 0x01) = 0x20 || pk<sub>K1</sub> || 0xac
script<sub>2</sub> (profile 0x02) = 0x42 || pk<sub>521</sub> || 0xac
script<sub>2</sub> (profile 0x03) = 0x20 || pk<sub>K1</sub> || 0xad
                                      || 0x42 || pk<sub>521</sub> || 0xac
</pre>

In `script`<sub>1</sub>, the pushed 48-byte key is the bare SHRINCS
key, followed by `OP_CHECKSHRINCS` (`0xd2`). In
`script`<sub>2</sub>, the 32-byte key is pushed with
`0x20` for secp256k1, and the 66-byte key is pushed with
`0x42` for 521r. Profile `0x03` requires both ECC
signatures: `OP_CHECKSIGVERIFY` consumes the secp256k1 signature
first, then `OP_CHECKSIG` checks the 521r signature. This leaf is
still an ECC-only path; a user who wants quantum resistance selects leaf 1.

The leaf hashes and root are:

<pre>
H<sub>1</sub> = hash<sub>TapLeaf</sub>(0xc0 || compact_size(len(script<sub>1</sub>)) || script<sub>1</sub>)
H<sub>2</sub> = hash<sub>TapLeaf</sub>(0xc0 || compact_size(len(script<sub>2</sub>)) || script<sub>2</sub>)
root = hash<sub>TapBranch</sub>(min(H<sub>1</sub>, H<sub>2</sub>) || max(H<sub>1</sub>, H<sub>2</sub>))
</pre>

Both leaves are at depth 1. The control blocks are:

<pre>
control<sub>1</sub> = 0xc1 || H<sub>2</sub>
control<sub>2</sub> = 0xc1 || H<sub>1</sub>
</pre>

The control byte is the leaf version `0xc0` with its low bit set.
A spend through `script`<sub>1</sub> reveals only
`script`<sub>1</sub>, `control`<sub>1</sub>, and the
SHRINCS signature. It commits to `H`<sub>2</sub> but does not reveal
`script`<sub>2</sub> or any ECC public key. A spend through
`script`<sub>2</sub> reveals `script`<sub>2</sub>, its
ECC public key(s), and its ECC signature(s), but not
`script`<sub>1</sub>.

Future profiles may define a three-leaf tree (for example separate SHRINCS,
secp256k1, and 521r leaves) or other Hashstone scripts. A device MUST reject a
profile it does not implement.

===Address index and key derivation===

An address is identified by:

* `profile` (1 byte),
* `account` (4 bytes, `0 ≤ account < 2`<sup>31</sup>),
* `change` (1 byte: `0x00` receive, `0x01` change),
* `index` (4 bytes, `0 ≤ index < 2`<sup>31</sup>).

The hardened-only path is

<pre>
m / 360' / coin_type' / account' / change' / index'
</pre>

with `coin_type = 0` on mainnet and `1` on test networks
(SLIP-44). The hardened child number for step `j` is
`ser32(j + 2`<sup>31</sup>`)`. Every step is hardened and no extended
public key exists.

The node key `k` at the path is derived with the HMAC-SHA512
hardened-only tree of the SHRINCS seed-derivation draft. The profile maps
`k` to its key types using domain-separated labels:

<
SHRINCS (48-byte key):
seed48 = HMAC-SHA512(Key = "Bitcoin SHRINCS keygen", Data = k)\[0:48\]
keypair = shrincs_keygen(seed48, shape = 0, depth = 31)   (UXMSS)
secp256k1 (32-byte x-only key):
d<sub>K1</sub> = int(HMAC-SHA512(Key = "Bitcoin P2MR secp256k1 key", Data = k)\[0:32\]) mod n<sub>K1</sub>
reject and retry with an incremented counter if d<sub>K1</sub> = 0.
pk<sub>K1</sub> = 32-byte X coordinate of d<sub>K1</sub>\*G (BIP 340 x-only key).
521r (66-byte x-only key):
d<sub>521</sub> = int(HMAC-SHA512(Key = "Bitcoin P2MR P-521 key", Data = k)) mod n<sub>521</sub>
reject and retry with an incremented counter if d<sub>521</sub> = 0.
If d<sub>521</sub>\*G has odd Y, use n<sub>521</sub> - d<sub>521</sub>.
pk<sub>521</sub> = 66-byte big-endian X coordinate of d<sub>521</sub>\*G.

The labels ensure that key types of an index are independent of one another.
A device MUST derive the same key pairs from the same seed and path after a
restore, MUST NOT use non-hardened derivation, and MUST NOT export a chain code
or extended key. Every index MUST use fresh keys for both leaves; a key or
index MUST NOT be reused across addresses or profiles.

===Address export===

A device exports a set of *watch records*. A Hashstone watch record is:

{| class="wikitable"
|-
! Offset
! Size
! Field
|-
| 0 || 1 || `profile`
|-
| 1 || 1 || `network`: `0x00` mainnet, `0x01` testnet, `0x02` signet, `0x03` regtest
|-
| 2 || 4 || `account`, little-endian
|-
| 6 || 1 || `change`: `0x00` receive, `0x01` change
|-
| 7 || 4 || `index`, little-endian
|-
| 11 || 32 || `root`, the P2MR Merkle root
|-
| 43 || 1 || `address_len`
|-
| 44 || `address_len` || ASCII/UTF-8 address string (may be length 0)
|}

A batch is:

<pre>
"HSTN" (4 ASCII bytes) || version (1 byte, 0x01) || count (2 bytes, little-endian) || watch record * count
</pre>

Transports (USB, QR, file exchange) MAY add their own framing, but MUST
preserve the fields. A wallet MUST verify, when `address` is present,
that it is the canonical bech32m witness version 2 address for
`(network, root)`, and MUST reject a mismatch. If
`address_len = 0`, the wallet derives the address from
`root`. The wallet derives the scriptPubKey as
`0x52 0x20 || root`.

A device MUST NOT include in an export any public key, xpub, chain code,
descriptor key expression, leaf script, leaf hash, script tree, or proof. The
only key-derived data is the 32-byte Merkle root and the address derived from
it. The device MUST NOT export `script`<sub>1</sub> or
`script`<sub>2</sub>, because either reveals a public key of an
unspent output.

The wallet stores the mapping
`(network, root) → (profile, account, change, index)`. It
requests sequential indices and SHOULD use a gap limit of at least 20 unused
receive and change records. A device MAY limit batch size and MAY refuse to
export an index that has already been used for a different profile, account,
change value, or network.

===Balance and history querying with Electrum===

Because no xpub or descriptor is exported, the wallet cannot perform an
xpub-based gap scan or derive addresses itself. It MUST query the chain by
individual scriptPubKey. The Electrum protocol's script-hash API is the required
baseline.

For each exported record:

# Compute `scriptPubKey = 0x52 0x20 || root`.

# Compute the Electrum script hash:

<pre>scripthash = hex(reverse_bytes(SHA256(scriptPubKey)))</pre>

(64 lowercase hex characters).

# Query an Electrum server (or a server exposing the same API):

* `blockchain.scripthash.get_balance(scripthash)` for confirmed and
  unconfirmed balance;
* `blockchain.scripthash.get_history(scripthash)` for history;
* `blockchain.scripthash.listunspent(scripthash)` for spendable
  UTXOs (tx_hash, tx_pos, height, value);
* `blockchain.scripthash.subscribe(scripthash)` for updates;
* `blockchain.transaction.get(txid, true)` (and raw transaction
  retrieval) to obtain prevouts as needed for PSBT construction.

# Use JSON-RPC batching or subscriptions for the whole exported set. The wallet

scans sequential receive and change records until the gap limit and
subscribes to the active window.

The wallet MUST use `blockchain.scripthash.*` (not an address-string
method) because the script hash is defined on the raw scriptPubKey and does not
depend on the address rendering. Hashstone addresses are P2MR witness version 2,
so the same script-hash query works regardless of which Hashstone profile
produced the leaf scripts; the server does not need to understand SHRINCS,
secp256k1, 521r, or leaf scripts to report balances and UTXOs.

Electrum server requirements:

* The server MUST index all transaction outputs by scriptPubKey, including
  witness version 2 outputs (`OP_2 OP_PUSHBYTES_32 <root>`),
  without filtering or treating them as nonstandard/unspendable for indexing
  purposes.
* The server MUST implement the `blockchain.scripthash.*` methods
  and return correct confirmed/unconfirmed balances, histories, and UTXOs for
  those scriptPubKeys.

When a UTXO is found, the wallet looks up its scriptPubKey in the watch map to
obtain `(profile, account, change, index)` and builds the PSBT input
fields below. A UTXO whose scriptPubKey is not in the watch map cannot be spent
by this wallet; the device must export the corresponding record.

Privacy and trust: querying individual script hashes reveals the wallet's
address set to the Electrum server, as with any Electrum wallet. Wallets SHOULD
support a user-configured server or a local/self-hosted indexer. An Electrum
server is trusted for balance and UTXO data under the usual Electrum trust
model; wallets that require stronger guarantees MUST verify transaction
inclusion proofs or use a trusted validating backend. The protocol does not
reveal public keys to the server.

===PSBT extensions===

The new fields use provisional type values. They MUST be replaced by assigned
values in the PSBT type registry before this document reaches Final status.

{| class="wikitable"
|-
! Field
! Type (provisional)
! Key data
! Value
|-
| `PSBT_IN_P2MR_ADDRESS_INDEX` || `0x30` || empty ||
`profile (1) || account (4 LE) || change (1) || index (4 LE)`
|-
| `PSBT_IN_P2MR_SPEND_PATH` || `0x31` || empty ||
`path (1)`
|-
| `PSBT_IN_HASHSTONE_SIG` || `0x32` ||
`leaf hash (32) || key ordinal (1) || pubkey_len (1) || pubkey` ||
signature element as pushed in the witness
|-
| `PSBT_OUT_P2MR_ADDRESS_INDEX` || `0x12` || empty ||
`profile (1) || account (4 LE) || change (1) || index (4 LE)`
|}

Values and rules:

* `PSBT_IN_P2MR_ADDRESS_INDEX` and
  `PSBT_OUT_P2MR_ADDRESS_INDEX` are 10 bytes. They identify the
  profile and index whose Merkle root must match the prevout scriptPubKey
  (input) or output scriptPubKey (output).
* `PSBT_IN_P2MR_SPEND_PATH` is 1 byte:
  `0x00` = signer decides (a signer SHOULD default to leaf 1, the
  SHRINCS path, and MUST display the chosen path); `0x01` = leaf 1
  (SHRINCS, `PSBT_IN_HASHSTONE_SIG` key ordinal 0);
  `0x02` = leaf 2 (ECC; secp256k1, 521r, or composite depending on
  the profile). Any other value is invalid.
* `PSBT_IN_HASHSTONE_SIG` is added only by the signer after signing.
  Key data identifies the leaf by its tapleaf hash, the 0-based key ordinal in
  that leaf's template, and the public key bytes as they appear in the leaf
  script without the push opcode: 48 bytes for SHRINCS, 32 for secp256k1, 66
  for 521r. For profile `0x03`, leaf 2 has key ordinal 0 for the
  secp256k1 signature and key ordinal 1 for the 521r signature. The value is
  the complete signature element as pushed in the witness, including the
  hash-type byte where the scheme requires or permits it. Before signing, an
  indexed input MUST NOT contain this field.

After signing, the signer also adds the selected leaf script and control block
using BIP 371's `PSBT_IN_TAP_LEAF_SCRIPT` (`0x15`): key
data is the control block (`1 + 32*m` bytes; 33 bytes for the
depth-1 profiles here), and value is the selected leaf script followed by the
leaf version byte `0xc0`. The signer MUST add only the selected
leaf; it MUST NOT add the sibling leaf or the full tree.

Requirements for an input carrying `PSBT_IN_P2MR_ADDRESS_INDEX`:

* `PSBT_IN_WITNESS_UTXO` MUST be present, and its scriptPubKey MUST
  be `OP_2 OP_PUSHBYTES_32 <32-byte root>`. A signer MUST fail
  otherwise.
* Before signing, the input MUST NOT contain any of
  `PSBT_IN_PARTIAL_SIG`, `PSBT_IN_BIP32_DERIVATION`,
  `PSBT_IN_TAP_KEY_SIG`, `PSBT_IN_TAP_SCRIPT_SIG`,
  `PSBT_IN_TAP_LEAF_SCRIPT`,
  `PSBT_IN_TAP_BIP32_DERIVATION`,
  `PSBT_IN_TAP_INTERNAL_KEY`, `PSBT_IN_TAP_MERKLE_ROOT`,
  the P2MR-PQC PSBT fields (`PSBT_IN_PQ_SCRIPT_SIG`,
  `PSBT_IN_PQ_KEY_DERIVATION`), or
  `PSBT_IN_HASHSTONE_SIG`. A signer MUST reject an indexed input
  that contains them before signing.
* If present, `PSBT_IN_P2MR_SPEND_PATH` MUST be a defined value.

Requirements for an output carrying `PSBT_OUT_P2MR_ADDRESS_INDEX`:

* The output's scriptPubKey MUST equal
  `0x52 0x20 || root` for the root reconstructed from the record. A
  signer MUST fail otherwise.
* The output MUST NOT carry `PSBT_OUT_TAP_TREE` (which would reveal
  both leaf scripts), `PSBT_OUT_TAP_BIP32_DERIVATION`,
  `PSBT_OUT_TAP_INTERNAL_KEY`, or
  `PSBT_OUT_PQ_KEY_DERIVATION`. A signer MUST reject such an output.
  Unspent outputs, in particular change, MUST NOT reveal any public key.

A PSBT may mix indexed and ordinary inputs and outputs. Fields for other input
types are unaffected.

===Sighash rules===

The signature message for a Hashstone input is the BIP 342 common signature
message with `ext_flag = 1` and the tapleaf hash of the selected
leaf, using the rules of the opcode that verifies each key:

* '''secp256k1''' uses existing BIP 342 `OP_CHECKSIG*` rules
  (`key_version = 0x00`, optional hash-type byte).
* '''521r''' uses the Hashstone `OP_CHECKSIG*` overload rules for a
  66-byte key, including the `key_version`, context/tag, and
  optional or mandatory hash-type byte defined by the Hashstone 521r
  specification.
* '''SHRINCS''' uses `OP_CHECKSHRINCS*` with
  `key_version = 0x03` and context
  `"bitcoin/tapscript"`. The hash-type byte is optional; absence
  means `SIGHASH_DEFAULT`, and a present byte MUST be non-zero.

For profile `0x03`, both checks in the composite leaf verify
signatures over the same BIP 342 sighash, but each signature uses the
`key_version` and signature encoding of its own scheme. A signer
MUST NOT apply the SHRINCS or BIP 340 rules to a 521r key, or vice versa.

As in BIP 371, a P2MR input uses `SIGHASH_DEFAULT` unless
`PSBT_IN_SIGHASH_TYPE` says otherwise. A signer MUST refuse to sign
when the requested hash type conflicts with
`PSBT_IN_SIGHASH_TYPE` or with an already present signature, or when
the selected leaf cannot encode the requested type.

===Roles and signing procedure===

'''Exporter (device).''' Produces watch records and never exports scripts or
keys.

'''Watch-only wallet.''' Imports watch records, tracks balances with the
Electrum script-hash queries above, and constructs a PSBT. For an input
spending a tracked UTXO it sets `PSBT_IN_WITNESS_UTXO` (or provides
the previous transaction where required) and
`PSBT_IN_P2MR_ADDRESS_INDEX` from the UTXO's record, and optionally
`PSBT_IN_P2MR_SPEND_PATH`. For a change output it selects an
exported change record and sets `PSBT_OUT_P2MR_ADDRESS_INDEX`. The
wallet needs no leaf script, public key, descriptor, or xpub.

'''Device signer.''' For each indexed input:

# Parse `profile`, `account`, `change`,

`index`.

# Derive the profile's key pair(s) for

`m/360'/coin_type'/account'/change'/index'` and build
`script`<sub>1</sub>, `script`<sub>2</sub>,
`H`<sub>1</sub>, `H`<sub>2</sub>, and
`root` for that profile.

# Verify that `root` matches the prevout scriptPubKey's 32-byte

witness program. Fail on mismatch.

# Select the leaf from `PSBT_IN_P2MR_SPEND_PATH` or the signer's

policy for `0x00` (default leaf 1, SHRINCS).

# Verify the absence of forbidden fields, check the sighash against

`PSBT_IN_SIGHASH_TYPE`, and compute the signature message for
the selected leaf using the correct opcode rules.

# Sign. SHRINCS uses stateful signing only when a valid, never-reused state

record for that key is available; otherwise it signs statelessly. The ECC
leaf uses secp256k1, 521r, or both as the profile requires.

# Add `PSBT_IN_TAP_LEAF_SCRIPT` for the selected leaf only and

`PSBT_IN_HASHSTONE_SIG` for each required signature. Do not add
the sibling script or tree.

For each output with `PSBT_OUT_P2MR_ADDRESS_INDEX`:

# Derive the root from the record and verify that the output's scriptPubKey

equals `0x52 0x20 || root`. Fail on mismatch.

# Display the output as change when `change = 0x01` and show its

amount. Do not add any tree, script, or key field.

The signer performs its usual amount, fee, locktime, and sighash checks over the
whole transaction. The wallet's Electrum server is not trusted for the final
amounts or destination; the device displays and checks them.

'''Finalizer.''' For each signed indexed input, reads the selected leaf script
and control block from `PSBT_IN_TAP_LEAF_SCRIPT` and the signature(s)
from `PSBT_IN_HASHSTONE_SIG`. It verifies that the leaf, control
block, and prevout root agree, assembles the witness satisfaction in the
leaf's script order, sets `PSBT_IN_FINAL_WITNESS` (and other BIP 174
final fields as needed), and removes the PSBT index, path, signature, and leaf
script fields. For P2MR the witness is the satisfaction elements followed by
the leaf script and the control block (BIP 360). For profile `0x03`
the satisfaction order is `[sig`<sub>521</sub>`, sig`<sub>K1</sub>`]`
before the script and control block, so `OP_CHECKSIGVERIFY` consumes
`sig`<sub>K1</sub> first and `OP_CHECKSIG` then consumes
`sig`<sub>521</sub>. Finalization MUST fail if the reconstructed
root does not match the prevout.

==Test Vectors==

These vectors fix the P2MR tree construction and field encodings. The keys are
chosen for readability; the 66-byte 521r key is not a valid curve point, and
these vectors must not be used to test signature verification.

===Vector 1: profile 0x01 (SHRINCS + k1)===

<p
profile  = 0x01
account  = 0
change   = 0x00
index    = 0
pk_S     = 101112131415161718191a1b1c1d1e1f202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3f
pk_K1    = 505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6f
script_1 = 30101112131415161718191a1b1c1d1e1f202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3fd2
script_2 = 20505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6fac
H_1      = 913075e73bc66f82ffc6018f766bc5e0d49208480a2c2bb2e2edea5cc0b994ce
H_2      = 136f3c54cafa3866ab8e1e26c3744aec1e77c974545ccae0d907a2de37d8adb8
root     = 4a04a82eea2e67d3592c2db34662340f1721d7537fa6b4c5644d8740a07320be
scriptPubKey = 52204a04a82eea2e67d3592c2db34662340f1721d7537fa6b4c5644d8740a07320be
address  = bc1zfgz2sth29enaxkfv9ke5vc35putjr46n07ntf3tyfkr5pgrnyzlqkuycpx
control_1 = c1136f3c54cafa3866ab8e1e26c3744aec1e77c974545ccae0d907a2de37d8adb8
control_2 = c1913075e73bc66f82ffc6018f766bc5e0d49208480a2c2bb2e2edea5cc0b994ce
===Vector 2: profile 0x02 (SHRINCS + 521r)===

<pre><pre>
profile  = 0x02
account  = 0
change   = 0x00
index    = 0
pk_S     = 101112131415161718191a1b1c1d1e1f202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3f
pk_521   = 404142434445464748494a4b4c4d4e4f505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6f707172737475767778797a7b7c7d7e7f8081
script_1 = 30101112131415161718191a1b1c1d1e1f202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3fd2
script_2 = 42404142434445464748494a4b4c4d4e4f505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6f707172737475767778797a7b7c7d7e7f8081ac
H_1      = 913075e73bc66f82ffc6018f766bc5e0d49208480a2c2bb2e2edea5cc0b994ce
H_2      = d7d2a7c048be809ae41ceaef484d1c1fe81c932069f70662e28646c86e371197
root     = b1f40949169891b9dfdc1549639c8949ad28a2b2ccafe4611939ef9d3808ba3c
scriptPubKey = 5220b1f40949169891b9dfdc1549639c8949ad28a2b2ccafe4611939ef9d3808ba3c
address  = bc1zk86qjjgknzgmnh7uz4yk88yffxkj3g4jejh7gcge88he6wqghg7q40au9x
control_1 = c1d7d2a7c048be809ae41ceaef484d1c1fe81c932069f70662e28646c86e371197
control_2 = c1913075e73bc66f82ffc6018f766bc5e0d49208480a2c2bb2e2edea5cc0b994ce
</pre>Vector 3: profile 0x03 (SHRINCS + k1+521r composite)===

<pre>
pr<pre>
profile  = 0x03
account  = 0
change   = 0x00
index    = 0
pk_S     = 101112131415161718191a1b1c1d1e1f202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3f
pk_K1    = 505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6f
pk_521   = 404142434445464748494a4b4c4d4e4f505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6f707172737475767778797a7b7c7d7e7f8081
script_1 = 30101112131415161718191a1b1c1d1e1f202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3fd2
script_2 = 20505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6fad42404142434445464748494a4b4c4d4e4f505152535455565758595a5b5c5d5e5f606162636465666768696a6b6c6d6e6f707172737475767778797a7b7c7d7e7f8081ac
H_1      = 913075e73bc66f82ffc6018f766bc5e0d49208480a2c2bb2e2edea5cc0b994ce
H_2      = b2d381f67cf3de817e43e06f28ee394bab6a33b00fc6e36b79195ccc62517de2
root     = 44e2d84fc2e3c4e8e9d506dfe780927fb030b003c72796d6731b5d7dabc04e0b
scriptPubKey = 522044e2d84fc2e3c4e8e9d506dfe780927fb030b003c72796d6731b5d7dabc04e0b
address  = bc1zgn3dsn7zu0zw36w4qm070qyj07crpvqrcuned4nnrdwhm27qfc9syfdlml
control_1 = c1b2d381f67cf3de817e43e06f28ee394bab6a33b00fc6e36b79195ccc62517de2
control_2 = c1913075e73bc66f82ffc6018f766bc5e0d49208480a2c2bb2e2edea5cc0b994ce
</pre>T field encodings===

<pre>
PSBT_IN_P2MR_ADDRESS_INDEX (profile 0x01, account 0, change 0, index 0):
  01000000000000000000
PSBT_IN_P2MR_ADDRESS_INDEX (profile 0x01, account 2, change 1, index 5):
  01020000000105000000
PSBT_IN_P2MR_SPEND_PATH values:
  00 = signer policy / default leaf 1 (SHRINCS)
  01 = leaf 1 (SHRINCS)
  02 = leaf 2 (ECC; profile-specific k1, 521r, or composite)
</pre>

===PSBT flow vector===

For the profile 0x01 prevout above, a creator adds:

<pre>
PSBT_IN_WITNESS_UTXO        = ... 52204a04a82e...20be
PSBT_IN_P2MR_ADDRESS_INDEX  = 01000000000000000000
PSBT_IN_P2MR_SPEND_PATH     = 01        # SHRINCS leaf
</pre>

After signing, the signer adds `PSBT_IN_TAP_LEAF_SCRIPT` with key
data `control_1` and value `script_1 || 0xc0`, and
`PSBT_IN_HASHSTONE_SIG` with key data
`H_1 || 0x00 || 0x30 || pk_S` (key ordinal 0, 48-byte key). The final
witness is `[signature] [script_1] [control_1]`. The ECC public key
never appears and `script_2` is never revealed.

==Rationale==

'''Built on Hashstone's primitives.''' Hashstone keeps P2MR, adds SHRINCS as
dedicated tapscript opcodes, adds 521r by overloading existing
`OP_CHECKSIG*` on a 66-byte key, and keeps standalone secp256k1.
That composition is reflected directly in the profiles: leaf 1 is always a
SHRINCS leaf using `OP_CHECKSHRINCS`, and leaf 2 is an ECC leaf
using `OP_CHECKSIG` (or two chained script checks for composite
k1 + 521r).

'''No new leaf version or combined key types.''' All leaves are ordinary leaf
version `0xc0` tapscript. Hashstone's script composition means a
wallet does not need a new key-type registry or prefixed hybrid key encodings
to offer fallback paths. A composite ECC path is simply
`<pk_K1> OP_CHECKSIGVERIFY <pk_521> OP_CHECKSIG`. A
future profile can add another script without changing the export record or
PSBT address-index fields.

'''Why separate leaves for SHRINCS and ECC.''' A single script can require both
an ECC and a SHRINCS signature (AND), but the user may want to choose at spend
time whether to rely on ECC or on SHRINCS. Two leaves give OR semantics: either
path spends the output, and spending one path does not reveal the other leaf's
script or public key. Hashstone's preservation of standalone secp256k1 lets
profile `0x01` keep the most economical existing ECC path alongside
a SHRINCS fallback; profile `0x02` offers the larger curve; profile
`0x03` requires both ECC schemes for users who want additive ECC
security on the ECC path.

'''Why not export a descriptor or xpub.''' A descriptor containing an ECC key
or an xpub exposes the long-term public key material the script tree is
designed to hide. A descriptor also exposes the leaf script layout for every
address, which would reveal the ECC leaf script even when the user never spends
through it. The device reconstructs the tree from the index, so the wallet
never needs the descriptor; only the root is needed to recognize outputs and
query balances.

'''Why the wallet needs Electrum per-address queries.''' A normal watch-only
wallet derives addresses from an xpub and scans them. This protocol deliberately
does not export an xpub or any public key, so the wallet receives a finite set
of roots from the device and must ask an indexer about each one. Electrum's
script-hash abstraction is computed from the raw scriptPubKey, is independent
of the profile and leaf scripts, and already has methods for balance, history,
UTXO listing, and subscription. The same query works for every Hashstone
profile as long as the server indexes P2MR witness version 2 scriptPubKeys.

'''Reuse of BIP 371 for the selected leaf.''' Hashstone leaves are ordinary
tapscript, so tapleaf hashes and control blocks reuse BIP 341/342.
`0x15` carries the selected leaf script and control block after
signing, and `0x32` carries signatures for keys that BIP 371's
32-byte secp256k1 field cannot encode (SHRINCS, 48 bytes; 521r, 66 bytes) or a
second key in a composite leaf.

==Backward Compatibility==

The P2MR address format and scriptPubKey are unchanged from BIP 360; any
wallet supporting bech32m witness version 2 can pay to them. The export format
and profiles are new application-layer conventions. The new PSBT fields are
unknown fields to BIP 174 parsers, which must preserve them. A signer that does
not implement them will not sign an indexed input because the input has no
script or public-key fields; this is the intended failure mode.

Hashstone extends existing leaf version `0xc0` tapscript and
redefines `OP_SUCCESS210`–`OP_SUCCESS212` as the SHRINCS
opcodes, and adds 521r verification to `OP_CHECKSIG*` for 66-byte
keys. Before those rules activate, a P2MR output is an unknown witness version
2 output, an `OP_CHECKSHRINCS` opcode is an `OP_SUCCESSx`,
and a 66-byte key in `OP_CHECKSIG*` is an unknown key type that any
non-empty signature passes. Wallets and devices MUST NOT use any Hashstone
profile until P2MR and the Hashstone opcode/key rules are active on the network.

Electrum protocol messages are unchanged. Servers that index all scriptPubKeys
by script hash already answer `blockchain.scripthash.*` for P2MR
outputs; servers that filter outputs by witness version must be updated to
index witness version 2.

==Security Considerations==

'''Long-exposure quantum risk.''' The exported record contains a 32-byte P2MR
Merkle root and its address, neither of which reveals a public key. As long as a
UTXO is unspent and neither leaf script has been revealed, neither its SHRINCS
key nor its ECC public key is public. Spending through the SHRINCS leaf reveals
only the SHRINCS leaf script and the sibling leaf hash; it does not reveal the
ECC leaf script or public key. Spending through the ECC leaf reveals its public
key(s), which become vulnerable to long-exposure quantum key recovery from
broadcast onward. A user who expects a quantum threat should spend through the
SHRINCS leaf.

'''Weakest leaf in an OR tree.''' An OR tree is only as strong as the weakest
leaf whose script is known. If an ECC leaf script becomes known (because an
output at that index was spent through the ECC leaf, or because a script or
descriptor was exported), a quantum attacker who breaks the ECC scheme can
reconstruct the control block and spend through that ECC leaf. Profile
`0x01`'s standalone secp256k1 leaf is the most efficient and also
the one a user worried about 256-bit ECC should avoid spending or revealing.
Each index uses fresh keys, so revealing the ECC leaf at one index does not
reveal keys at another index. Reusing an index or key across addresses or
profiles would spread the exposure; implementations MUST use fresh keys per
index and MUST NOT export scripts, descriptors, or trees for unspent outputs.

'''Hashstone pre-activation hazards.''' Before Hashstone activates, P2MR
witness version 2 outputs are anyone-can-spend, `OP_CHECKSHRINCS*`
scripts contain `OP_SUCCESSx` opcodes and therefore succeed without
verifying a signature, and a 66-byte 521r key in `OP_CHECKSIG*` is an
unknown key type that succeeds on any non-empty signature. A device MUST NOT
export or sign for any profile until the network enforces all of the selected
leaf's rules.

'''PSBT leakage.''' Before signing, an indexed input or output MUST NOT contain
scripts, leaf trees, BIP 32 origins, or key fields. A signer MUST reject such
fields rather than ignore them. The signer adds only the selected leaf script
and only after signing; the sibling script is never added. Finalization removes
the watch fields. A signed PSBT for an ECC-path spend does contain the ECC
public key, because the final witness must; this is why the rule is "never
before signing", not "never in a signed transaction". A SHRINCS-path spend does
not reveal the ECC leaf even in the final transaction.

'''SHRINCS state and script limits.''' A SHRINCS key can sign a bounded number
of messages with small stateful signatures. A signer MUST NOT use a state value
twice; a state record belongs to the device that created it and must not be
copied, restored, or rolled back. A key restored from a seed backup has no
trusted state record and MUST sign statelessly. Two devices with the same seed
MUST NOT both sign statefully. A signer with no state storage signs statelessly.
Stateless signatures are much larger (about 5,777 bytes), so wallets must
account for them in fee estimation. Hashstone raises the tapscript element limit
to 6,000 bytes only for scripts containing `OP_CHECKSHRINCS*`; pure
ECC leaves keep the ordinary 520-byte tapscript limit. Relay policy may limit
witness item sizes further.

'''Sighash and scheme separation.''' Hashstone uses three distinct signature
verification rules under one leaf version: BIP 342 secp256k1, the 521r
`OP_CHECKSIG*` overload, and `OP_CHECKSHRINCS*`. A signer
MUST apply each scheme's own `key_version`, context/tag, and
hash-type-byte rule. It MUST NOT reuse a SHRINCS message construction for an
ECC key or treat a 66-byte key as an unknown key type. For profile
`0x03`, both ECC signatures cover the same sighash with their
respective scheme rules.

'''Device verification of the commitment.''' The device derives the root from
the index and compares it with the prevout scriptPubKey. A wrong index,
profile, account, change flag, or substituted address causes a root mismatch
and the device fails. The device must also verify change outputs with
`PSBT_OUT_P2MR_ADDRESS_INDEX` and display amounts; the index
authenticates the script, not the amount.

'''Export channel authenticity.''' Addresses are public, but an attacker who
can substitute records in the export channel can cause the wallet to display an
attacker-controlled receive address while the device holds keys for a different
one. The device should display or verify receive addresses out-of-band (for
example on its own screen or in a QR code), and the export channel should be
paired/authenticated. A wallet MUST verify any included address string against
`root`.

'''Electrum server trust and privacy.''' Per-address queries reveal the set of
watched script hashes, and therefore the wallet's addresses, to the server.
This is the standard Electrum privacy trade-off; a self-hosted server or
user-configured indexer mitigates it. An untrusted server can lie about
balances, histories, and UTXOs. A wallet that requires stronger guarantees must
verify transaction inclusion or use a trusted validating backend, and the
hardware device remains the final authority on amounts and destinations at
signing time. The query does not reveal public keys, and a server that only
indexes scriptPubKeys cannot derive the spending scripts from a P2MR root.

'''Short-exposure and mempool.''' P2MR protects against long-exposure attacks
while keys are hidden. When a spend is broadcast, its leaf script and public key
are exposed in the mempool. The SHRINCS leaf protects that window against
quantum key recovery; the ECC leaves do not. This is the expected tradeoff of
choosing an ECC path.

'''Hash collision margin.''' Like BIP 360 and P2WSH, P2MR uses a 256-bit hash,
providing 128-bit collision resistance and 256-bit preimage resistance. A
collision could let a different script tree spend the same output; this is the
security level BIP 360 specifies and is outside this document's scope.

==Reference Implementation==

No complete reference implementation of this document exists at the time of
writing. Hashstone's consensus rules and implementations are being finalized by
its authors; the P2MR tree construction is exercised by BIP 360's reference
code. Implementations should follow the Hashstone specification and its
reference implementations (Bitcoin Core, rbitcoin, and libbitcoin) for the
leaf rules and add the export, Electrum query, and indexed-field handling
specified here.

==Acknowledgements==

Thanks to the Hashstone authors for the P2MR + SHRINCS + 521r design, to the
BIP 360 authors for P2MR, and to the Hashcover and SHRINCS authors for the
SHRINCS opcode and signature specifications.

==References==

* $$
  https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835 Hashstone on Delving Bitcoin
  $$

* $$
  https://hashstone.org/ Hashstone: safeguarding Bitcoin from an ECC break
  $$

* \[\[bip-0360.mediawiki|BIP 360\]\]: Pay-to-Merkle-Root (P2MR)

* \[\[bip-0340.mediawiki|BIP 340\]\]: Schnorr Signatures for secp256k1

* \[\[bip-0341.mediawiki|BIP 341\]\]: Taproot: SegWit version 1 spending rules

* \[\[bip-0342.mediawiki|BIP 342\]\]: Validation of Taproot Scripts

* \[\[bip-0174.mediawiki|BIP 174\]\]: Partially Signed Bitcoin Transaction Format

* \[\[bip-0370.mediawiki|BIP 370\]\]: PSBT Version 2

* \[\[bip-0371.mediawiki|BIP 371\]\]: Taproot Fields for PSBT

* $$
  https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559 Hashcover on Delving Bitcoin
  $$

* $$
  https://github.com/bitcoin-hashcover/bips/blob/d8af116806fadf8092167b71ec69bda1fa772659/bip-checkshrincs.md OP_CHECKSHRINCS BIP draft
  $$

* $$
  https://github.com/SHRINCS/shrincs-bip SHRINCS draft
  $$

* $$
  https://github.com/rbitcoin-org/libsecp521r1 libsecp521r1
  $$

* $$
  https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789 Waystone on Delving Bitcoin
  $$

* $$
  https://electrum-protocol.readthedocs.io/en/latest/ Electrum Protocol
  $$

  (`blockchain.scripthash.*` methods)

==Changelog==

* 2026-12-19: Initial Hashstone-specific draft.

[/details]

-------------------------

joostjager | 2026-12-21 10:03:03 UTC | #2

Very happy to see work on this. The underlying address export mechanism seems valuable independently of Hashstone, and could already benefit P2WPKH users today.

I'd also distinguish between supporting public key confidentiality and enforcing it. Unless the signing device blocks silent public key exports through its other interfaces, malware could still harvest keys.

An opt-in firmware mode enforcing confidentiality would complement this proposal nicely. I recently suggested something along these lines to Trezor: [https://github.com/trezor/trezor-firmware/issues/8592](https://github.com/trezor/trezor-firmware/issues/8592?utm_source=chatgpt.com)

-------------------------

shinobi | 2026-12-21 16:15:40 UTC | #3

I think with how derivation paths are isolated, as long as keys for new address types are derived properly without using old derivation paths this can be properly scoped and isolated for the new address type only, so it shouldn't require a complete lockdown of public key material in general, and exporting anything related to legacy address types should not pose a risk to key-material for the new addresses.

-------------------------

shesek | 2026-12-22 03:35:59 UTC | #4

I would also mention under *Motivation* that exporting a list of pre-generated addresses is the *only* option with SHRINCS in the P2MR tree, since it doesn't support unhardened derivation. Wallets would have to implement something like this even if they don't care about hiding EC pubkeys.

Also happy to see you working on this, thank you. :)

-------------------------

