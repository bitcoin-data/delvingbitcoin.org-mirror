# A Two-Stage Spending Mechanism for Quantum-Vulnerable Bitcoin UTXOs

KaixuanZ | 2026-12-31 07:14:02 UTC | #1

It’s great to see Waystone and Hashstone finally converged! Perhaps it’s the right time to discuss how to potentially address the issue of exposed coins.

Instead of completely freeze or non-freeze, I want to propose a two-stage, rate-limited mechanism for quantum-vulnerable UTXOs:

1. First spend: Completely unrestricted. Original holders can migrate their coins without any additional rate limit.

2. Second spend: The resulting UTXOs carry a consensus-enforced restricted state and are subject to a rate limit when spent again. For example 1% coin per day.

3. After the second spend: The resulting UTXOs return to normal status, with no further restrictions.

The design aims to balance three goals:

1. Preserve migration freedom
The first spend is unrestricted, allowing legitimate holders to migrate their coins without additional barriers.

2. Slow down potential attackers
The second-spend rate limit slows down subsequent movement of potentially stolen BTC, reducing the risk of sudden, large-scale transfers. It also gives exchanges and market participants more time to respond, while discouraging the acceptance of restricted coins due to their reduced liquidity.

3. Restore normal fungibility
After the second spend, the resulting UTXOs return to normal status, with no further restrictions. It avoids permanent “freeze”.

Just an initial idea, and many details remain to be worked out. I’d be interested to hear the community’s thoughts, particularly on its feasibility, potential weaknesses, and unintended consequences.

-------------------------

jonathanbulkeley | 2026-12-31 09:55:24 UTC | #2

[quote="KaixuanZ, post:1, topic:4141"]
Just an initial idea, and many details remain to be worked out. I’d be interested to hear the community’s thoughts, particularly on its feasibility, potential weaknesses, and unintended consequences.

[/quote]

It's good to see more middle paths between freezing and doing nothing. One thing I keep coming back to is that an attacker who derives a key also gets the unrestricted first spend, since at that moment the owner and the thief look the same. So the rate limit ends up applying to everyone's migrated coins, honest owners included, rather than to the theft itself. That's the gap ES8 tries to close in a different way, by using evidence an owner left before the trigger to decide who receives a coin spent after it (https://github.com/jonathanbulkeley/pq-settlement). Hourglass is probably the closest relative to your design if you haven't looked at it yet. There are a few other proposals out as well, so it's worth doing a search to get the latest from all the authors.

-------------------------

KaixuanZ | 2026-12-31 10:13:50 UTC | #3

Thank you for the feedback!

I agree that if we have reliable evidence to distinguish the legitimate owner from an attacker, we should use it. My proposal is intended for cases where such evidence is unavailable and we cannot reliably tell who the rightful owner is.

I also think rate-limiting the second spend is compatible with your escrow holding-period approach.

I’m familiar with Hourglass as well. My understanding is that it applies rate limits to the first spend. My concern is that this could penalize legitimate owners who want to move their coins to quantum-resistant addresses.

That’s why I propose rate-limiting the second spend instead: legitimate owners can immediately secure their coins, while subsequent movement of those coins is temporarily constrained.

-------------------------

jonathanbulkeley | 2026-12-31 10:28:29 UTC | #4

[quote="KaixuanZ, post:3, topic:4141"]
That’s why I propose rate-limiting the second spend instead: legitimate owners can immediately secure their coins, while subsequent movement of those coins is temporarily constrained.

[/quote]

The devil is in the details :smiley: So if you have some time, dig in on your proposal and build out the full suite of testing, etc. Within a day or so, the issues and compromises will likely surface for you. It's worth reviewing all the other proposals out there too.

-------------------------

