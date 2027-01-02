# How can Bitcoin add new signatures without splitting the chain? SHRINCS and P-521 verification, proved in C and in Rust

mounirrquiba | 2027-01-01 17:16:17 UTC | #1

Hello, and happy new year to all!

The day Bitcoin accepts a new signature, every node will have to give the same answer, on every byte. A single difference, and the chain splits in two.

On 30 December, five US agencies asked to move faster away from elliptic curves over prime fields, [other than P-384 and P-521](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/).

I took the two signatures that people talk about for what follows secp256k1: SHRINCS (BIP 363), which rests on SHA-256 alone and aims to resist a quantum computer, and Schnorr on the larger curve P-521. And I wanted this answer to be proved, not only tested. Then I went all the way: whole programs that use them, and a branch of Bitcoin Core where a coin is spent with the two at once.

## 1. The proofs

For each signature, there is one specification, written in Lean, and two libraries, one in C, the other in Rust. A machine has checked that both accept **exactly** the signatures that the specification accepts, whatever bytes they are given. Not one case more, not one less.

| | SHRINCS | Schnorr on P-521 |
| --- | --- | --- |
| What is followed | BIP 363 | draft 6 of libp521 |
| The Rust, proved in Lean | 50 theorems | 119 theorems |
| The C, proved in Rocq | 47 theorems | 169 theorems |
| Replay all of it | [shrincs-proofs](https://github.com/bitcoin-2050/shrincs-proofs) | [p521-schnorr-proofs](https://github.com/bitcoin-2050/p521-schnorr-proofs) |

The P-521 format of the Waystone draft is another one, not proved yet: see part 4.

That makes 385 theorems, more than 2,600 with their lemmas, and 56,000 lines of Lean and Rocq without counting the automatic translations, with not a single `sorry` nor `Admitted`. They go all the way down: the multiplication modulo 2^521 - 1, the additions of points, SHA-256, SHAKE256, each tree of SHRINCS. The specification goes from Lean to Rocq, so the C and the Rust are judged on the same specification.

You do not have to believe me. Docker, with 10 GB of memory and 10 GB of disk, and an hour and a half:

```sh
git clone https://github.com/bitcoin-2050/shrincs-proofs
git clone https://github.com/bitcoin-2050/shrincs-rs
git clone https://github.com/bitcoin-2050/shrincs
cd shrincs-proofs && ./reproduce.sh --quick
```

Without `--quick`, the command also puts mistakes in the C, one by one, and checks that the proofs break every time. What the proofs assume, for example that the loops of the C end, is written in black and white in [ASSUMPTIONS.md](https://github.com/bitcoin-2050/shrincs-proofs/blob/a6d260c988d540e076ee07a4e07d06baa4132b76/ASSUMPTIONS.md). They are about verification, in the portable code; signing, the code made for each processor, and the compiler's 128-bit integers, which the P-521 library in C uses by default, are tested.

## 2. The libraries

| | SHRINCS | Schnorr on P-521 |
| --- | --- | --- |
| Public key | 48 bytes | 66 bytes |
| Signature | from 548 bytes, or 5,777 without a state | 131 bytes |
| To verify, on a 64-bit ARM processor | 4 µs for the shortest, 25 µs without a state; 25 and 155 µs without the SHA-2 instructions | 58 µs |
| And also | 27 KB of code to verify on a Cortex-M4 | MuSig2, FROST, adaptor signatures, a tree of keys |
| The code | [C](https://github.com/bitcoin-2050/shrincs), [Rust](https://github.com/bitcoin-2050/shrincs-rs) | [C](https://github.com/bitcoin-2050/p521-schnorr), [Rust](https://github.com/bitcoin-2050/p521-schnorr-rs) |

No dependency, MIT license. The C versions are one file to compile, with no memory allocation.

One point not to miss with SHRINCS: its short signatures count their uses. Two signatures at the same count, after a backup was put back for example, and anyone can forge one. The one without a state does not have this risk.

## 3. What you can build with them

I wrote fourteen whole programs, in Rust, to run as they are and then take into your own project:

- [update a device from afar](https://bitcoin2050.org/cookbook/shrincs/device-update/);
- [replace a stolen key](https://bitcoin2050.org/cookbook/shrincs/safe-key/) in products already sold;
- [keep a journal](https://bitcoin2050.org/cookbook/shrincs/signed-journal/) where any line changed shows;
- [let two people out of three sign](https://bitcoin2050.org/cookbook/p521-schnorr/two-of-three/), with [a key that nobody ever has whole](https://bitcoin2050.org/cookbook/p521-schnorr/make-key-together/);
- [sell a file to a stranger](https://bitcoin2050.org/cookbook/p521-schnorr/sell-a-file/): taking the payment reveals the key of the file.

Each page shows the code, explains it, and says what can go wrong: [the seven of SHRINCS](https://bitcoin2050.org/cookbook/shrincs/), [the seven of P-521](https://bitcoin2050.org/cookbook/p521-schnorr/).

## 4. In Bitcoin Core

On 30 December, the authors of Waystone published three drafts that put these two signatures in Bitcoin outputs: [Waystone](https://github.com/BitcoinWaystone/bips/pull/2), [Wayscript](https://github.com/BitcoinWaystone/bips/pull/1), [Schnorr for secp521r1](https://github.com/BitcoinWaystone/bips/pull/3). I coded them on top of Bitcoin Core. With 2.5 GB of disk and the tools listed at the end, paste this line:

```sh
git clone -b waystone --depth 2 https://github.com/bitcoin-2050/bitcoin-core waystone && cd waystone && contrib/waystone/demo.py
```

About three minutes later, your node has paid a `bcrt1z…` address, refused two spends where a single bit of the signature had changed, one of them in a block too, and accepted the good one:

```
[5/6] Try to spend it with one bit of the signature changed
      in the P-521 part     refused: mempool-script-verify-flag-failed (Invalid Wayscript signature)
      in the SHRINCS part   refused: mempool-script-verify-flag-failed (Invalid Wayscript signature)
      in a block            refused: block-script-verify-flag-failed (Invalid Wayscript signature)

[6/6] Spend it with the signature as it was made
      accepted, in a block
```

This happens on a private chain, removed at the end: no real coin is touched. The design is that of the authors of Waystone, the branch will follow their texts, and I am not opening a PR. It is one commit, `2d8a60db1f08` today, with 813 lines in the node, to read from [`wayscript.cpp`](https://github.com/bitcoin-2050/bitcoin-core/blob/2d8a60db1f08255ab24e9f81c14f205df49c7bd4/src/script/wayscript.cpp). Their P-521 format is brand new: it is in the C library, tested on all their vectors, and its proof is still to be done, like that of these 800 lines. For SHRINCS, the node uses the instructions of the processor when there are some.

## 5. For those who write these drafts

- **365 test spends**, in a [JSON file](https://github.com/bitcoin-2050/bitcoin-core/blob/2d8a60db1f08255ab24e9f81c14f205df49c7bd4/src/test/data/wayscript_spends.json) that does not need my code: 161 valid, 204 to refuse, each with the name of its rule. The node also gives the same answers as the 317 spends of [qr-verify](https://github.com/fboiero/qr-verify/tree/8554f388), written by somebody else.
- **What the larger curve costs**: a check takes 4 times as long as one on secp256k1 on a recent ARM processor, 5 times on an old x86-64 one. At the cost of 131 that Wayscript sets, a block full of them takes 1.5 to 1.9 times as long as today's worst block of signatures. The draft accepts a slower block: this is by how much.
- **A question about SHRINCS.** Wayscript's non-malleability goal, and the footnote that puts SHRINCS last, need SHRINCS signatures to be strongly unforgeable, while BIP 363, at the commit Wayscript cites, claims only EUF-CMA and says not to depend on unproven properties. I found no way to change a SHRINCS signature ([a million tries, one command](https://github.com/bitcoin-2050/shrincs/blob/342afdee813279421bd96f76dd28a6fe8d555790/tests/changed_signatures.c)); should the goal say that it rests on this property for keys with a SHRINCS part?
- **A question about keys.** A public key of more than 520 bytes does not fail the script if its type is unknown, or if its signature is empty. The footnotes only give reasons for large signatures. Is it intended?

Now try to break all of this. A forged signature accepted, a theorem that says less than it seems, a spend that passes and should not: that is exactly what I am looking for.

---

The tools for the branch; if one is missing, the command names it. Three minutes is on four cores of a recent ARM processor.

- Ubuntu 24.04, Debian 12, or later: `sudo apt install git cmake make g++ python3 libboost-dev libsqlite3-dev`
- Fedora: `sudo dnf install git cmake make gcc-c++ python3 boost-devel sqlite-devel`
- macOS, with Homebrew and the Xcode tools: `brew install cmake boost python`
- Windows: Visual Studio, Git and Python, then the commands that `doc/waystone.md` gives; the first build takes up to an hour

-------------------------

mounirrquiba | 2027-01-02 02:35:39 UTC | #2

A quick update on the Bitcoin Core branch.

@devdavidejesus tested it on macOS and found two gaps in the tests: spending from a second input, and the limits of `OP_PICK`.

The missing tests came right after, in a pull request: 11 new vectors and one more check.

I checked it, and it's now in the branch:

https://github.com/bitcoin-2050/bitcoin-core/pull/1

The code itself stays the same. Thanks Davi, it's a real help!

-------------------------

