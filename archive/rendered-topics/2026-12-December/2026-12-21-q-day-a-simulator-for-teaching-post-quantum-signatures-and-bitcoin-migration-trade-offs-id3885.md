# Q-Day: a simulator for teaching post-quantum signatures and Bitcoin migration trade-offs

bgb4 | 2026-12-21 14:34:11 UTC | #1

I'm not a cryptography expert, but I wanted to get some intuitive understanding of the different post-quantum signatures and their trade-offs. I used AI to build an open-source browser simulation called **\*\*Q-Day\*\*** to help people build intuition for post-quantum signatures and the trade-offs behind Bitcoin's migration discussions:

https://barrybecker4.org/multiplayer-games/games/q-day.html

\### Feedback I'd appreciate

Since the goal is to make post-quantum signature trade-offs accurate and accessible without misleading people about how Bitcoin actually upgrades, I'd welcome technical critique from folks working on this:

1\. Are there any subtle inaccuracies in how the game distinguishes active Bitcoin rules, draft BIPs (360/361), and Waystone/SHRINCS?

2\. Which real-world migration bottlenecks (e.g., fee/block-space pressure, UTXO exposure models, stateful hash-based signing hazards) would be most valuable to model faithfully in the game?

-------------------------

