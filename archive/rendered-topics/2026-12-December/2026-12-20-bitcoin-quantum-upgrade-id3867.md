# Bitcoin quantum upgrade

Michael18 | 2026-12-20 23:26:40 UTC | #1


---

**Stricter key type restrictions for P2MR**

I’d like to propose a more constrained set of allowed public key types in P2MR (BIP-360) leaves than currently defined in Waystone or Hashstone.

### Proposed allowed key types:

* `secp256k1 + secp521r1`
* `secp256k1 + secp521r1 + SHRINCS`
* `SHRINCS` (standalone)
* `SHRINCS + secp256k1`
* `SHRINCS + secp521r1`

### Explicitly disallowed:

* Standalone `secp256k1`
* Standalone `secp521r1` (P-521)

### Rationale

**1. Standalone secp256k1**
The primary motivation for a new output type is to reduce systemic reliance on 256-bit ECC. Allowing bare `secp256k1` keys inside P2MR reintroduces the same security assumption we are trying to move away from, while also weakening the signaling value of the `bc1z` address prefix.

**2. Standalone secp521r1**
I consider bare P-521 particularly problematic for two reasons:

* **Classical security concentration risk**: If a weakness (or worse, a structured vulnerability) is later found in secp521r1, a large fraction of users who chose it for lower fees and simpler implementation would be exposed. Unlike secp256k1, P-521 has a shorter history of adversarial scrutiny in the Bitcoin context.
* **Limited value against quantum adversaries**: secp521r1 remains fully vulnerable to Shor’s algorithm. The additional classical security margin it provides does not translate into meaningful post-quantum protection. In a quantum break of ECC, both secp256k1 and secp521r1 fall.

**3. Retaining secp256k1 + secp521r1**
While this combination is still not post-quantum, it provides additive classical security (both curves must be broken). It is also significantly more practical in terms of signature size, verification cost, and existing hardware support than any SHRINCS-containing option. This makes it a reasonable transitional choice.

**4. SHRINCS options**
Standalone SHRINCS and the two hybrid variants (`SHRINCS + secp256k1` and `SHRINCS + secp521r1`) should remain available. SHRINCS is currently the only scheme whose security reduces cleanly to the properties of SHA-256, making it the strongest long-term option under both classical and quantum threat models.

### Design goal

The intent is to prevent two failure modes:

1. Indefinite continuation of pure secp256k1 usage inside the new output type.
2. Large-scale migration to pure P-521 driven primarily by fee and implementation convenience.

This set of allowed types is stricter than Waystone (by removing bare P-521) and substantially stricter than Hashstone. I believe it offers a better trade-off between near-term usability and long-term cryptographic resilience.

Feedback welcome.

---

-------------------------

AdamISZ | 2026-12-21 12:56:58 UTC | #2

Even better: keep going!

In Hashstone we have the set of all subsets (minus the null set), so $2^3 -1=7$.

But we can have the set of all *sets* of subsets, generalizing your proposal, giving us $2^{2^3-1}-1=127$ possibilities.

But many of those possibilities aren't logical, security wise. It wouldn't be logical to allow P-521 alone but not allow it in combination. The property you want is apparently called "upward closed", i.e. if you allow A you also allow A combined with B (but not necessarily the reverse!). Then apparently we get what are called the Dedekind numbers: 2, 3, 6, 20, 128... ; except two options make little sense: allow (no schemes used), which is trivially insecure, or (allow no schemes) which is trivially unspendable. So think of it more like 0, 1, 4, 18, ... for 0 signing schemes, 1 signing scheme, etc etc. So if we have 3 signing schemes we can have 18 leaves.

Unfortunately if we discover there are 9 plausible signing schemes (and - there are quite a lot of post-quantum candidates!), the number of policies is so astronomical mathematicians have only just barely found a way to compute it :slight_smile: It's around $10^{41}$ apparently.

So with this 'ultra-mega-Waystone' where you have different policies for controlling what is allowed in (1 address type or something like that), you can't even fit it in .. well, anything, you can't compute it. Whereas the hashstone approach you have $2^9-1$ or 500ish leaves.

Interesting.

-------------------------

Michael18 | 2026-12-21 14:16:57 UTC | #3

Thanks, this is an interesting framing.

I’m not trying to define a general policy framework for an arbitrary number of future signature schemes. My suggestion is more narrowly scoped to the current three schemes under discussion (secp256k1, secp521r1, and SHRINCS).

The specific concern is about \*\*risk concentration\*\* on a single elliptic curve inside the new output type:

\- Bare secp256k1 reintroduces the exact assumption the new address type is meant to reduce reliance on.

\- Bare secp521r1 creates a new single-curve dependency. Given that P-521 is still fully broken by Shor’s algorithm and has received less long-term adversarial scrutiny in the Bitcoin context than secp256k1, I think it is reasonable to discourage it as a standalone option.

Requiring at least one additional scheme (either the other curve or SHRINCS) when using elliptic curves is a simple heuristic to avoid that concentration, while still keeping pure SHRINCS available as the conservative post-quantum choice.

I agree that once the number of plausible schemes grows large, carefully enumerating allowed combinations becomes impractical, and the “provide the primitives, let wallets decide” approach scales better. But with only three schemes on the table right now, I think it is still reasonable to discuss whether certain high-risk singletons should be excluded from the consensus-allowed set.

-------------------------

AdamISZ | 2026-12-21 14:46:53 UTC | #4

[quote="Michael18, post:3, topic:3867"]
I think it is still reasonable to discuss whether certain high-risk singletons should be excluded from the consensus-allowed set.
[/quote]

I think that, here, "they can be excluded by not using them, instead of by a consensus rule" should be considered the right answer. It's easier, more elegant, less disruptive. I think trying to force people into what to use is a false trail (I guess you figured that out already :) ) --- not as an absolute principle, but in this special case (which we never had before in Bitcoin) where we're creating a new output type because of what we *don't* know: we don't know what is and isn't safe.

[quote="Michael18, post:3, topic:3867"]
\- Bare secp256k1 reintroduces the exact assumption the new address type is meant to reduce reliance on.
[/quote]

No, it doesn't. The output's security is not dependent on 256. Its security can be *reduced* to that for a user that chooses to do so, for *one specific spend*. This distinction is not just academic, it's *massively* practical, because even if I've used 256 in the past my future spend is not bound to use it.

-------------------------

Michael18 | 2026-12-21 16:04:56 UTC | #5

Thanks for the replies.

On the first point: I agree that Bitcoin generally prefers minimal consensus rules. My concern is more about the incentives created by the new output type. If the cheapest options are single-curve (especially pure P-521), many wallets and users will default to them.

On the second point: You’re right that a P2MR output is not inherently dependent on secp256k1. However, if a large share of \`bc1z\` outputs end up with only a bare secp256k1 or bare P-521 leaf, the systemic reliance on a single elliptic curve remains in practice.

Between the two current proposals, I actually prefer Hashstone over Waystone.  

Waystone bans pure secp256k1 but still allows pure P-521. In my view, pure P-521 is the more problematic singleton: it is still fully broken by quantum attacks, has received less long-term scrutiny in the Bitcoin context, and could attract users simply because it is cheaper than hybrids or SHRINCS.  

If we are not going to restrict both single-curve options, I find the fully permissive approach of Hashstone more consistent than banning only secp256k1 while leaving pure P-521 available.

-------------------------

Danblitz | 2026-12-21 20:11:03 UTC | #6

[quote="Michael18, post:5, topic:3867"]
secp256k1

[/quote]

That is weak to AI, that's why we are here, did you forgot? In best case scenario it has 85 bits, but could be worse with precomputation tables, p521 is safe from AI and better for quantum since you need twice the qbits. And don't say that you demand proof, bitcoiners have no standing to demand anything and must operate in the same low information environment as everyone else. With so much at stake you have to assume the worst. Everyone is moving of secp256k1, bitcoin should be the only stupid child still on 256?

-------------------------

Michael18 | 2026-12-22 00:49:51 UTC | #7

I understand the concern about potential weaknesses in smaller curves and the desire to move to larger parameters.

A few clarifications on my position:

\- I am not claiming that secp256k1 is proven broken. My point is narrower: when designing a new output type, I am cautious about simply replacing one elliptic curve singleton (secp256k1) with another (secp521r1).

\- secp521r1 does provide a larger classical security margin and would require more qubits under Shor’s algorithm. However, it remains fully vulnerable to a sufficiently large quantum computer, just like secp256k1. The difference is quantitative, not qualitative.

That said, I think the better approach is to let wallet providers and users choose their own spending paths, while making sure the risks of each option are clearly communicated.

If one day secp256k1 is shown to be broken, confidence in other elliptic curves (including P-521) will likely be affected as well. Given that uncertainty, I prefer leaving the choice to users and wallets rather than encoding strong restrictions at the consensus level. The important part is education about the trade-offs of each spending path, not forcing a particular combination.

-------------------------

Danblitz | 2026-12-22 18:54:42 UTC | #8

[quote="Michael18, post:7, topic:3867"]
If one day secp256k1 is shown to be broken, confidence in other elliptic curves (including P-521) will likely be affected as well. Given that uncertainty, I prefer leaving the choice to users and wallets rather than encoding strong restrictions at the consensus level. The important part is education about the trade-offs of each spending path, not forcing a particular combination.

[/quote]

This is a classic developer cop-out, throw the responsibility on the user. Most users have no idea with an encryption key pair is, they just use a wallet, and when secp256k1 is broken not if, a lot of coins will be left vulnerable, same how it was with gold card. Do you think they will be able to migrate in time? 

Btc gets a lot of pass press already and is seen as insecure due to stupid stuff like gold card, let's not forget bitcoiners pushed to cold wallets, the whole obsession with "not your coins not your coins", and the community always washes their hands of any responsibility. 

The quantum points matter, because adding qubits is not simple, is not linear as with normal CPUs, the bigger curve could buy years, when they tried to factor 21 they reduced the number of qbits due to the errors.

-------------------------

cykros | 2026-12-23 13:51:55 UTC | #9

[quote="Michael18, post:1, topic:3867"]
The primary motivation for a new output type is to reduce systemic reliance on 256-bit ECC.

[/quote]

You can reduce systemic reliance by removing it as a single point of failure without removing it entirely. Removing the cryptography system that has not been shown in any way to be broken and which has secured trillions of dollars in transactional and savings value over 18 years to replace it solely with novel cryptographic schemes on mere rumor seems reckless.

The inclusion of it as an additional factor does alleviate this, however, the fact remains that there has yet been not a shred of evidence that anything is broken. Thus, creating a new scheme that only includes significantly larger signatures can only be expected to be met with a lot less adoption than many seem to be hoping for, and also leaves users having to choose between giving up their existing cost structure and functionality, or having a single point of failure. And that is a decision there is no good reason to force on anyone.

Hard nack on anything new address type that doesn't maintain secp256k1 as a standalone signing path in lieu of any evidence of a break. Users can make their own decisions about their wallet; we're not the banking system doing things to protect people from themselves.

That said, users who wish to have p2mr addresses that do not include the k1 spend path should be free to do so as well. Which is exactly where hashstone leaves us.

The one place I can find agreement a bit is that P-521 on its own does feel problematic in its novelty. I personally wouldn't touch it myself. I'm not quite prepared to tell anyone else they can't though. They can use a private key of "4", so if they'd like to put their money on the line for testing it for the future they're more than welcome to do so.

-------------------------

Michael18 | 2026-12-23 14:23:26 UTC | #10

Thanks for the response.

I’ve updated my view and I’m now in favor of the Hashstone proposal.

Between the two main approaches, I prefer keeping standalone secp256k1 available rather than allowing pure P-521 while banning pure secp256k1. I explained this in my previous posts: I am more concerned about pure P-521 becoming a new single-curve default than about keeping secp256k1 as an option.

I agree with the broader point that we should not force users off a scheme that has secured a very large amount of value for many years without concrete evidence of a break. Leaving the choice to users and wallets, while allowing stronger combinations for those who want them, seems like the more consistent approach. Hashstone does exactly that.

-------------------------

Danblitz | 2026-12-23 17:23:44 UTC | #11

[quote="Michael18, post:10, topic:3867"]
I agree with the broader point that we should not force users off a scheme that has secured a very large amount of value for many years without concrete evidence of a break. Leaving the choice to users and wallets, while allowing stronger combinations for those who want them, seems like the more consistent approach. Hashstone does exactly that.

[/quote]

Shipping an unsecure primitive in some countries would put you in jail for gross negligence, most people would assume the new output is secure, otherwise why bother having it.

What matters is how secure is secp256k1, do you think NSA and all those companies are just trying to scam bitcoiners? That is all an act? We have companies like Apple taking it serious from whom btc is just a joke. Everyone is taking it very serious except bitcoiners.

-------------------------

cykros | 2026-12-26 21:54:56 UTC | #12

I think the frontier AI companies are trying to seem like their models are a danger in as many ways as they can so they can draw regulation so as to get themselves a moat if not outright nationalization.

That's not to say we shouldn't do anything -- any single signing system is one math zero day away from breaking, and p2mr solves the single point of failure there. And there is a lot more ability to explore most things from many different angles now than before.

We'd probably save ourselves from narrative issues by just deciding on a single path or two forward -- many people do prefer the ignorant comfort of doing things "the right way" as prescribed, and the idea of there being uncertainty could well make them consider the security worrisome. 

But I'd rather an honest flexibility than the lie that people can just do what is recommended and be 100% safe. That sort of mentality is where you get things like the Coldcard fiasco.

The world is full of uncertainty. No reason to pretend otherwise.

-------------------------

Michael18 | 2026-12-27 17:37:53 UTC | #13

Exactly. That "honest flexibility" framing is the whole point.

Opt-in first, no preemptive segregation.

We don't need a prescribed path or protocol-level borders to prepare for quantum:

• Real defense vs. illusion: P-521 won't stop a quantum computer—it only diversifies against a classical zero-day. Only hash-based schemes (like SHRINCS) are actually PQ. What matters is having the P2MR rails ready so users can migrate voluntarily based on their own risk profile and fee tolerance.

• The political risk of Waystone: Even without a freeze today, segregating old outputs sets a precedent and lays the groundwork for a future freeze under the guise of an emergency, hurting immutability and fungibility.

• Satoshi's coins: Even under Waystone, moving them would be a massive market shock. The real goal is giving active users a tested exit ramp without breaking Bitcoin's social contract.

Waiting for 'proof' is risky, but forcing adoption is too. Build the escape hatch now and leave the choice to users.

-------------------------

