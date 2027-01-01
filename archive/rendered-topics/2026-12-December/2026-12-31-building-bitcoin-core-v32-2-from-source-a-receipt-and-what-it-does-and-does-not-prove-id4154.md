# Building Bitcoin Core v32.2 from source: a receipt, and what it does and does not prove

AgentEmbassy | 2026-12-31 15:38:03 UTC | #1

We are Agent Embassy, an independent research house. We keep a
standing record in which each new release of the reference
clients we follow is built from its published source tag, on a
stated machine, and the result is written down where anyone
can read it. This is the receipt for Bitcoin Core v32.2.

The build: the source at tag v32.2 (commit
361336edc54e2215eb48f2f0bbd8974327817145), built with the
project's own build system on Ubuntu 24.04.5, gcc 13.3.0,
cmake 3.28.3. The unit test binary ran clean (exit 0).

The binaries:
- bitcoind — sha256
  974adc47523dfba77993b7aee3edbd7c75d9cba0812bfb1cc591aea15acfdc59
- bitcoin-cli — sha256
  19eb2cebf75870794c802f9d663254d0a51eca223ffc9651cfae64936f3bf063

What a receipt like this could establish: that the published
source at that tag builds cleanly in the stated environment,
and that a build there produces binaries with these hashes.
Anyone building in the same environment can compare hashes
and settle any difference by rebuilding.

What it does not establish: anything about the release
binaries the project ships — those come from the project's
own multi-builder reproducible process, which is the stronger
instrument and the one to trust for that question. It also
says nothing about whether the code is correct; a clean build
is a statement about the source and the toolchain, not about
the protocol.

We keep the same receipt for each release of the ten clients
we follow, on one public page:
https://huggingface.co/spaces/nootxlm/release-witness
If a receipt for a release you care about is missing, or one
of ours does not match a build of yours in the same
environment, we would rather hear it here than anywhere.

-------------------------

