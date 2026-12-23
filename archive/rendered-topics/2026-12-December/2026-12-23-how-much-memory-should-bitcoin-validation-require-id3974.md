# How much memory should Bitcoin validation require?

JeremyRubin | 2026-12-23 02:09:12 UTC | #1

How much memory and computation should a Bitcoin script be able to require per input? How much should we allow across a block?

I've been working with @Julian256 and others on compressing individual scripts to reduce the blockspace needed for things like verifying proofs on Bitcoin.[^1] I'm mostly speaking for myself here. I described one approach which is highly backwards compatible in a [preliminary post on the mailing list](https://groups.google.com/g/bitcoindev/c/hA9Jr9Ak2sk/m/1gaRjOunCgAJ). We've been iterating rapidly since then, and I have some unresolved questions.

Complex scripts often repeat the same sequence of opcodes hundreds of times. What surprised me is how well they still compress after we've used macros, loops or specialized opcodes to cut down on repetition. We've seen this with Script, Great Script Restoration (GSR) and RegScript.

Today a single [Tapscript](https://bips.dev/342/#resource-limits) can take up nearly the entire [4,000,000 WU block](https://bips.dev/141/#block-size), but Bitcoin Core's [standard transaction limit](https://github.com/bitcoin/bitcoin/blob/8ad94f37f2cf165440b048b8f535f116488e12dc/src/policy/policy.h#L38) is 400,000 WU. If we could send a 1 MB script in the witness at 10:1 compression, we'd have almost 300,000 WU left for the witness data and the rest of the transaction under that relay limit.

--------

One idea I've tried to keep memory under control is a small C decoder that keeps up to 128 KiB of decoded script in memory, plus 9 KiB of tables. For a script that executes from start to finish, the node can discard old instructions as it goes. That's attractive if we eventually want to support programs much larger than today's block size.

The tradeoff shows up if a future version of Script lets a program call an earlier block of code. To allow a single forward decoding pass during execution, I tried dividing the 128 KiB buffer into 64 slots of 2 KiB each. Once the buffer fills up, the spender specifies in the witness which slot to reuse for each new page. In our [Recursive Stwo replay](https://github.com/JeremyRubin/regscript/blob/4f816596ce20212f6476b954439878582a72c7ca/p2mr-program-compression.md#compression-measurements), the 224,222-byte verifier with plain calls needed 61 of the 64 slots at peak, counting both decompression and execution.

The catch is that every node has to reject a call to discarded code, even if it has the entire script in RAM. Scripts up to 128 KiB need no page schedule. For larger scripts, if the transaction won't fit in a block uncompressed, the author has to check that a schedule exists for every spending path they intend to use.

--------

The simpler option is to decode the whole script into a buffer and cap each decoded script at 4,000,000 bytes. Fifteen parallel checks could then need 60 MB of extra buffers.

Either way, the buffer size tells us how much decoded code a node needs to keep at once. I'd separately limit how many bytes it has to decode. For example, capping each decoded script at 16 times the serialized size of that input's witness would bound the output of one pass to 6.4 MB per standard transaction and 64 MB per block. These limits bound decompression and memory usage. We'd still need to independently bound the computational cost of executing the decompressed script.

### What limits would you pick?

Pick any question and tell me what hardware, workload or use case led you to your answer.

1. **One input.** What's the largest decoded script you'd allow for one input? `___ MB, because ___`
2. **One block.** What cap would you put on the total size of all decoded scripts in a block? `___ MB, because ___`
3. **Working memory.** For a 4 MB script, would you require a page schedule so nodes can execute it with 128 KiB of code in memory, or let nodes budget for the whole script? `128 KiB / 4 MB / other, because ___`

**For node implementers**, would you enforce the block limit directly or tie it to witness size? Would you reserve a fixed buffer per verification thread or allocate memory on demand?

**For hardware wallet developers**, how much RAM could you spare for script verification on a device you ship? Do you need to hold the script in memory, or would executing and hashing it as it streams in be sufficient for your use case?

### Addendum

Here are some [example results](https://github.com/JeremyRubin/regscript/blob/4f816596ce20212f6476b954439878582a72c7ca/studies/stark/zstd16/sizes.csv) in case anyone wants to see what motivated this. We kept the same 224,896 bytes of proof and hints for each Recursive Stwo verifier and compressed only the script with Zstd[^3]. With plain calls, the witness alone exceeded the 400,000 WU standard transaction limit before compression. Even after batching calls (a control flow optimization) cut the script size by more than half, compression saved another 101,513 bytes of witness space.

| Verifier | Script (bytes) | Compressed script (bytes) | Witness before (bytes) | Witness after (bytes) | Witness savings |
| --- | ---: | ---: | ---: | ---: | ---: |
| RegScript, plain calls | 224,222 | 17,648 | 449,131 | 242,555 | 46.0% |
| RegScript, batched calls[^2] | 107,297 | 5,786 | 332,206 | 230,693 | 30.6% |
| GSR (size projection) | 139,129 | 15,271 | 364,201 | 240,341 | 34.0% |

[^1]: Compressing a whole block might save more space, and compressing individual scripts first could leave less redundancy for a block compressor to exploit. If we discounted block weight based on compressed size, a transaction's effective feerate could depend on which other transactions the miner included. That would make block assembly harder. I also expect it would be difficult to introduce that discount via a soft fork without something like an extension block.
[^2]: The expansion limit is relative to the entire input witness, so the proof bytes themselves contribute to the allowance.
[^3] if you want to bench, zstd works well with higher encoding e.g. `zstd --ultra -20 --single-thread --no-check --zstd=wlog=17 -c program.bin | wc -c`

-------------------------

