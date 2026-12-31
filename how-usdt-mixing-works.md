# How USDT Mixing Works: What the Chain Records and What a Mixer Changes

USDT moves in the open. Every transfer on TRON, Ethereum, or BNB Chain writes two addresses and a number into a public ledger, and if both addresses belong to you, any observer can connect them without effort. Mixing is the attempt to route a payout so the receiving end does not connect to the deposit by a public edge. [Xuanxi](https://xuanxi.app/) is a service built on that order flow. The mechanics come first: what the ledger actually shows, what analysis can infer from it, and what a mixer can change about either.

Xuanxi publishes this explainer itself, so read its account of its own service as the operator speaking.

## What a USDT transfer publishes

A transfer of USDT on TRON (TRC20), Ethereum (ERC20), or BNB Chain (BEP20) is a token movement inside a contract that records, at minimum, the sender, the recipient, the amount, and a timestamp. That record is permanent and readable by anyone with an explorer. The chain does not know your name. It does not need to. Your wallet does.

Two private ledgers usually sit at the ends. The exchange you withdrew from knows which account ordered the withdrawal to which address, and the exchange you eventually deposit into will attach its own records to whatever address arrives. A public transfer becomes identifying the moment either end touches a platform with identity checks. This is why "my wallet is just random hex" is not a privacy position.

The issuer is another party with standing. Tether controls the USDT contract and keeps a blacklist. After Tether calls `addBlackList` to freeze an address, it can call `destroyBlackFunds` to burn the frozen balance permanently. [BlockSec's explanation of the burn function](https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained) traces both calls in the deployed contract, and its 2025 blacklist analysis put about $698 million of destroyed USDT against roughly $1.26 billion frozen across Ethereum and Tron in that year. BlockSec frames that as a same-period flow ratio of about 55.6%, not the fate of one year's frozen cohort, and notes that a burn clears the balance at that address while Ethereum's recovery path lets Tether reissue replacement USDT to an approved recipient. Circle keeps a comparable blacklist over USDC. A mixer moves tokens; it does not remove the entity that issues them.

## Taint analysis, without the mystique

Investigators rarely ask "who owns this coin". They ask how much of a balance is "dirty", where dirt came from, and how far the estimate holds. That practice is taint analysis: attributing the character of funds to units of a balance as they move. [BlockSec's walkthrough of taint analysis](https://blocksec.com/blog/taint-analysis-crypto) names the three standard methods:

- **Poison.** Every output of a transaction with any tainted input is marked fully tainted, clean money included. In the source's worked example, a wallet receives 3,000 USDT from a scam victim and 7,000 from ordinary trading, so it holds 10,000; when it sends 9,000 out, Poison marks the entire 9,000 dirty. It is the least precise rule, a blunt baseline that inflates the dirty pool.
- **Haircut.** Taint spreads proportionally: in the same example the tainted share of the wallet is 3,000 of 10,000, or 30 percent, so 2,700 of the outgoing 9,000 is counted tainted and 6,300 clean. It preserves the dirty total instead of inflating it, but smears taint across many addresses, which turns noisy on long chains; the source keeps it for exploratory analysis across many addresses.
- **FIFO.** Units are treated in order: the oldest coin leaves first. In the same overview it gives the most precise, least noisy trace and is the method of choice for a defensible blacklist or an evidence-grade report.

Each method is a model, not a measurement. The same source notes where the models struggle: a mixer deliberately breaks the link between deposits and withdrawals, so taint has to be re-established with statistics instead of direct tracing; high transaction volume spreads the estimate until it stops meaning much; and a bridge forces the trace to continue on another ledger. In practice, analysts add heuristics that group addresses and transactions: shared spending behavior, reuse of an address, identical amounts, tight timing. A payout that mirrors a deposit on several of those axes hands them an easy guess even when no contract ties the two ends together.

## Six kinds of mixing, and where stablecoins sit

[Elliptic sorts mixers into six families](https://www.elliptic.co/insights/types-of-crypto-mixers/): centralized Bitcoin mixers that pay out through chains of fresh addresses; centralized altcoin mixers that route funds through DeFi; nested "laundering as a service" providers that make funds look like exchange withdrawals; CoinJoin, which merges several users into one Bitcoin transaction; shielded transaction wallets, where a shielded version of the asset is transferred privately and un-shielded back to the public blockchain; and smart contract mixers that return an asset from a shared pool.

Stablecoins were historically rare on the list. Launderers tended to break a trace in Bitcoin or Ether first and swap to stablecoins later. Elliptic's December 2026 report puts direct stablecoin inflows above $380 million for the February to August 2026 window, counted across smart contract mixers and shielded wallets. Railgun alone received over $200 million in stablecoins in that window, split roughly evenly between USDT and USDC, with a further $24 million in DAI. Tornado Cash took in nearly $80 million in stablecoins, mostly DAI, a token no issuer can freeze. USDC dominated Privacy Cash, a smart contract mixer that screens deposits before accepting them. Elliptic keeps that in proportion: incoming illicit exposure for shielded wallets stayed below 0.4% over the window, and the report describes those flows as currently mostly licit. It also warns that cutting off every asset with mixer exposure could go too far, since most of that volume is legitimate. The pattern says the two questions that matter for a stablecoin are distinct: who breaks the on-chain link, and who can still freeze the token.

For USDT and USDC on TRON and EVM networks, an individual user meets two practical shapes. Smart contract systems pool assets and pay from a shared contract. Custodial, order-based mixers take a deposit to a one-time address, pay out from their own side, and show you the route before you send. Xuanxi belongs to the second shape.

## What an order-based mixer changes

The order of operations is the whole product. On Xuanxi you pick the asset, the entry network (the side the site calls the dirty side), the clean payout route, then the mode, the amount, and the payout wallet. The review screen lays out the locked route, the amount you will send, the estimated receive, the total fees with their parts, and the mode's timing band. You launch the order, and the one-time deposit address and payment window appear; the order page restates the exact amount. The route, wallet, amount, and mode stop being editable. [The service guide](https://xuanxi.app/service) spells out the same sequence, including the rules that make it binding.

Look at what each piece does to the trail in the diagram below.

![Diagram of the stated flow: a deposit leaves the sending wallet to a one-time address; after a delay, the payout arrives from a separate source; as the service states, no public transaction connects the deposit address to the payout address.](assets/trail-break.svg)

- **A one-time deposit address** is issued for this order only. It is not your wallet address, and it is not reused for a second order.
- **An exact amount** makes the deposit uniquely matchable for the service and harder to fold into mass transfers.
- **The chosen wait** separates the deposit time from the payout time. On the slowest mode the wait runs into hours.
- **A split payout** breaks the single-amount mirror. The payout schedule and the number of parts appear on the order page when the selected mode uses them.
- **A locked route** means the payout destination you reviewed cannot be edited after launch.

What the service says happens next: a payout from its own execution side to the wallet you named, with no public transfer line pointing from the deposit address to it. The internal routing is not observable from outside, and the chain still records both events. That sentence is the claimed version of "clean".

## What it does not change

Three boundaries stay where they were before the order existed.

**The ledger stays public.** The deposit exists, the payout exists, and each can be read. Analysis becomes a guessing game about correlation, not a proof of independence. Amounts that match, times that line up, or a payout address reused across orders all firm up a guess.

**Third parties keep their own rules.** A centralized exchange scores incoming deposits with its own tools and can ask questions no mixer controls. Receiving coins from a mixer does not lower that score; it is often the reason the score moves.

**The issuer keeps its powers.** A frozen or blacklisted address stays frozen whether its USDT arrived directly or after several hops, and USDC can be blocked by Circle the same way.

And one boundary is legal, not technical. Rules on mixers and on handling proceeds of crime differ by jurisdiction. What you do with the service is your decision and your exposure.

## What "clean payout" should mean in practice

Across the category, "clean" is a marketing word. In an order-based flow it can be pinned to concrete mechanics: the payout comes from the service's own execution side, the deposit goes to a one-time address that is never reused, the route is locked before payment, and the payout can be followed by order ID and checked on an explorer. Xuanxi's own positioning is blunter than most: kill the dirty trail, no blind sends, no reused trail. Treat the slogan as the claim, then check the mechanics. The site's stated policy of "No logs" belongs to the same category: a commitment written by the operator, not an external measurement.

A mixer cannot turn a stablecoin into an anonymous instrument, and any service telling you otherwise is selling something it cannot deliver. What it can do is remove the direct public link between the wallet you send from and the wallet you get paid to, and show you exactly how before the money moves.

## Where to go next

The order flow above is the part worth judging in any service: what is locked, what is shown before payment, and what happens when something goes wrong. The companion pieces cover the tradeoffs in detail.

## Other pages in this repository

- [README](README.md): six checks for judging a stablecoin mixer before money moves.
- [USDT mixer modes explained](usdt-mixer-modes-explained.md): how Flash, Balanced, and Undetectable differ in practice.
- [Tracking a USDT mixer order](usdt-mixer-order-tracking.md): what the order ID unlocks after the deposit.

Chinese edition: [USDT 混币原理](zh/how-usdt-mixing-works.md)

A Xuanxi team page. Last updated December 31, 2026.
