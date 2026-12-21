# UR3: repair frames for animated QR codes, for post-quantum PSBTs

onedigitmoney | 2026-12-21 01:43:42 UTC | #1

Post-quantum signatures run from a few hundred bytes to about 8 KB each, so a signed multi-input PSBT can reach tens of kilobytes: hundreds to thousands of QR frames at the 30 to 140 bytes per frame that small signing devices use. Animated QR provides a narrow one-way channel the user can watch, with no device software stack in between. It deserves to be preserved for air-gapped signing.

Today's animated formats have two problems. They aren't as efficient as they could be, and they make every missed frame expensive. A loop must wait for each missed part to come around again, up to a full pass. A fountain code helps, but its decoder needs more than N parts. Four of the seven phone and desktop wallets I checked don't run a fountain at all; they repeat a fixed list of parts.

I've drafted UR3, a proposed version 3 of BCR-2020-005, with an implementation guide in the style of the Multipart UR guide. I shared the draft with Blockchain Commons first; they are fine with the working name. It is not adopted by Blockchain Commons.

## Design

After the N data parts, the sender shows Reed–Solomon repair parts (a systematic Cauchy code over GF(2^16)) across frames. Any N distinct parts rebuild the message, every time, wherever the reader starts.

Multipart frames are written in Base32 with a 5-byte header and a CRC-32 per part. A version 10-L QR code carries 230 bytes of message where UR2 carries 167. Single-part URs keep Bytewords.

Senders use UR3 only with receivers known to read it. The version 2 decoders I ran (foundation-ur-py, SeedSigner's, and `@ngraveio/bc-ur`) reject every UR3 part, and BlueWallet abandons a scan in progress on that error, so a blind UR3 stream could break a scan.

**Measured.** A phone sending to a laptop (jsQR, 1280 × 720), 42 parts of 120 bytes for every format, best time at each format's best display period:

| Format | 30 fps camera | 15 fps camera |
|---|---:|---:|
| UR3 | 2.51 s | 4.24 s |
| UR2 fountain | 4.16 s | 6.04 s |
| BBQr | 4.06 s | 5.59 s |
| UR2 loop | 5.74 s | 12.42 s |

At each format's best speed, UR3 was 1.3 to 2.9 times as fast as UR2, BBQr, or a loop. That is one phone, one laptop, and one reader. For a 20 KB PSBT, where UR3 also needs fewer parts, a simulation fitted to these runs gives 1.7 to 2.9 times.

Showing frames too fast can degrade transfer speed. If the frame changes while the camera is capturing, the picture holds two codes and reads nothing. Every format, including UR3, has a best display period (50 to 100 ms in these runs). UR3's best is the fastest. Showing frames too fast slows UR3 least; dropped frames cost only that number of frames, where a loop waits for each of them to come around again.

![Measured seconds to receive 42 parts against display period, for UR3, the UR2 fountain, BBQr, and a UR2 loop, on 30 and 15 fps cameras|690x388](upload://kPGqq9UE3FffDiq4TIiK5O30QgN.png)
*Measured runs (dots) and the fitted simulation (lines). Each format has a best display period, and UR3's is fastest and lowest.*

**Cost.** A repair part combines every fragment: for 20 to 70 KB messages, about 1.7 to 6.6 ms per part on a 120 MHz Cortex-M4 with full multiplication tables, 4 to 23 ms with small ones. The final solve for 20 KB with 30% missed takes 0.2 to 0.9 s on the M4 and under 2 ms on a desktop. The device figures are emulator estimates, not hardware measurements.

Try it with a phone and a laptop: https://sjreeves.github.io/ur3-animated-qr/

Spec, guide, reference code (Python standard library only), test vectors, simulations, timing, and compatibility runs: https://github.com/sjreeves/ur3-animated-qr

## Feedback wanted

1. Runs on real signing devices and cameras, especially small screens and slow readers. The demo sends and receives UR3, the UR2 fountain, a UR2 loop, and BBQr, and copies each run's results as CSV.
2. Can your display be operated at 50-75 ms and keep up with the processing? This is the sweet spot for UR3 at 15-30 fps acquisition. 
3. Can the UI be designed to adjust the frame speed (both display and acquisition) to achieve optimal transfer speed?
4. Do you see any holes or liabilities in the design?
5. Would you implement it?

X: [@onedigitmoney](https://x.com/onedigitmoney)

-------------------------

