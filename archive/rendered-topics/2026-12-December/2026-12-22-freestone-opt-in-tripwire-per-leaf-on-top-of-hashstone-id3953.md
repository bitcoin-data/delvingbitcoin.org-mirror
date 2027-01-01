# Freestone: opt-in Tripwire per leaf on top of Hashstone?

MiguelMedeiros | 2026-12-22 16:42:21 UTC | #1

[Hashstone](https://delvingbitcoin.org/t/3835) lets wallets choose their keys. [Waystone](https://delvingbitcoin.org/t/3789) dropped the mandatory Tripwire, but sipa noted that an opt-in version may still be useful. Could the two fit in one P2MR output type?

I've been calling this idea Freestone. It's basically Hashstone plus an optional Tripwire per leaf. This is a rough sketch, not a spec:

- secp256k1 and P-521 leaves work as in Hashstone.
- A leaf can opt in to a Tripwire for its curve when the output is created.
- If that curve's trigger fires, only the leaves that opted in are disabled.
- SHRINCS leaves are unaffected.

So a wallet could use k1 alone with no Tripwire, skip k1 entirely, or put a Tripwire on both curves and keep SHRINCS as a fallback. Before a spend, the address alone doesn't reveal which policy was chosen.

The parts aren't new:

- sipa mentioned a [future opt-in leaf type](https://delvingbitcoin.org/t/3789/1) in the Waystone post.
- gmaxwell suggested [flag bits in the P-521 key](https://delvingbitcoin.org/t/3559/12).
- shafemtol's [Stonehedge](https://delvingbitcoin.org/t/3838) adds k1 with a Tripwire that can be overridden at spend time.
- erickcestari argued for a [reserved opt-in bit](https://delvingbitcoin.org/t/3789/136).

I'm asking whether they belong together on top of Hashstone.

The use case I find most convincing is keys or scripts that others already know: multisig cosigners, Lightning peers, reused addresses. ThomasV made [a similar point](https://delvingbitcoin.org/t/3338/236).

Open questions:

1. Is that worth the extra consensus complexity?
2. Would a leaf version, a key flag or an opcode be the right place for it?
3. Does an opt-in Tripwire still help if an attacker never triggers it?

I think this could cover most of what these proposals are after with a single output type. Each wallet picks its own trade-off, and nobody has to accept a Tripwire they don't want.

It doesn't settle whether standalone k1 should be allowed at all, which is a key difference between Hashstone and Waystone. If that's the blocker, or if you see another problem with this, I'd like to hear it.

I also made a [short animated explainer](https://x.com/_miguelmedeiros/status/2135408046201577675).

-------------------------

ChiliChilton | 2026-12-22 19:01:26 UTC | #2

Opt-in Tripwire questions

Thanks for pulling these together. A few questions that seem to apply to every opt-in variant so far:

1. **What fires it?** Stonehedge uses an OP_RETURN proof against a NUMS key. The Dec 7 thread described the Tripwire as something "only ... a benign ECDLP breaker" would trigger. If a real attacker never triggers it, what does an opted-in leaf gain over simply not reusing addresses?
2. **Trigger block.** Stonehedge says the trigger doesn't affect transactions in the same block. Would Freestone do the same, and what protects exposed keys spent in that block?
3. **Fallback.** None of the variants can make consensus check that a SHRINCS leaf exists, because only the leaf being spent is visible. If a tripwired ECC-only tree fires, the coins are frozen. Should wallet standards require a fallback leaf whenever a leaf opts in?
4. **Reserved bit.** sipa warned that giving a reserved bit an intended meaning without enforcing it could make later disabling confiscatory. Does Freestone plan to use a leaf version, a key flag or an opcode, and how would it avoid that problem?

-------------------------

MiguelMedeiros | 2026-12-23 19:05:15 UTC | #3

I tested the leaf combinations on [SHRINCSnet](https://shrincsnet.com/), a signet that runs Hashstone. There are five kinds of leaf here (k1, k1 with a tripwire, P-521, P-521 with a tripwire, SHRINCS), so 31 non-empty sets. I built one P2MR address for each set and spent through every leaf: **80 spends, all confirmed**.

**What this does not test:** the Tripwire itself. SHRINCSnet has no such rule. My "tripwire" leaves only carry a marker that the network ignores, so nothing here shows a leaf being closed. What it shows is that all these mixes fit in one output type and can be spent under Hashstone's current rules.

I also missed a credit in my first post. reardencode had already described scripts that [opt into being disabled](https://delvingbitcoin.org/t/3567) once a key type is shown to be broken. My version only tries that per leaf on top of Hashstone.

### Setup

- [One transaction](https://mempool.shrincsnet.com/tx/f949c242e4fcc53bcc8c37ced4171d179c438b782faaf2a1a6dbf4e3b59736b6) (block 182) created 80 outputs of 10,000 sats. The spends are in blocks 183 and 184.
- Every leaf uses leaf version `0xc2` and has its own key, so there are 80 different keys.
- Each witness is `<signature> <leaf script> <control block>`. The control block is `0xc3` plus 32 bytes per level of the tree.
- Each spend has an `OP_RETURN` label such as `freestone 11/31 leaf 1/2: k1+tripwire`, so you can match it to the list below.

### Results by leaf

| Leaf | Script | Script bytes | Signature bytes | Tx vbytes | Confirmed |
|---|---|---|---|---|---|
| k1 | `<32-byte key> OP_CHECKSIG` | 34 | 64 | 160–176 | 16/16 |
| k1+tripwire | `<"tripwire:k1"> OP_DROP <32-byte key> OP_CHECKSIG` | 47 | 64 | 172–188 | 16/16 |
| P-521 | `<66-byte key> OP_CHECKSIG` | 68 | 132 | 188–204 | 16/16 |
| P-521+tripwire | `<"tripwire:P-521"> OP_DROP <66-byte key> OP_CHECKSIG` | 84 | 132 | 201–225 | 16/16 |
| SHRINCS | `<48-byte key> OP_CHECKSIG` | 50 | 548 | 290–314 | 16/16 |

The transaction sizes include the label. The range comes from the depth of the tree. The SHRINCS signatures are all stateful, from the first position of each key. I did not test the stateless fallback.

For example, [this spend](https://mempool.shrincsnet.com/tx/1cc7ddc2a60bc07e5d76e8d22996194cf9690e1429d3525678d8f617aa66b26c) from set 11 uses this leaf:

```text
0b74726970776972653a6b3175201bbbb58ec8b507946ca4c9b89a9dd89b839eaf0e2b9354a98b0fded778df39adac

0b 74726970776972653a6b31   push "tripwire:k1"
75                          OP_DROP
20 1bbbb58ec8b50794…        push the 32-byte k1 key
ac                          OP_CHECKSIG
```

### Spends that should fail

I changed eight of the signed spends and asked the node whether it would accept them. I did not broadcast these. It refused all eight:

| Change | Leaves | Node's answer |
|---|---|---|
| One bit of the signature | k1, k1+tripwire | Invalid Schnorr signature |
| One bit of the signature | P-521, P-521+tripwire | Invalid P-521 signature |
| One bit of the signature | SHRINCS | Invalid SHRINCS signature |
| Marker removed from the script | k1+tripwire, P-521+tripwire | Witness program hash mismatch |
| Script and control block from another address | k1 | Witness program hash mismatch |

So the marker is committed in the address. Nobody can remove it when spending.

### What the sets look like on paper

- 7 of the 31 sets have no tripwire. Those are plain Hashstone.
- The other 24 would need the new rule.
- If both triggers fired, sets 2, 4 and 11 would have no leaf left and the coins would be frozen. Every other set keeps at least one leaf. This is the fallback problem ChiliChilton raised, and consensus can't see it from the address.

### All 31 sets and 80 spends

Each line has the spend and its leaf script in hex. "Left" is what would remain if both triggers fired. That part follows from the proposed rule and was not tested.

[details="Show all addresses, transactions and scripts"]

**1. k1** · [address](https://mempool.shrincsnet.com/address/tb1z3eu72764utlpzwtdxkrznlyvjycdse85mc9zrruex55uq0386cwqqn5ge9) · left: k1

- k1: [3c6040a5](https://mempool.shrincsnet.com/tx/3c6040a583a910edd3013ee5147f9104895a79f798d8f0c0629305552d5f00e6) `208b3b43f5b4eeb2e5c02a2e0dafebe50550587ef9932e219755d21f7bc9cbec1fac`

**2. k1+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1z7ahcu8n2ng75kkm2q95nv5mncla3jnzmj5kg22cp87hzwrrdssrs590fz3) · left: **nothing**

- k1+tripwire: [7d996f92](https://mempool.shrincsnet.com/tx/7d996f92bfc856cc9a7d0f5f5cfc2632dc5fb7d265a2a15844723c4bdcdd51ed) `0b74726970776972653a6b317520205492ff2f97e4499f96d32d6a627a296644c910d285dd7e49c995acf97155d5ac`

**3. P-521** · [address](https://mempool.shrincsnet.com/address/tb1zw4m9u0659dcg086d3lp4ph2d60revskqc3ugydes3jdsc32rv0pqyx3wsj) · left: P-521

- P-521: [4b72b721](https://mempool.shrincsnet.com/tx/4b72b721c668e131419bfe5be5239ec15ce8f647b5246d886e3665af5860d947) `4281dffc8f03842c86db5b0675f91ff31671ff63b562cc30e9ef5bc2e9a43a3c78b657f5e42d66f7115bf6fd1e019df3379e62de982fd047fce43c55c169d164b2a88fac`

**4. P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1zlxeauzaus3aperu0u6trheeu2dvx22awxej7tug63ra5jth5kp0s0lzzf0) · left: **nothing**

- P-521+tripwire: [07fb55af](https://mempool.shrincsnet.com/tx/07fb55af69ddb25ec3ee9d87f0eb3524b1820a946e3c4376f5823fb9c4797b1a) `0e74726970776972653a502d35323175420154156dc41fea7bdf803a07602db340fb2443a4dada06bade708cbfbec870a9c67182680059f1b50ff42782b494e655541be43a720ea543a4459f3ab158588b386eac`

**5. SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zln0gxn7a2nc80xmjul0ypxxp64teqnfr0ttj2xwpt7f52hf7gcfqw4qhh4) · left: SHRINCS

- SHRINCS: [145733f2](https://mempool.shrincsnet.com/tx/145733f2dc835a85d11530fa1b719aecc6d341eefbc995c681dd0b9ed7a237a1) `3007afc1cf85d3f1808f31fa9edba8a7c301c33ac7caaf74272524edea4e86fadf776d9249b0b83133446b722949eb4bceac`

**6. k1, k1+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1zxp8xqpnjn0lgac7kuetwqc949ww6tjc9az9mzsmsmqjtjx30hcaqvjcr45) · left: k1

- k1: [376e3f11](https://mempool.shrincsnet.com/tx/376e3f11514e39e0577f4c8e32d2ca079168ec6c919cfe5559cc329b34c3c154) `20275468bb8de3090490bfa8ca72939450b6d69107d506f88e4423df1c79428097ac`
- k1+tripwire: [dcf8032b](https://mempool.shrincsnet.com/tx/dcf8032b4dec4825b10c6b843f0ce9725b10eabc5dc36f1120f3bf1eab98d1fc) `0b74726970776972653a6b317520125ad026ed79572de169de2cd871e3bc80c19c75f763b21ceacd8e00571d573fac`

**7. k1, P-521** · [address](https://mempool.shrincsnet.com/address/tb1z3r5frzprcfkqwlm43wgyxd35cssga5zyg4mvqxsegs0dytmvzgasucf4dm) · left: k1, P-521

- k1: [99e48e5c](https://mempool.shrincsnet.com/tx/99e48e5c1cee7b722c796e2547ab963b01cb9984677185a0636972be73fe4eb5) `20aee8f21b8dfa25ce77bdae798f5e3f86ccc4d8c48fa401ad42fa140d28451c72ac`
- P-521: [27f8469c](https://mempool.shrincsnet.com/tx/27f8469cd3405b6d1cf681cd7074f22bd72f1424f8e2d60fe0ebf939c6d95800) `4200d53d1d9ce5f520f18be4fe48e4aa6fe2709ad6e5a29201a1bd10615d7ba723a2730803ed3950da09b09df89513544bec96ed280f3eb68515a6ab7d90fee4654948ac`

**8. k1, P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1zu460ac60azn7gvtnjarmcxfltx6lwlr843yj9uxnggqn0mq36f0sg0ge4t) · left: k1

- k1: [02126873](https://mempool.shrincsnet.com/tx/02126873e648e72fa105f5b28dedcb99325dd41828c3cb49bf094f439e44e282) `2086725488128ec16d5a03c59e633b0d152d9fb8a7876a74d6a51a485db5c0ba5dac`
- P-521+tripwire: [858a8036](https://mempool.shrincsnet.com/tx/858a8036151b0139aa21eeed6c6c0d26b388d29b8586fe1f8bdf3001f972f29e) `0e74726970776972653a502d353231754200d272412e49026b04cea49d32c100873ad614d144986a647fd8dfff3fb968deb788bd0728cbdf22a78c1e7476952d6999178e8fedab1d95838acd5114ad28439349ac`

**9. k1, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zrq8s99h6xk36atmqs95xepw0z93qrm48rrlqhhjg0d65s27mtlsqf0tgf3) · left: k1, SHRINCS

- k1: [4a530928](https://mempool.shrincsnet.com/tx/4a530928e5e34d9b304d8fd69922e35a8feaf25fc413630a091baf30918d442d) `2063f9020b8e7327e84de82f829220670e5e26793f99791be1a0d0cec15aeb155fac`
- SHRINCS: [47f054ce](https://mempool.shrincsnet.com/tx/47f054ce8f0e920edaab1393369c4a7c3f507f694669c4529b00631258e52492) `307d0b0fd6e8beefc1ef10d7033fbf53b0e6c5c796589b7cd06f1c751b2dbdacfb926cab3fe8564497d9c0b7e2ee360ca8ac`

**10. k1+tripwire, P-521** · [address](https://mempool.shrincsnet.com/address/tb1zn6dzk4zvtzmwldg39e6wrtrjpwcw49dfy28vdncjkvew79kvqqzsx8r722) · left: P-521

- k1+tripwire: [46767727](https://mempool.shrincsnet.com/tx/467677277768cf40cf6bd74026ce8b7e63741f2acb2fb3c0dc946d11ad21dc26) `0b74726970776972653a6b3175201ac6f9bb11a8d68ceff5bb2bc5144855633606c9e58febd6044fe4ca05ed5a9fac`
- P-521: [72d85e24](https://mempool.shrincsnet.com/tx/72d85e24a24d282191d3f558f4655ed5046b82e89762c58efc9db42116f60202) `428169629208ba8d13829f2dd9e063b0da53c4b8317a5833359219f904fcb31eb8725e4cae750ef707d3148265d7246a5451ed9c249ccbf74fe6d42a2a8c550827cb16ac`

**11. k1+tripwire, P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1z6lkgupczdv7rs2s4h4vjgt5wjy0lrgsg9asfydrza6rv8p7hmlys9kxr9v) · left: **nothing**

- k1+tripwire: [1cc7ddc2](https://mempool.shrincsnet.com/tx/1cc7ddc2a60bc07e5d76e8d22996194cf9690e1429d3525678d8f617aa66b26c) `0b74726970776972653a6b3175201bbbb58ec8b507946ca4c9b89a9dd89b839eaf0e2b9354a98b0fded778df39adac`
- P-521+tripwire: [2880e9a3](https://mempool.shrincsnet.com/tx/2880e9a3b748e56fa20ec6155d6fd302c4c9e2940fba556e83bc96c0bc66293f) `0e74726970776972653a502d353231754201030815d45452d2e277933e637b31ffb39377aac36af89464ce587bcfbae9307316cd4cb0bd1de6d36e0471476279fece2c62eb73e99228c73a5c58330c0d83dad7ac`

**12. k1+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zlvmg574fsemyvh9lg92epf7y5clmuuhya70rsu2a9r6yjvx57a7q9g7lp4) · left: SHRINCS

- k1+tripwire: [6cfbf58b](https://mempool.shrincsnet.com/tx/6cfbf58b1075ac5ad0387a5cc1860732b851fd039b4ba3171c2794efbfa9d496) `0b74726970776972653a6b3175203ea79ca51a072455b3dfb6b902fff8c787a2b85ff72148b29b4fe455b19e94b1ac`
- SHRINCS: [989363e0](https://mempool.shrincsnet.com/tx/989363e06af860f5fba3663a0272ae8ba2bd7115b6d0ffac448d464ffc4fa267) `30976ac1529e74465834cfa22c3ea060d6cd05fe1afaa913e7541e7e3b9f9dd421f6c5182c36f0513e8d447c9e366a4318ac`

**13. P-521, P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1zmlafrxv9ps359k5nyuakrc0t0k356pxwd39e3k20sentkmgdnq4qaplaks) · left: P-521

- P-521: [b562ba21](https://mempool.shrincsnet.com/tx/b562ba211b78c547ba5e7a4ea8bbcb551c53e74d2f21383986e43c216c312f3f) `420159d470a92df9abb0c9f7385fb5e8987e3cb33cb1e09099477038533629584594be9f32de97ce94a8a83d6f33a81788edfa30c2e6f28a7f19d957191f3d8b34b525ac`
- P-521+tripwire: [9cad4927](https://mempool.shrincsnet.com/tx/9cad4927e1eff3c921d80776ead5f8cdfe7c0ce57721a370559ae06de6b9207a) `0e74726970776972653a502d353231754281fe001db56cbb78553c639a9f6427eea3b333c489ee0977bd947b3acc08c24e6a588d10dfe827996b8e05c7112e9cb567a3a688013f3a4b9c6814b9f2abc9dad6b0ac`

**14. P-521, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1z8skfg9rtalwvle3kwyrqw9qnhk6d7qt9a85h80sqfeld6vwm2gzsph852z) · left: P-521, SHRINCS

- P-521: [1d30e0b9](https://mempool.shrincsnet.com/tx/1d30e0b9be498f1db32c1bf672e5d616b76b92e113bfdf1f6111cc48ffed207a) `4200f404fdafcbce2475d11b21c3790a0a83d30eb1882d131c66a5b85d8281a4cd9933e5db43832d22d778e0dea44b9aeb541f30db7dbef46381d3300a546ae7894f34ac`
- SHRINCS: [7473753f](https://mempool.shrincsnet.com/tx/7473753f5838deb6247e50ee196a18ffaf17799f7f50447fa43ea505d3e08e39) `30af9972fe5eaca771cc4a8444c9c05078a79930bcb357d8dd22dc7dfee2efceb7809b49a4b7c1101591dd603decb29908ac`

**15. P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zy0jaks37z5vrjm9u7qau02td9dg3738nrad7lfkrdr6gq8jd0wdqkh9wtz) · left: SHRINCS

- P-521+tripwire: [d026c16e](https://mempool.shrincsnet.com/tx/d026c16e2e7da992ce90a04b6312ef7ba34efc81ebddceda43f0cb27c49e23ff) `0e74726970776972653a502d353231754280db03d698a8fe51bd904997549cdb102ed8c0646e9002c5827ef2ed3782b0191d74462a36a524729a2dfe8513bcf0a92c72a063d2129ee5c8cb75b0e47d4febdf78ac`
- SHRINCS: [f80db2b8](https://mempool.shrincsnet.com/tx/f80db2b88ddd2c957faf1288b2b84faecd697958e476c1d4390fad22f73cc91d) `307da6d1d81e800545978b6aaf05407cc47e3dd16f5115b16d2a450e82f40b03488a01582a8c3e0049c9f5fdad2ca1c0cbac`

**16. k1, k1+tripwire, P-521** · [address](https://mempool.shrincsnet.com/address/tb1zfetatsqrkd9xg853tgaa53l9zzh48a2kwec0e7d4mck2lvsew2wqlcwpvz) · left: k1, P-521

- k1: [9b97233b](https://mempool.shrincsnet.com/tx/9b97233b6669c493c5254cd2a01de0fc31b15601445ec68be7f1372c54bddb3a) `20570cc3972b26b4c0ba47a0ad31a43529da5887cc3760b6d4ec7f0e9575fd05b3ac`
- k1+tripwire: [80e012c5](https://mempool.shrincsnet.com/tx/80e012c5e34b18ed7346072e54193853babcee7fe990cd6ca9cac0bdd5b019e9) `0b74726970776972653a6b317520d6aecf98e60b5870dc6ad62690ceadc5da3b2f1ce0d60a0f3ce95f405a1c1b53ac`
- P-521: [8b2466d1](https://mempool.shrincsnet.com/tx/8b2466d1e9fd4e45958a422798d9d3b4e2632465f60f6cac6bbd2aa8aae2d45e) `42019632541235d971fda7bb5cb2fa8b9b31d4275c2e683863d5a60030059e39d96bd7f30f04fc1d9a48f7e14b10ce94661c3f894c4142c7606b05478cf6543b8219c9ac`

**17. k1, k1+tripwire, P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1zqw4rzgy4k6vu4lukwkwsawu32ylz94ekfv522yw2dkr9kmg08tnqyf7rr9) · left: k1

- k1: [9659ef12](https://mempool.shrincsnet.com/tx/9659ef1248876b2094060eccadfdadd953e9275234ef6a64f3ebd8446e247bd0) `20392ad2738cf32d4964aca8a5668758bf02761f2fc7df613fa66946565f7b7654ac`
- k1+tripwire: [1695c318](https://mempool.shrincsnet.com/tx/1695c318f07dace8dff399898ea4fd6bf778f416588d916f3ba370472e98f354) `0b74726970776972653a6b3175202c90aaff1e3d3159aef6f09a8722a12ed2c27387acdee2b23ab822b8834b41edac`
- P-521+tripwire: [505c9018](https://mempool.shrincsnet.com/tx/505c90187ee96506061569a847ed5e544ff39d19d0f0a9d6f63dc186b63f884f) `0e74726970776972653a502d353231754280b981497bd4466fb6055ff74eb988197b7073f19f6feb3ba60f91aaaa073a4e72683cb80df396dc615194f1011af940afdca817aa99725e99c5251fd3f891150bc4ac`

**18. k1, k1+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1z7zlz96k2fe5gvac9te33az4yvg0y6jskmdqr098q52jf08tns02q9ga3e3) · left: k1, SHRINCS

- k1: [30944ab9](https://mempool.shrincsnet.com/tx/30944ab926ed7bfb729daa5172f6c80e98d70a86511cf431ad422b25859b533a) `20a2289b93ed87d95b1fc8d4727aaecd8b3ef6dc06043a0125aea25769adbe835cac`
- k1+tripwire: [6f4463b3](https://mempool.shrincsnet.com/tx/6f4463b3b6cf32fabe02b2ec807fb2515cba766a0b6e130cb409fb1dd27d73a7) `0b74726970776972653a6b31752097cae5af7f13e1bae4236395ab73fea5e8f16e400b086798105a1dfd60d7a1d0ac`
- SHRINCS: [27e16f67](https://mempool.shrincsnet.com/tx/27e16f67f1fd6003f9e7738288f30f3f4c899da62a8b3a6d5da65c40986f4e1a) `30f9954691b24514d4a3620d003628a2d68dba93bb34f864aa5ad4adf4caee495bf869959d6b75cbb09da32f62330ed4a3ac`

**19. k1, P-521, P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1z73cqqecahaxvwm6ywstfz0qe3twlpll4p4p5vj6gcvs99htw7z3q59x25y) · left: k1, P-521

- k1: [2d04a7ae](https://mempool.shrincsnet.com/tx/2d04a7ae2179041c1f51d33eff8dd32c0b611127c6475e09bc10617334cea3e5) `2093b6b95ea0ec319caab9899870db9242d4ca8994a1eb2cc24038a04b7c2fd6e4ac`
- P-521: [94b2b65e](https://mempool.shrincsnet.com/tx/94b2b65ef4dd180497cfd1b7440db2c766fa883e7228eba496f2e0400b274b9b) `4201051b062fbad7b52bc8d6ae98c78d25c423896f187bf7df7b62e733357451cce29a6907d63c5fd8f153e08c4a6b2c06e09f8cd22966172c7f90ec7e4639ec9389f0ac`
- P-521+tripwire: [30cf9897](https://mempool.shrincsnet.com/tx/30cf98978ceaae649a331bd34234f92132d7856aaa5c8e9b7e58652fd756314b) `0e74726970776972653a502d353231754280dadbd5c86d6214d312165ef7ae94f0dec569f731f2332b57f862d6bac49401d6d682f720a5bc8d82fec783a57fdf7a897bffa5a18fdd78ce940a027c1043a84644ac`

**20. k1, P-521, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zh8997r248mpduf7enc4gwv3t0ctj44e09qtm9syg2rvacxeuw9ysn8u8c0) · left: k1, P-521, SHRINCS

- k1: [7c47f04e](https://mempool.shrincsnet.com/tx/7c47f04ee919b04cb964e82230be13a76c96b4f47165e6ff16717c342ada129e) `2011782aa4e22fc1b4b32e1657e174849e965d37707901328dba721dc26f2dada5ac`
- P-521: [e88d4fa8](https://mempool.shrincsnet.com/tx/e88d4fa8b12bf5b68944efa624ad3bc2fec082af0dd77d3bbafe465a96856c78) `428022b824c0f1b7708153198e8e5ed4bab59ad772635a2236ae83232ede5f75fbc09447b344067615915cc1b9f9a27b017cc221ba270aabbc727e278060902c4f661fac`
- SHRINCS: [4d5c36d2](https://mempool.shrincsnet.com/tx/4d5c36d2652e1f661f456e9222032063bfb57cda198abbb11fbb0858529e4017) `30014de0cbd74e4d8f65a9775329a46c8717a381c53d508c7079391f73523f4831103f9512c54bd094cf1261e403872411ac`

**21. k1, P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zkvd09pcy0uyvcfdsdlykuq82w8vwy4mnrlms2jc46qrnlqslw7ls88rm5a) · left: k1, SHRINCS

- k1: [0c365572](https://mempool.shrincsnet.com/tx/0c365572abcd7646106ba25a4601425d518185d56dd4ed6c33f8477d139dc45f) `2054dae2e5f2751109b6e08e8591543435b2c613abdbfb2a70a6bfd7818de2f3d2ac`
- P-521+tripwire: [3ee40d9c](https://mempool.shrincsnet.com/tx/3ee40d9cf507129ada1b26908422965fd517a47624143f0b10bad0ce189864a7) `0e74726970776972653a502d353231754200c4d292b3d921b9872cc11d7de4e2e5ba1aa3b469febdea220ff4b8b0add61992a59489edad8a160475742f07999e8ed54142cccd10179d05a4ee24eae28ad29909ac`
- SHRINCS: [88f941fd](https://mempool.shrincsnet.com/tx/88f941fdedd58fb8439946377f6a4369181a74e80732ddb91ccda547ebb37b04) `3076cfe3e6520fb86fa0c055a9429f32424d38edc284a93ddb512d7073c773309be1670f741925e090cd7c919aa568302fac`

**22. k1+tripwire, P-521, P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1zq6j8jy6krcuch8d0nwa285uc6fz08hyh02fa9c7n0tksguejw6uslearx0) · left: P-521

- k1+tripwire: [983acdb2](https://mempool.shrincsnet.com/tx/983acdb2bf52e14cb298accb5108e7beb431e8cfd720ed51d60f32be5568e3a8) `0b74726970776972653a6b3175205fd95e75f38acecfdb7ac02f7d282f04ce5eae1dfbcb3ad1a14ff8db518c4bc2ac`
- P-521: [cbd45765](https://mempool.shrincsnet.com/tx/cbd457659f5060ed7852a6bbf08f50f47a79a5a3d64195e155f63d8c6ac5b8f7) `4281b54a1a2f66024a0c2e044c8eb4e88aae8be69a5244f366e170ee314494ac235fec95dc7af6f7569207e31315b575f33aef8a3e2cc47ff7cb0167e11a0e7af03289ac`
- P-521+tripwire: [16fbe0d6](https://mempool.shrincsnet.com/tx/16fbe0d64e612f99ef7658aaa6ccdea0b7929dfb8b366c1fe099d41388152b82) `0e74726970776972653a502d3532317542019dd6c77a1fb95da6c66c97dc0d53ee4868a1c78cc1e048914ba37fdd0b27838907c4dfc704a1a75eb6c4d4a60cd3a6dfaa06c7f8cf66c1509a2507abeca60feceeac`

**23. k1+tripwire, P-521, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1z92e6wfvh9hkq54nrxjfquwauszr4uvdtrawhlcdt3fw8serjp5gsa0pjwl) · left: P-521, SHRINCS

- k1+tripwire: [38656538](https://mempool.shrincsnet.com/tx/386565389227d5a164a6e70d734c25d0effb410aed1e282e49e9e5584f9b9213) `0b74726970776972653a6b31752089d7aae3b10b98f871a763e96d98dc1b300f76a4e8eff66e8014f623d2bc4633ac`
- P-521: [19780d01](https://mempool.shrincsnet.com/tx/19780d019cab0c74a65d0783faa3132e38cf430a14c7b47bf6daac58e763d0f9) `42008a5a782ecf8a13ca3df162c3fdfc6f263a564182825da221274166868c1487b817c7d3396a5eb87e34f89da050352c649af2d592e9c44093574c3b90485ee6a1f3ac`
- SHRINCS: [1b8572d0](https://mempool.shrincsnet.com/tx/1b8572d0d3c7a94a1680c16254ee692e286df1bcc9589a625732084e0ab2e3be) `306058dfb3af8fb160806dc24a34beaa9e843d1ba83f626af6fe27cd1b4ddb43794255aea6d65230f5ee6418133f0dd6b7ac`

**24. k1+tripwire, P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1z8cjfaylpskawqjckdzdctsmautn4r2klp2tazssdfl84umf6t8vqrqap9h) · left: SHRINCS

- k1+tripwire: [c0f3f7c5](https://mempool.shrincsnet.com/tx/c0f3f7c52866c80760c771fe70c81e2f7fdfc8adb27f0803d65cdd7e84fb9adc) `0b74726970776972653a6b3175204157634abda85ca537da90baad035df1e1256451a6600249fa99aded854f9e36ac`
- P-521+tripwire: [766dd329](https://mempool.shrincsnet.com/tx/766dd32989dabd28f0feeaa120cd06bd3c1fbfaa6a5b060fb9c8e562112de25f) `0e74726970776972653a502d35323175428036bb79d93d86d9212164c0e3f38508911aa1129a1db536d8004cbe097153f45a01eb3d0bf47a8136f3d8b88de1a90893010d592892e95f02ca0acc2b084ce1b64aac`
- SHRINCS: [784cc4f9](https://mempool.shrincsnet.com/tx/784cc4f938148425b87447ca6beb141d2722575dc07a41e97be8ed63bcdcb4fe) `302fdb1e301a03a0922dd66806ecba6544af4a3f09b95c2ea22d46e69629d7db07ac577966965dff9062f35109211f3f26ac`

**25. P-521, P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1z0kq974vw6xxcncttz228mf6yed7y7hr6yl0eaczss3mvlzjr026safqqfd) · left: P-521, SHRINCS

- P-521: [41e18536](https://mempool.shrincsnet.com/tx/41e18536acaa3dcdf4085d7cd0f7cc8f49f7281753208266b566ba25e524057e) `4280ba61ecade1d02c2c7b0bdca6e57f1e9feb3d8fddda7cbcc9a2a72d7969a2b9ffedb1966a613c9f464b6d37d8d4fc1b350ff923b314f3613e20a6187fc09bd76e71ac`
- P-521+tripwire: [fcb218b4](https://mempool.shrincsnet.com/tx/fcb218b444d18ddafcdc50305c6086bb8d0582fcc8e56fa1bbd1be53fd06860e) `0e74726970776972653a502d353231754280ad5629a531bd02e83356ce7fab0d45276750039916aca2bb4859daf8c24bdff7930ab5c9f9793a89d19370f8efafc4e2268fcd451b73c3001cdddbe9762465fbc9ac`
- SHRINCS: [c7fffb18](https://mempool.shrincsnet.com/tx/c7fffb180df5f685190306ffafab1b1ce1e420d7f081eded13f48a01422da29e) `30569a956f7cb561caf1d662b97cae14c5a5e5da7ff44d83901c2ab6bfe7c6e35d8ffb1eb546e59b7ec135c9e5a88255f6ac`

**26. k1, k1+tripwire, P-521, P-521+tripwire** · [address](https://mempool.shrincsnet.com/address/tb1z02fxagg2a8ca9qqh6qtjtagvym8g2mjhn3eaqwv7fvsda9e7s58qvvwsa7) · left: k1, P-521

- k1: [a751f981](https://mempool.shrincsnet.com/tx/a751f98120286decfcfed70eb7c8bb1839f2bc61df4ca9f7af79aa077f23edbf) `20186869a9c02af76274290d2f4de9a177b6e45670fe00b9fedd20696bf0c76801ac`
- k1+tripwire: [fb2efd09](https://mempool.shrincsnet.com/tx/fb2efd0947fb6140bbc607388427ea1e0dd7987f4b024c8bb92eafb575e1b145) `0b74726970776972653a6b317520b457b9fbc3d29e122365792436f0d37e201613f9c3e45f875ec78b190b81c659ac`
- P-521: [cb8965f5](https://mempool.shrincsnet.com/tx/cb8965f5fc78f70efa114acbd73ad53d69b003423489ee5a4844dd69680f3169) `4281f729c744dd6f9426b00835bf100b0b7d2cc68867ee8920dc0570643df08d754e57cc8f82bb2097ca0f176f79e85a352f43c5486cf0fb1ac05b002ac19438688f22ac`
- P-521+tripwire: [ff47c4b1](https://mempool.shrincsnet.com/tx/ff47c4b1d283fc67e3d7472823b9c0740bea9bfd3394a74aa3f6bead9439fa6e) `0e74726970776972653a502d3532317542007c4a01bc4d59dc6f1ee03ef4511ca1eb991eb91e5ee9519d8562edbb065282a87e3610da0f03da958be9d07ff198972176a5fd4c5e926af3f383c979e29dda0aecac`

**27. k1, k1+tripwire, P-521, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zuat82a96kn0fzqtchrykkqavdgjy3umm724vz2eg9qfteegc20nspvhj0c) · left: k1, P-521, SHRINCS

- k1: [a8c98db3](https://mempool.shrincsnet.com/tx/a8c98db3059568c1c0a18d84e6a96359b825a80ab1e904dffb4ac60ba14904ee) `202cedf3c8d21f8feea4fd09946bbb33472fa9c8c86a62a70df5517a0022607cfaac`
- k1+tripwire: [97504a94](https://mempool.shrincsnet.com/tx/97504a94b00160cf298872de36571bfefeb8d075cf48ef3aa410a43de333a5ca) `0b74726970776972653a6b317520212a9cb45217820b9cedf3bf3851a62181e697c6ac08c3716db7c32850179e11ac`
- P-521: [d4e3effd](https://mempool.shrincsnet.com/tx/d4e3effd5892df4c39461a6962ef7c22b411f2b088280171e5b21b57567198c6) `42008dec0cf1cf3ce9087a6abece5f7ab1afd743fdbcddafd913c81318b4b9bc9e2685365db3356baa2cf4f19b2d2ee4479c5299733e9c564b6f572be8fe4bd7db86b3ac`
- SHRINCS: [8fca1f44](https://mempool.shrincsnet.com/tx/8fca1f4432a3937e21705fb064d450af76a0fbd3a0589294f66b85efdb3a3f08) `30f77c7ece3c3a00e70f9af1b82530dc4f9c7c38c204cfed9e1f0f4aae055d1ff1928cd10ec12990cf3e91fb53923a30d8ac`

**28. k1, k1+tripwire, P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1z6zmg57wfx3rj95wke9d74pz3vgum5g7l0njn7xr5lnvh03xqlfqq9lpu0x) · left: k1, SHRINCS

- k1: [7891649d](https://mempool.shrincsnet.com/tx/7891649d5b35148cc9e338efe1837c1409522d214893cd53142556226872b436) `206973ee951279c9a4365a2759b24dd6fcafb79c0cd10d05a78fc1269c733ede55ac`
- k1+tripwire: [b43d7b91](https://mempool.shrincsnet.com/tx/b43d7b914064105d7395de3466c47e7e9a7ea6d3966be5aaa3a88c746ff1ab0d) `0b74726970776972653a6b317520bec47a85e17dd38a74c90dd43dec8c5126290bf6c06aec0aa08cea57db9a8ec5ac`
- P-521+tripwire: [80e08107](https://mempool.shrincsnet.com/tx/80e08107ccb6761134c86d686363deda67dcf6717cac7eb709b5620b62792dc6) `0e74726970776972653a502d353231754280b0f3544683327ab30796f547f25a6f42f7f9bbbed5632cfc2b79b320978808749b4d9adbf719d0bba3fb153e4a7e899ef359598f4af30cdcbf70e4dc5b9635c678ac`
- SHRINCS: [eeb22469](https://mempool.shrincsnet.com/tx/eeb22469bf9a205df00917fea8fb73d3639010a9e08da1bb77f91f03665b3847) `30ae6fb4c133ac3395fa4912fbd2e73863b191011d47f5e43ccec9105e55f7229448ac47f41d38fb61fabebe328a18b494ac`

**29. k1, P-521, P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zn2t3s5z0d9yc5sseww2u0l6cy5rytg7x0nrpkm37j34plh26h2ts2smqgj) · left: k1, P-521, SHRINCS

- k1: [5a80edeb](https://mempool.shrincsnet.com/tx/5a80edeba555c40f30767ccb88c3354ea1b9189c2b93926db0d6eb71adb80095) `20ee5de4c73cf6c657fbc4a38edc94da6a2e1f7b9649680685e27ddadf182627d3ac`
- P-521: [974990a9](https://mempool.shrincsnet.com/tx/974990a9e8389b175ea179d97cb3a355f8ebd815b600db7694ebd5895fc440c2) `4280c5114d9159f3497cd46f195a8e08a8b7b6916d06dc476add9fdb880cfa53171f9b2303ec23f8b76637d95cc691e62edcfd25b774aeafd840d2d6e77da121d76b8cac`
- P-521+tripwire: [7052aca3](https://mempool.shrincsnet.com/tx/7052aca39baea80b1a7f3f39bf37ec78931c8b3a0720b31341c5e295c6a258be) `0e74726970776972653a502d3532317542011cb52523defc13a69089cda2f344b012304aff078279e38fe4117e1740a9ce08b1e41d765aeb1fbb875f498ef5715b356bff713a1134c9a3a46db9aed4a81b4baaac`
- SHRINCS: [1d5eae7f](https://mempool.shrincsnet.com/tx/1d5eae7fe81dc62557e5ffc94d2999609b4eda34602a62e59cd9814801124d9e) `309867708c298d734c5e8c563f32e802074968a562235d717b8ce052b7c77609fbee2ca686f924abdaad315cbe80df3aabac`

**30. k1+tripwire, P-521, P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1z0dnp286cxtlmyxxayhldqkxyrwcp0cqh0utwud55ku0vm87sczcs0ll7vt) · left: P-521, SHRINCS

- k1+tripwire: [fb598fdf](https://mempool.shrincsnet.com/tx/fb598fdf931d3f1abfa85a0706111307223a28ec6331ee34a6a1309da2776826) `0b74726970776972653a6b3175204427f3d4ab0438f9c9e496941d621865ef831619bf7c17d33bc66f9cef177382ac`
- P-521: [9c050f51](https://mempool.shrincsnet.com/tx/9c050f51135a5c677232cc10c3321b9659ae884c4ec40c25db5f0a99977d7a1d) `4280557b60b3bb22aadf127c3db298ffbe15f2fff4ef6eb6ccf3967955e20423b838453b47615aab4a4bcd53e6a1ddcb9fc80c1a71f42bf55051bdae17e4247ee9a5e1ac`
- P-521+tripwire: [e7cdd2f6](https://mempool.shrincsnet.com/tx/e7cdd2f64194dbec1e061e5cfd74bb94dc3abd3e4f70565a9cb8b42282c11f2c) `0e74726970776972653a502d3532317542810c7a7b92ef6ff8e347a8cf141f530d54f8b07b144c7e3b49ded895bc899077029a7ffedde6140d5302ffab87a18636ea61d7b7ec3545478345a5bc7dda43c14ae2ac`
- SHRINCS: [a16685e3](https://mempool.shrincsnet.com/tx/a16685e3a97a1bba097c98703ad11715030592ac34192dab088443d1bd68af6e) `30550936eaa4222a3143670ff14b91c9b8bc8acf857d9d50b190bb8506aa35bc97307f018e2720df47969028c0d1dc1f49ac`

**31. k1, k1+tripwire, P-521, P-521+tripwire, SHRINCS** · [address](https://mempool.shrincsnet.com/address/tb1zzaj73w6rc7fuxwuqjauzc4sd68mrs93c7nuwjdngzsyhj2wpfqxq295hh0) · left: k1, P-521, SHRINCS

- k1: [e2d4b0a5](https://mempool.shrincsnet.com/tx/e2d4b0a56ee2405acfe30801e9340502ce1e89997f614c3526be3a20154704c7) `206642052993d45d309f1256983a25b97e61926f8f825c7df484c5d4a0e960015cac`
- k1+tripwire: [3e48c4f7](https://mempool.shrincsnet.com/tx/3e48c4f7dc5b7398fe1a0030165586d03669e05c8cad9c9a0712c72f92b7300c) `0b74726970776972653a6b31752033683ab83fcfc3880ffc9d1ec0f17ee604826f4ba919c54de51e084b4e92af42ac`
- P-521: [49e53122](https://mempool.shrincsnet.com/tx/49e53122e290e085f7e80ee61190c63f3adf257d51adb03589733b6daab04c0c) `42819510bb0c964cb32b7cc35400e7a201981ce3fff775673db56b95ac43324577e24174475d732a9d06aa4ea9acc01e30869669705be6cb978a28c2417d96238ba875ac`
- P-521+tripwire: [7c87a5b3](https://mempool.shrincsnet.com/tx/7c87a5b3d8d63f2d356cb88d6da7cedf8faf028d6a007e27978957cb4580da7b) `0e74726970776972653a502d3532317542018739aac95282b9c8737d6a8d33b192f3a366a3de058943605fed9882f8ac524dda5f7c928eafe796dc05b83e3b6d7022621b7486de270bf746c218ee13f6ee0131ac`
- SHRINCS: [ba2cb224](https://mempool.shrincsnet.com/tx/ba2cb224598ced09cca8ae8518813863fd4e414f9fb03e38eb241ae95158036f) `3067fdae21e7eb53adfba07cdd2825e3800a603cea5e443ea6495080f0126ccd69e36374afe43a093d20b94cac7ad52d7fac`

[/details]

There is also a [visual version](https://freestone.miguelmedeiros.dev) where you can open each set.

These tests don't settle what should fire a trigger, or whether this is worth the extra consensus rule. If I got something wrong in the scripts, or you'd like another case tested, please tell me.

-------------------------

MiguelMedeiros | 2026-12-27 15:30:34 UTC | #4

I'm not good with words.
Here is what it does:
https://freestone.miguelmedeiros.dev

https://freestone.miguelmedeiros.dev/media/tv/words.mp4?v=1

-------------------------

moonsettler | 2026-12-27 17:12:53 UTC | #5

[quote="ChiliChilton, post:2, topic:3953"]
1. Tripwire as something “only … a benign ECDLP breaker” would trigger. If a real attacker never triggers it, what does an opted-in leaf gain over simply not reusing addresses?
[/quote]

I think this is the biggest issue with the "Tripwire" idea. It's not that it couldn't be useful, but it is in a strict sense unreliable. And security assumptions building on unreliable blocks is just bad rock instead of bedrock.

On the other hand, there is a way to provide [agency](https://delvingbitcoin.org/t/case-for-vault-in-the-post-quantum-migration-era/4041/4) to users to respond to real attacks involving their coins. Something that is useful **even** when secp256k1 is not meaningfully broken.

So yes, opt-in tripwire is acceptable and not inherently wrong (contracts explicitly consent and handle it), but after a long deliberation I have to question the utility.

-------------------------

dplusplus1024 | 2026-12-27 22:42:15 UTC | #6

Love it! I think the leaf-version level works well. Leaf version 0 has no tripwire. Leaf version 1 could have a k1 tripwire. And leaf version 2 could have both k1 + r1 tripwires.

The tripwire doesn't get triggered by a NUMS-point attack, but by consensus. So ahead of time people need to define what consensus might roughly look like. That's the hard part.

-------------------------

0300dbdd1b | 2026-12-27 23:42:07 UTC | #7

I'd favour an opt-in flag at the `CHECKSIG(MUX)` level as it would allow us to opt-in on a per-key basis rather than a per-leaf basis.

With a leaf-version based approach, the number of leaf versions needed to cover all possible tripwire combinations grows exponentially with the number of supported signature schemes while still not offering the same granularity as a per-key flag.

-------------------------

moonsettler | 2026-12-28 00:54:59 UTC | #8

[quote="dplusplus1024, post:6, topic:3953"]
The tripwire doesn’t get triggered by a NUMS-point attack, but by consensus.
[/quote]

Agreed. We are most likely talking about a soft fork activation. That requires coordination even if the content is not controversial / pre-agreed upon. That takes time. There will be a disagreement over if it's truly necessary. This predicts a window of time where people relying on Tripwire are still very much vulnerable exactly like the people not opting in.

-------------------------

dplusplus1024 | 2026-12-28 03:43:31 UTC | #9

I think it makes sense that a Tripwire user would be opting to err on the side of caution.

If you want to be able to spend your UTXOs cheaply until the last minute, or even after a break, then you wouldn't be the right target audience for Tripwire at all.

If you do want Tripwire, you're saying: yes, turn this off for me as soon as the attack is no longer galactic (i.e., able to be performed by a mere mortal, even if it requires a nation-state budget). Or if it's even headed in that direction - break glass.

I think if that is the general vibe agreed upon now, then deciding when to trip the wires becomes a lot less contentious in the future. It could still be muddy, but in my view, it's worth at least planning for the happy path.

-------------------------

shafemtol | 2026-12-28 12:23:43 UTC | #10

[quote="MiguelMedeiros, post:1, topic:3953"]
3. Does an opt-in Tripwire still help if an attacker never triggers it?
[/quote]

As I pointed out in the Stonehedge [rationale](https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838#p-11028-why-trigger-from-a-separate-proof-and-not-automatically-from-a-transaction-with-an-exposed-nums-key-why-the-additional-tweak-value-7) and as originally [noted](https://gnusha.org/pi/bitcoindev/aj9SkwXqdRbuVZxH@erisian.com.au/) by @ajtowns, for 256k1, a tripwire mechanism based on a detached proof can also be triggered if an attacker targets Taproot coins with a disabled key path. It does require the victim to publish proof that the key path was based on a NUMS. The main effect is likely that attackers will spare Taproot addresses that they haven't seen a key-path spend from earlier. Similar traps could be made for P2PK outputs (although then the funds are unspendable until stolen by an attacker) and for P2MR where a leaf with a secretly-NUMS p256k1 key is somehow leaked.

As others have pointed out, a tripwire activation may instead happen by a soft fork. Until then, the proof-based trigger establishes an expectation that the tripwire will _eventually_ activate once a practical attack on the curve is demonstrated. 

One reason I haven't mentioned for Stonehedge over an explicit opt-in is that it reduces the wallet fingerprint: Whether you intend to use the override key or included one at all is not visible until the override mechanism is actually used.

In its simplest form an override spend would require an extra ~8 vB, which some users may find unattractive if they don't want a tripwire at all. An override spend can be made just as cheap as a normal spend at the cost of some extra consensus code that would be shared with for example a [public key recovery](https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603) mechanism.

-------------------------

moonsettler | 2026-12-28 13:57:27 UTC | #11

[quote="dplusplus1024, post:9, topic:3953"]
I think it makes sense that a Tripwire user would be opting to err on the side of caution.
[/quote]

Agreed. Only, speaking for myself, erring on the side of caution would be adding a hash-lock gate to the EC only spends and avoid address reuse (or a covenant solution if available). Because that is what would minimize my exposure the most.

I would assume people will get their xpubs and wallet details exposed without knowing. That alone makes the exposure to vulnerability way longer than what is "comfortable". Then factor in the possible delay in consensus activation of the Tripwire...

The greatest possible benefit of a tripwire would have been the ability to retire support for deprecated signature schemes and clean up the code base. But that does not seem realistic anyhow, and also does not work with opt-in.

-------------------------

zkchesterton | 2026-12-28 19:41:09 UTC | #12

As a concept I would support this over Waystone and I don't have any preference for / against this relative to Hashstone. If this is what it takes to reach consensus I'm game.

-------------------------

MiguelMedeiros | 2026-12-31 18:36:50 UTC | #13

I got your hash-lock idea wrong in my last video, sorry about that. So I built it, to be sure I get it now: `[k1 + hash lock] | [k1 + SHRINCS]`

Here is a spend on SHRINCSnet: https://mempool.shrincsnet.com/tx/e9f853c0c7aefed529ee95cf2e00a87a2edbc0a00b9dd6491eeabb078a1db36e

With the k1 key but no preimage, the node refuses it. It adds 68 witness bytes with SHA256 and a 32-byte preimage. You wrote +52: did you have something smaller in mind?

Is this what you meant?

-------------------------

