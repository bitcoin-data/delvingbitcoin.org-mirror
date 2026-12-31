# A census for home mining

0xf0xx0 | 2026-12-30 17:50:49 UTC | #1

workin on a small protocol for collecting home mining metrics

the goal for this is to give some insight into home bitcoin mining adoption, both in total hashrate and software/protocol adoption

clients (which can be either individual pool installs, or a single tool scraping up to 3 pools) scrape the pool name, version, total hashrate, number of miners, and optionally found blocks and some other info
they then submit their census(es) over Nostr with a static keypair (one per client), from once every 24 hours up to once an hour, with some PoW

frontends listen for census submissions and aggregate them for display
thats about it for them, they might need to be defined more strictly

im lookin for input on its clarity, is it strict enough? and does it provide enough info to be useful to the ecosystem?

draft: https://git.0xf0xx0.eth.limo/0xf0xx0/home-mining-census#readme

-------------------------

