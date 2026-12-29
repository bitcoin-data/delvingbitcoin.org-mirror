# RegScript: A formally verified, register-based Bitcoin Script upgrade for post-quantum signatures

JeremyRubin | 2026-12-28 00:50:40 UTC | #1


Hi everyone,

I've been plugging away on RegScript, and I'm excited to share an alpha of it here.

https://jeremyrubin.github.io/regscript/index.html

I had a few central motivations behind RegScript:

- **Cryptographic agility.** Can we agree on a set of primitives that would allow wallet engineers to implement and standardize new signature schemes without requiring a consensus upgrade for each one?
- **Scaling.** Especially if signatures might be taking up much more block space, we ought to help make Bitcoin scale better at the same time, and a better Scripting system is an important ingredient. I've drawn a lot of inspiration from Great Script Restoration (GSR), Simplicity, and others.
- **Ease of review.** It needs to pass review for inclusion in Bitcoin consensus. As much as I am inspired by Simplicity, I think its programming model presents a fairly steep learning curve for prospective reviewers. With GSR, I worry about adding complexity to an already fairly complex Bitcoin Script interpreter and reasoning about worst-case resource consumption.

    My hope is that anyone reasonably comfortable with C can sit down with the RegScript interpreter and convince themselves of how it works and what its resource requirements are, and grow comfortable that this could be in Bitcoin.

A key success metric for me was to support the recently discussed hash-based post-quantum signatures efficiently.

A complete verifier for **SHRINCS (BXMSS-8) fits in 193 bytes of RegScript**, with a 660-byte signature and an 891-byte total witness. The stateless fallback fits in 197 bytes of RegScript, with a 5,777-byte signature and a 6,012-byte total witness. In theory these can get a bit smaller if we break perfect SHRINCS compatibility.

Try them in the playground: [Stateful](https://jeremyrubin.github.io/regscript/playground.html?example=shrincs-stateful) · [Stateless](https://jeremyrubin.github.io/regscript/playground.html?example=shrincs-stateless)

## Programming model

I like to think of RegScript as a little microcontroller for Bitcoin. You have a fixed amount of working memory, a set of registers to store the data you're working on, and a set of opcodes to program with.

RegScript takes a register-based approach to computation. Instructions explicitly name their inputs and destinations, which I think makes writing and reviewing scripts relatively straightforward, especially compared to calculating stack positions and using `OP_ROLL`.

For example, here's a simple hashlock.

```text
MAIN {
  READ r0 7;
  HASH r1 32 r0;
  VERIFY_EQUAL r1 0x6b88c087247aa2f07ee1c5956b8e1a9f4c7f892a70e324f1bb3d161e05ca107b;
}
```

[Run this example](https://jeremyrubin.github.io/regscript/playground.html?example=hashlock).

Resources are tightly controlled.

- 15 registers holding up to 520 bytes each.
- A 520,000-byte memory budget for declared storage.
  - Up to 64 memory regions with native support for arrays, stacks and queues.
- Loops with statically bounded iteration counts and reusable routines.
- A compute budget shared across a transaction's RegScript inputs, with a block-wide limit.

Programs can declare their memory layout up front. For example, the SLH-DSA verifier declares just 35 slots of 16 bytes each. 

The current proposal introduces RegScript as a new P2MR leaf version.

## Formal verification

One of Simplicity's strongest traits is its formal model and verifiability of programs. I've also taken that as a priority for RegScript.

RegScript has an executable specification in Lean 4 and a separate implementation that generates a C11 bytecode interpreter. You can build, link, and even review the interpreter without any Lean dependency. It's clean and simple C code, with the proof infrastructure grown around it (I built the generator to be able to exactly re-output the existing C code).

There are several layers of formal verification. Under the documented assumptions, Lean proves that the C source model agrees with the specification on acceptance and resource accounting. A separate proof establishes those same results for a particular compiled RISC-V binary using the Sail processor model. I'm working on carrying those proofs to x86 and ARM. There are also proofs covering specific memory safety properties. For example, Lean proves that a `BWRITE` targeting a live entry stays within its declared memory region, even when the queue wraps around.

What I'm particularly excited about is that I can specify what I want my script to do independently of RegScript itself, then prove that my script implements that specification. Suppose we subsequently discover a bug or inconsistency in RegScript's implemented semantics. Such a bug could look something like "pushing to a full queue doesn't fail the script as per the BIP Specification. Instead, it silently drops data". Provided the proof's assumptions hold, I already know that the bug couldn't have caused my script to violate the particular properties I proved for that version of RegScript. Either my script is tolerant of the buggy behavior, or it doesn't hit it, provably. I can even carry those guarantees through to the machine instructions of the verified RISC-V binary.

You can prove Miniscript-style properties around satisfiability, non-malleability, and resource consumption. Today, these proofs need to be written for each program, either by hand or with assistance from an LLM. Either way, Lean checks them.

I've written up an example following a timelocked hashlock through the entire process.

- [How Lean checks the RegScript binary](https://jeremyrubin.github.io/regscript/posts/checking-the-regscript-binary.html)
- [Lean specification and proofs](https://github.com/JeremyRubin/regscript/tree/main/lean)
- [C interpreter](https://github.com/JeremyRubin/regscript/tree/main/interpreter)

## Open design questions

There are still some open design questions for RegScript. In particular, I'd love feedback on the following.

- **Memory.** What's the right amount of working memory to allow? How should we weigh expressivity against the requirements of resource-constrained validators?
- **Compression.** Should we support compressed programs? I've developed a [separate proposal for P2MR program compression](https://jeremyrubin.github.io/regscript/guide/text/p2mr-program-compression.html).
- **Decoding.** Should validators be able to assume that an entire decoded program fits in memory? Is supporting bounded-memory streaming execution worth the additional complexity? 
- **Instruction set.** Which operations deserve dedicated opcodes? Which would be better expressed in RegScript itself? When are savings worth it? I made an effort to err on the side of simpler, although there were some operations (e.g. CHAIN, PATH, REDUCE) that work really nicely in practice and felt worth it.

Efficient support for arbitrary higher-order programming or introspection hasn't been a design goal. I've primarily focused on what I think Bitcoin will need from a scripting language over the coming years, particularly with respect to post-quantum cryptography. RegScript _does_ work for this, but I haven't explicitly added support for e.g. [OP_TX](https://jeremyrubin.github.io/regscript/guide/text/web/editor/introspection.html) or [Simplicity's disconnect](https://jeremyrubin.github.io/regscript/posts/regscript-vs-simplicity.html).

I'm releasing RegScript now because I think it's time to seriously consider whether this is the direction we want to take Bitcoin.

My current priorities are to extend the proofs, evaluate feedback, audit the interpreter line-by-line, and clean up the documentation and rewrite anything confusing.

Looking forward to your feedback and review!

-------------------------

moonsettler | 2026-12-28 01:04:05 UTC | #2

[quote="JeremyRubin, post:1, topic:4052"]
I’m releasing RegScript now because I think it’s time to seriously consider whether this is the direction we want to take Bitcoin.
[/quote]

Only speaking for myself ofc, but HELL YEAH!

Bitcoin already should have restored script for years now and for an attempt at a comprehensive rework, it would be about time.

-------------------------

JackH | 2026-12-28 16:06:56 UTC | #3

I new script language in a leaf sounds great, but, how does it deal with a large amount of new signature schemes? Wont this become a crowded space of rolling your own signature scheme and eventually having a number of competing UTXO's "living in different" curves. The issue only grows and we could potentially end up with competing leaf's of competing curves, or does the new script language take this into account?

-------------------------

