# Could someone run a paired SHRINCS benchmark on a Jade Plus?

bruce-104 | 2026-12-15 13:06:52 UTC | #1

I’ve been testing two small implementation changes after reading [Blockstream’s hardware-wallet benchmarks](https://blog.blockstream.com/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets). I’d like to see whether the results carry over from a desktop to a Jade Plus development unit.

| Experiment | What I measured so far |
|----|----|
| BXMSS packed digest selection | Cross-compiling for ESP32-S3 reduced the signing function’s stack frame from 336 to 224 bytes, with no change to persistent storage. This is a compiler measurement, not device timing. |
| UXMSS checkpoint retention | At depth 255, retaining checkpoints across eight consecutive requests cut paired desktop time by 19.2%. It used 304 extra bytes of RAM and no additional persistent storage. All 28,032 timed signatures matched the Jade reference. |

Does anyone with a Jade Plus development unit have time to run the baseline and candidate on the same device?

I’d start with the BXMSS change on its own, then compare UXMSS with checkpoint retention on and off. Matching the SHA settings, core count and counters would help. Signing time, cache advancement and the first signature after a restart are the measurements I’d most like to see.

If someone’s interested, I can share a small test-only harness.

Thanks,

Bruce

-------------------------

nicholaslewis | 2026-12-27 21:54:45 UTC | #2

Keeping the baseline and candidate on one Jade Plus unit is what would matter for me, since the cross-compiled stack frame numbers only tell us about code size, not real signing cost. I’m weighing a hardware wallet for personal use and came across [Trezor Safe 3 Solar Gold Review: Crypto Hardware Wallet with Secure Element](https://ratethepick.com/product/trezor-safe-3-crypto-hardware-wallet-solar-gold), but your benchmark is about timing discipline, not features. For the UXMSS comparison, will you reset the device between the checkpoint-on and checkpoint-off runs so the first signature after restart is measured the same way each time?

-------------------------

