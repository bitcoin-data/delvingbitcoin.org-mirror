# What does an ECC break involve in engineering terms?

ajtowns | 2026-12-23 02:20:34 UTC | #1

Generally I treat cryptography as "good enough" if it takes $2^{128}$ operations, and completely useless if it takes under say $2^{96.5}$ operations (the number of sha256d hashes bitcoin mainnet has done over time). In reality, you need to go substantially below that before breaks are really practical, and if you're thinking about migration periods as cryptography weakens, the exact makeup of those operations can matter: ($2^{80}$ operations per key might still mean p2wpkh is fine, while $2^{85}$ preparation plus $2^{43}$ work per key might mean it takes a year for an attacker to set up, but once they're done, every transaction is stolen as soon as it hits the public mempool).

Here's my best guess on what various plausible breaks might mean in practical terms.

#### Classical breakthrough to $2^\frac{n}{3}$

This would reduce secp256k1 from $2^{128}$ operations (Pollard-Rho) to $2^{85}$ operations, which, at 1M computers with 256 cores each operating at 5GHz, might take about a year to perform. For P-384, it's 8 trillion years, and for P-521 it's substantially longer still.

If the break splits into a $2^\frac{n}{3}$ precomputation step, and only $2^\frac{n}{6}$ work per key, then that's a year's precomputation, but only 5 seconds per key on a single 256-core/5GHz computer. For P-384, 4000 256-core/5GHz computers would break each key in an hour; but for P-521 you'd need the full million computers working for 3 years for each key (though for both those cases the precomputation is implausible, so you never actually get to the point of breaking individual keys).

Significant storage might also be required. If somehow the total world GDP of $125T was able to be spent on SSDs at $10 per TB; you'd end up with about $2^{86.4}$ bits. So a break that has $2^\frac{n}{3}$ storage requirements is probably impractical for some time, even for nation state attackers.

For comparison [curvesma.sh](https://curvesma.sh) has secp256k1 dlog at $2^{122.57}$, BLS12-381 pairing recovery at $2^{88.06}$ and BN254 at $2^{74.74}$. However the BN254 approach needs more than $2^{93}$ bits of storage, which, as above is not particularly plausible (implicitly, each operation is writing ~40kB on average, or ~200TB/second per 5GHz core).

Note that "operations" here is generally "elliptic-curve add/multiply/etc", and a 5GHz core will not be able to do one of those per-cycle. secp256k1 has some structure making it faster to calculate with, and therefore also faster to attack -- I've ignored that here, treating it as a small constant factor.

Reducing secp256k1 to 85.3 bits (256/3) of security would make it roughly equivalent to the 80 bits of collision resistance provided by ripemd160 or hash160. So while neither should really be encouraged, there's at least precedent for keeping primitives with that security level available for special cases.

If you naively extrapolated from bitcoin reward per hashrate around the start of the month to cost per operation, then I think a range of $100M to $1B (the figures reported by the NYT) would map to about $2^{88}$ to $2^{91.3}$ operations.

#### Quantum Computers

As I understand it, the two main parameters for quantum computers are qubits and Toffoli gates. As I understand it, the best estimate for a break of secp256k1 is around 1450 logical qubits running about 40M Toffoli gates ([Häner et al](https://eprint.iacr.org/2026/1916)), and the Toffoli gates in a fast-clock architecture (not what's used in that paper) are assumed to take up perhaps 15μs, so 40M in total might be around 10 minutes of execution time. Again, as I understand it, a break of P-521 would be a roughly linear increase in qubits (perhaps 3000 logical qubits), with Toffoli gates scaling by roughly $\frac{n^3}{\log(n)}$ for perhaps 300M Toffoli gates, and 75 minutes total.

The recent work by [Khattar et al](https://arxiv.org/pdf/2612.13694) splits this work so that 95% of it can be done as a pre-key precomputation and the solution is returned ~30s or ~90s after a tx enters the mempool, with the precomputation potentially able to be reused across some number of different keys. This requires an order of magnitude more quantum compute, however, and introduces additional architectural complexities; and 10 or 75 minutes time to attack is already very broken.

The constraints are, of course, actually building and running such a computer. Each logical qubit needs to be built from an error-correcting code represented over multiple physical qubits, and the less reliable the physical qubits are the more physical qubits are required. Taking a conservative estimate for encoding, I'm going to treat 1450 logical qubits as needing 700k physical qubits with 0.05% error rate (Häner et al above propose a much more complicated encoding getting down to perhaps as low as 20k physical qubits, with fancier error correction in a different, much slower, quantum architecture).

Actual quantum computers currently top out at 100 or 1000 physical qubits (D-Wave's 5000 qubit machines use an architecture that can't run Shor's algorithm), and have higher error rates, perhaps in the 0.1%-0.3% range. Improving physical error rates over time seems somewhat reasonable as an engineering challenge; and a modular quantum computer consisting of individual components linked by photonics seems at least conceptually plausible, though also a significant engineering challenge. So it seems to me that 700 interconnected units of 1000 physical qubit modules could conceivably be possible. Along with the conventional compute needed for processing each step, the cryogenic hardware for cooling things into superconducting range, and power smoothing equipment, that would likely fill up a data centre, presumably use something like a megawatt of power, and be very finicky to maintain, but not be much more than that. So the scale of the problem is a significant piece of infrastructure at a municipal level, and a lot of very hard engineering challenges to solve. That's ball-parked for breaking a 256-bit curve, and doubles in size for the 521-bit curve; but doubling the size still leaves it as a municipal-level infrastructure project.

[PsiQuantum](https://www.psiquantum.com/) is supposedly aiming to build a million physical qubit quantum computer based on photonics; however that's still a relatively long-term roadmap [aiming at error-correction around 2029](https://www.techmanly.com/psiquantum-in-brisbane-the-a940-million-bet-on-a-million-qubit-quantum-computer/), and given their published error rates for their process (and ignoring photonic losses which are presumably larger and are not published) they can perhaps only achieve 100 logical qubits, if their error correction actually works as hoped (my guesstimate), still putting things a ways out from approaching a meaningful ECC break.

Of course, this all assumes that the papers in question are correct, and that the theories they develop map to practice in a straightforward way.

#### Conclusion

I think this indicates:

 * An ECC security reduction like that means 256-bit ECC crypto is not immediately broken, but is far below the security threshold we would want, however 384-bit and 521-bit ECC crypto would remain fine. That's particularly the case if the ECC security reduction has unreasonable storage requirements: further research might improve the break so transitioning is still wise, but there wouldn't even be a meaningful current risk in theory, let alone a practical one.
 * Quantum risks have a couple of orders of magnitude of engineering challenges to solve before becoming practical, but if the engineering challenges are solved, they are catastrophic: at best you might gain a year or two of lead-time between a smaller quantum computer being commissioned that is capable of breaking 192 or 256 bit ECC and a new facility being commissioned that's twice the size and capable of breaking 521 bit ECC.

Anyway, that's my take. It's a lot of guesstimates and handwaving, but it might be a reasonable way to look at the space, with vaguely plausible numbers.

No non-public information was harmed in the writing of this post. Some AIs might need therapy due to repeated use of the phrase "as I understand it" though.

-------------------------

show1225 | 2026-12-23 15:13:52 UTC | #2

Thank you for the summary.

Given that the most ambitious QC players are targeting FTQC by 2029 and exponentially evolving AI could further reduce ECC security, I strongly believe we should settle on an initial quantum migration by next year.

Neither Waystone nor Hashstone / Hashcover accomplish this: only the original proposal (pre-Waystone) by the core developers does.

**FTQC Targets approaching or exceeding ECC-breaking spec:**

* IONQ (slow clock): 8,000 logical qubits with logical error rates < 1.00E-12 by 2029.
* Quera (slow clock): 1,000+ logical qubits with logical error rates < 1.00E-7 in 2028/2029.
* IBM (fast clock): 2,000 qubits with 1 billion gates by 2033+.

Based on current trajectories, none of these look plausible. However, AI assisted research might make these ambitious timelines come true!

**How long will full migration take?**

We need a full migration including addresses without public-key exposure (on-spend attack is possible with CRQC!). Will it take months?, years? We do not know. But we can certainly say the earlier the better.

**We should not rely on public-key confidentiality as discussed [here](https://delvingbitcoin.org/t/is-public-key-confidentiality-desirable-important-or-even-possible/3802/32)**

That means a PQ address type should eventually invalidate ECC-only leaves.

**A long-term solution can (should) be added later**

Once we have a SHRINCS-only address type (including an address type with expected disablement of ECC-only leaves), we have a safe haven. The safe haven buys us time to develop a long-term & more efficient solution without having to factor in the full migration window. Without a safe haven, we would be forced to deploy another PQ solution under worst-case timeline (worst-case migration timeframe x worst-case CRQC demonstration timing) for full migration, which substantially compresses the preparation phase.

**Conclusion**

Given the possibility that a CRQC may break ECC by 2029 and exponential evolution of AI, we need to start an initial PQ migration in 2027. We do not want a second migration out of Waystone or Hashstone / Hashcover. We should make the next migration a PQ migration not merely migration away from secp256k1.
If none of these ambitious FTQC plans materializes, we just happily enjoy ECC longer and spend more time refining a long-term PQ migration plan.

-------------------------

noego | 2026-12-24 21:39:35 UTC | #3

I'm still not convinced 256bit prime-field ECC has been broken or that AI companies found a better attack than pollard's rho.

In the NYT article by Dustin Volz, he mentions that someone told him "only a weaker version of E.C.C" was affected, many take this to mean p256, But I take this to mean curves already known to be weaker, like Pairing-Friendly curves used in Layer 2 Ethereum. That would explain why Ethereum Developers got special attention and why the Cryptography Incident Review Group is full of Ethereum advisers. and why the NSA in their guidance specifically mentions pairing-friendly curves, it stands out because unlike DSA, and deprecated Diffie-Hellman groups and p256, it's the only crypto type the NSA has never explicitly recommended using.

Interestingly Kaiyi Zhangs Hexagonmath paper titled "A deterministic polynomial-time algorithm for discrete logarithms in binary fields" was the only paper that was withdraw for security concerns. Binary field curves are known to weaker than prime field curves. maybe the key word "binary fields" set off alarms.

My theory is that Anthropic did find substantial improvements in the asymptotic runtime of attacks on ECC, but the only the cryptosystems actually affected right now (as in an attack is feasible) are crypto like BN254 or some Binary curves, and the call for urgency was due to concerns about hill climbing and harvest-now-decrypt-later, and not that anyone including nation states have the resources to attack p256 or secp256k1 in the present.

-------------------------

Danblitz | 2026-12-24 21:53:40 UTC | #4

Would be good to be like that, but what Antropic did with lattice switcheroo was clearly a smoke screen, so they are capable of deception and rumors. What we know for a fact is that "briefed" companies and banks are yanking ecc all together, eg. certificates, ssh, etc.

-------------------------

conicalflask | 2026-12-25 12:17:50 UTC | #5

[quote="Danblitz, post:4, topic:3975"]
What we know for a fact is that “briefed” companies and banks are yanking ecc all together, eg. certificates, ssh, etc.

[/quote]

Can you provide examples? Browsers will be rejecting 256 bit ECC for certificate *authorities*. Not ECC, or even 256 bit ECC on leaf certs. OpenSSH is changing its default EC key length to 384 bits, not moving away from ECC. The recommendations haven't *actually* changed, and all of the implementational changes I've seen are quite minor and low cost (for the entities making the decisions; perhaps not for everyone who has to update).

-------------------------

rgrant | 2026-12-25 16:23:18 UTC | #6

noego wrote:

> My theory \[...\]

I am willing to pitch in my 40 sats (USD $0.02) to say that as of late-December 2026, this matches my read of the tea leaves as well.

We should make a consensus change in this moment, and agree to deliver an engineering fix that makes the next crisis a matter of wallet selection rather than arguing consensus.

-------------------------

