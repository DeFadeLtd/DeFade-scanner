# The modules

DEFADE runs 36 modules, on every chain it supports. This page explains what each one shows and how to read it. The [README](../README.md#the-verdict) explains how the findings add up to the verdict.

A free account gets the 7 core modules on every scan: Red Flag Score, Holder Distribution, Liquidity Analysis, Token Lifecycle, Top Holder History, Exit Liquidity and Notable Holders. Contract Safety also runs in a free scan on the EVM chains. Bronze, Silver and Gold unlock every module.

- [Who holds it](#who-holds-it)
- [How it launched](#how-it-launched)
- [Who is behind the wallets](#who-is-behind-the-wallets)
- [What the dev did](#what-the-dev-did)
- [Can you get out](#can-you-get-out)
- [What it adds up to](#what-it-adds-up-to)
- [Reading a scan well](#reading-a-scan-well)

---

## Who holds it

**Holder Distribution.** The top holders and their share of supply. Pools, burn addresses, lockers, exchange wallets and contracts are labelled, so a pool or a locker is never mistaken for a whale. Read the top 5, 10 and 20 together: one large holder is a risk, and twenty mid-sized holders who turn out to be one person are a bigger one.

**Whale Alert.** Which wallets are big enough to move the price on their own, and what share each one controls. Ask what happens if the top one leaves.

**Top Holder History.** How the top holders' positions have changed over time, each one labelled accumulating, distributing, holding or new. Quiet distribution shows up here before it shows up on the price chart.

**Bubble Map.** The holder base as a picture: one bubble per wallet, sized by holding, with lines where wallets are connected. Scattered, unconnected bubbles are a real crowd. A tight web of linked bubbles holding most of the supply is one group.

**Connections.** Who funded whom, on one map: the deployer, the wallets behind the buyers, the groups they form and what each one holds now. Red groups are flagged, amber ones are to watch, and grey wallets hold nothing now. A red line from the deployer, or a dashed line from one funder into another group, is the link the token tried to hide.

**Holder Overlap.** What else this token's top holders hold, for up to three tokens at once. A heavy overlap with one other token often means the same group is running both.

**Wallet Overlap.** Enter two or three tokens and see the wallets their top holders have in common. A handful of wallets sitting on top of every token you entered is the same-operator signal.

**Notable Holders.** Known traders and influencer wallets among the holders, from a curated wallet list. A row is tagged **received from the dev** when the dev sent that wallet its tokens, or **sent, not bought** when it never bought its position, so a gifted bag never reads as a buy.

## How it launched

**Bundle Detection.** Coordinated buying at launch: wallets that bought in the same block or slot, from shared funders, or in identical amounts. DEFADE reads the launch itself and then the hours after it, for groups that bought later.

- **Bundled at launch** is the share of supply the groups took. Every other card that mentions bundling repeats this one figure. When the groups' buys add up to more than the whole supply, the figure is the most they held at one time, so no card ever reads "100% bundled".
- **Bundled now** (or **Still held**) is what the groups hold today.
- **Transferred, unsold** is what the groups sent to other wallets, less what those wallets have since sold, still hold, or sent back. It never exceeds the supply or the bundled figure.
- When a meaningful part of the bundled supply was bought after the launch window, the label says so.
- **Linked holders** are holders whose money traces back to the bundles, counted in Bundled now. An exchange or a bridge never links anyone.

**Historical Bundles.** The same reading over the token's later life, for groups that formed after launch.

**Token Snipers.** Wallets that bought in the first two minutes, and what they still hold. The risk level depends on the share the snipers still control, counting what they hold, moved and rotated.

**Fee Fingerprint.** Wallets that paid an identical, unusual fee setting (on Solana the compute-unit price or Jito tip, on EVM the priority fee or gas price), which usually means one bot configuration. It links wallets; it never counts as bundled supply on its own.

**Terminal.** Which bots and apps the top wallets trade through, named and labelled on every module, with a live feed of the token's trades.

## Who is behind the wallets

**Fresh Wallet Detection.** How old each top holder's wallet was when the token launched and whether it is holding, sold, or passed its tokens on. The **virgin check** goes further: an older wallet whose first token trade ever is this one is flagged too, whatever its age. Fresh holders are linked to the bundles the same way Bundle Detection links its holders.

**Funding Origin.** The top 100 holders traced back, over several hops, to where their money came from: exchanges grouped by KYC tier, swap services, bridges and mixers. The card names the pattern, from broad retail funding to majority no-KYC or mixer-linked funding, and says when too few holders could be traced to be sure.

**Sybil Band Clustering.** Holders funded from the same private wallet are collapsed into one band, with the supply that band controls. **Operator memory** recognises a funder that seeded bands on earlier launches, even after the wallets have been rotated.

**Holder Network.** The insider map: transfers and shared funders between the top holders, drawn as a graph. Dense clusters are the finding, above all one wired back to the deployer. If not every holder could be read, the card says so: a partial scan with no links is not a clean token.

**Cross-Funding Graph.** Whether the top holders funded each other before the launch.

**Copy Trading Detection.** Wallets mirroring each other's trades on this token. That can be a crowd following one good wallet, or one operator running many; the funding and clustering modules tell which.

## What the dev did

**Dev Wallet Tracker.** What the creator did with their supply: still holding, sold, or moved to other wallets. Creating the pool or locking tokens is not counted as moving them.

**Deployer Reputation.** Every token the deployer launched, how many survived, and its rug history. A rugger who launches every token from a new wallet starts with a clean record, so the card also reads the wallet that funded the deployer: what that funder launched, what the other deployers it funded launched, and how each one ended. A deployer known as an influencer is named, with its X handle.

**Launch Operator.** Who really paid for the launch. An operator can launch from a new wallet each time, so the deployer's own record looks clean, but the money does not. This follows the coin that paid for the launch back to the wallets behind it, then reads every token those wallets launched, and how each one ended. Exchanges and other services are never followed.

**Exit Playbook.** How the earlier launches by the same deployer, the same funders or the same bundle wallets played out, and where this token is on that clock now. Each earlier launch that reached a market is replayed from its one-minute candles: how high it went, how long that took, and how fast it fell after the top. The tiles put this token's age and market cap against their usual peak. It is a record of what these hands did before, not a forecast: a first launch has no record, which is not the same as a clean one.

**Wallet Profiler.** Any holder's trades, win rate, PnL and history, one click from the holder list.

**Token Lifecycle.** What has happened to the token since it was created, on a timeline. Age is context for everything else: a concentrated holder base on a two-year-old token is normal, and the same picture two hours after launch is not.

## Can you get out

**Liquidity Analysis.** Pool depth, and whether the liquidity is burned, locked or free to pull, including position-based v3 and v4 pools. Its **Dump Impact** line says what happens if the largest operator (a bundle group, a sybil band or a known bundler fleet) sold its whole position into the pool: how far the price would fall and how much they would take out.

**Exit Liquidity Calculator.** The price impact of selling $100 up to $100,000 into the pool, rated from safe to severe, and the largest sell that stays reasonable. Read its **Sell Check** first: it says whether a sell goes through at all and what the token takes in tax. On the EVM chains a buy and a sell are simulated against the token's own pool, with nothing traded; on Solana it reads the sell rules the mint states. It answers `SELLABLE`, `HIGH TAX`, `SELL TRAP` or `CAN'T SELL`, or `CAN BE BLOCKED` on Solana when the mint can stop transfers. `NOT TESTED` means there was no pool to try, never that it passed.

**Insider Profit Pressure.** What the bundles and the snipers paid for their tokens, against today's market cap: the multiple they sit on, the market cap they break even at, and what selling what they still hold into today's pool would bring them. A group sitting at 20x with most of its bag still held has every reason to sell into the next leg up.

**Position Stress Test.** Pick a buy size. Each row sells it after someone else sells first (the biggest operator, the bundles, the snipers or the dev): what your buy comes back as, the loss, and the new buying it would take to get your money back. **Largest buy within 10%** is the most you could put in and still get out with a loss under 10% if the worst row's sellers go first; "none" means their sale alone costs more than that.

**Contract Safety** (EVM). Owner, mint and tax controls that are still live on the contract. On Solana, mint and freeze authority are part of the base scan.

## What it adds up to

**Red Flag Score.** Every finding above, weighed into one score from 0 to 100. The [README](../README.md#the-verdict) explains the tiers and the bands.

**Signal Fusion.** The holders flagged by two or more independent modules, for example a fresh wallet that is also in a bundle and an insider band. Agreement between modules weighs more than any single signal.

**Wallet Reputation.** Wallets seen on tokens that later died. It fires before the wallet does anything on this token. Signal Fusion and Wallet Reputation are read out together in the Wallet Intelligence card.

**Smart Money Tracker** and **Smart Money Signals.** Profitable wallets among the holders, and what they are buying now.

**Social Sentiment Timeline.** How much the token is talked about on X, whether the posts read bullish or bearish, and how that has moved. Context, never evidence: it does not feed the score.

The scan header also shows the token's website and social accounts as published, and its X community account with its age.

---

## Reading a scan well

- **Read the findings, not just the number.** The score weighs what is present today; the findings under it say what that is.
- **Check the status line.** `FINAL SCORE` means every check the score reads has reported. `INCOMPLETE SCORE` names the checks that could not be fully read, and `PARTIAL` counts the ones that did not answer: scan again to retry them.
- **Look for agreement.** One signal can have an innocent reason. The same wallets turning up in bundles, fresh wallets and a sybil band rarely do.
- **Trust the gaps.** When a module couldn't read something, the card says so. DEFADE does not fill a gap with a guess, so a missing figure is a missing figure, not a clean one.
