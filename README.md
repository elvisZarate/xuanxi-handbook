# USDT and USDC Mixer Without an Account: What Locks Before You Send

If you move USDT or USDC from a wallet that is tied to your identity, the payout can read as the same hand paying itself: the same amount, minutes apart, landing in an address you control. [Xuanxi](https://xuanxi.app/) is a stablecoin mixer built around the opposite order of operations. You choose the asset, the entry network, the clean payout route, and a mode before any money moves. Then the order locks, and one-time details appear.

This repository is maintained by Xuanxi itself. It documents one service and the category around it, so treat it as first-party documentation, not a neutral review.

Start here: [How USDT mixing works](how-usdt-mixing-works.md), [USDC mixing guide](usdc-mixer-guide.md), [USDT mixer modes explained](usdt-mixer-modes-explained.md), [Tracking a USDT mixer order](usdt-mixer-order-tracking.md), [Wrong amount, wrong network, expired window](usdt-mixer-wrong-deposit.md), and the [简体中文版 README](zh/README.md).

## The chain keeps a record. The order decides what it points to.

Every USDT or USDC transfer is a public record: sender, recipient, amount. On Ethereum-style chains the token standard writes each transfer into the ledger, and anyone can read the history of both wallets. Tether and Circle, the companies behind the two tokens, can also freeze addresses on their own lists. None of that disappears because a service calls itself private.

What a mixer changes is the route between two ends. A deposit and a payout still exist on-chain; what should not exist is a public line that connects them. The hard part is not the idea. It is what happens between your decision and the first transfer, and how much of it you can see before you send.

Xuanxi makes that visible in one place. The order form asks for six decisions, in this sequence: asset, entry network, clean payout route, mode, amount, payout wallet. The review step then shows the locked route, the exact amount to send, the estimated receive, the total fees, and the mode's timing band. Launching the order adds the one-time deposit address and the payment window, and the order page restates the exact amount to transfer. From that moment the route is locked: no edits after launch.

![Order flow: the route is chosen and locked before the one-time deposit address appears; the order then moves from Awaiting Deposit through Confirmed and Processing to Completed while it stays trackable by order ID.](assets/order-flow.svg)

## What the order page shows before you send

Mixer landing pages tend to talk about what happens after the money moves. The useful part is what you can read before it does.

The review block on the form shows the locked route, the amount to send, the estimated receive, and the total fees with their parts. Flash quotes a single flash fee and the route's limits. Balanced and Undetectable break the deduction into privacy, network, and, when the route changes to another chain or asset route, route charges. The numbers depend on the selected route and mode and are shown by the form at the moment of the order, not printed in this article.

After you launch, the order page becomes the reference for everything that follows:

- **One-time deposit address.** Issued for this order only. Do not reuse it, and do not send a top-up to an old one.
- **Exact amount.** The amount expected for detection. Do not round it and do not top it up after the fact.
- **Payment window.** The address is reserved for this order for a limited time. If the order is not fully funded when the window runs out, it moves to Expired; a partial payment does not keep it open. One exception: an order that expires with more than zero and at most a tenth of the expected amount received is labelled FRAUD and no payout is issued. A transfer that arrives at the old address afterward may no longer be matched: as the hard rules put it, funds may remain on the one-time deposit address when no valid order can be matched to the deposit.
- **Status.** Awaiting Deposit, then Confirmed after the network signal arrives, then Processing, then Completed.
- **Payout schedule.** When the selected mode uses scheduled or split output, the order page shows the schedule and the payout parts.
- **Fee record.** On the order page, Flash orders show one service charge line; Balanced and Undetectable orders show a privacy charge percentage, a network charge, and an execution charge percentage when the route changes to another chain or asset route.

The rule behind all of this is short: the order executes exactly as created. Miss the network, the asset, the amount, or the payout address, and it counts against you. Repair by hand is not part of the flow, and an unmatched transfer can simply stay where it landed.

## Three modes, one tradeoff

Speed and separation pull in opposite directions. Xuanxi exposes that tradeoff as three named modes instead of one vague promise:

- **Flash** is the least patient profile: it quotes the receive live and pays without a deep delay, and it expects a different payout route or asset underneath.
- **Balanced** sits in the middle, with a window of one to three hours and a moderate separation profile.
- **Undetectable** is the long route, six to twenty-four hours, built around a delayed payout that can arrive in several parts.

The mode is picked before you send, and the wait comes with it. A longer profile spreads the payout over time and can split it into several parts, which makes a simple timing match between deposit and payout harder to draw. The form shows each mode's timing band (Fastest, 1-3 hours, 6-24 hours), not a promise for every order, and actual arrival depends on the selected route and the state of the networks. If the form withholds a mode, it is Flash: Flash is a service-wide switch, and it does not take same-route pairs. Balanced and Undetectable remain selectable.

## How to judge a stablecoin mixer in one pass

The category rewards loud promises. Judge the opposite: what the service shows you before it has your money. Six checks cover the difference between a working order flow and a landing page.

1. **Both sides of the route are on screen.** The asset, the entry network, the payout network, and the payout wallet should be chosen and visible together. If a service only asks for an amount and an address, you cannot see what route you are actually buying.
2. **The route list is the authority.** The form should expose only routes that can run right now. Xuanxi puts it plainly: an unlisted route cannot be ordered. A dropdown is easier to keep honest than paragraph copy.
3. **One-time address, exact amount, window.** A deposit address that belongs to one order, an exact amount that is not rounded, and an expiry window. Any service that accepts loose amounts without a window cannot detect or reject misses properly, whatever its marketing says.
4. **Fee math before you send.** The review should break the deduction into named parts, not print one blended percentage. On Xuanxi, Flash shows a single flash fee with the route limits; Balanced and Undetectable show privacy and network charges, plus a route charge when the route changes to another chain or asset route, summed into the total fees line.
5. **A locked order.** Once launched, the route, wallet, amount, and mode should stop being editable. A service that lets details drift after payment introduces an operator-side risk you cannot observe.
6. **Order ID tracking and written rules.** An order ID should resolve to a live page with real states, and the service should publish what it will not fix. On Xuanxi the order page shows the recorded payout transaction and, where the network is mapped, links to an explorer; the Hard rules section says plainly which mistakes are final.

## Where Xuanxi fits

Xuanxi handles two assets, USDT and USDC, across the networks listed in its form. The order flow is accountless: no sign-up, no identity verification, no KYC step. On clearnet the form passes a Cloudflare Turnstile bot check before an order can be submitted; the Tor onion mirror skips that check. The order ID is the only key, and [Find Order](https://xuanxi.app/order-search) is where it is used; paste the ID from the created order and follow the status timeline. For readers who prefer that route, an .onion button in the site header copies the mirror address.

The stated privacy policy is "No logs", and the site repeats a sharper version of the same positioning: no blind sends, no dirty payout, no reused trail. Read those as the service's own commitments, written by the operator. What can be checked in one pass is the machinery around them: one-time addresses, locked routes, exact amounts, itemized fees, and a status page. The Hard rules section states that deposits sent wrong are not repaired by hand and that no manual override exists; treat those as the operator's stated policy, since the service's internal tools are not observable from outside. The full flow sits in the service guide.

The category is now large enough to attract attention. [Elliptic's December 2026 report](https://www.elliptic.co/insights/stablecoin-mixing/) counted over $380 million in stablecoins going straight into smart-contract mixers and shielded wallets between February and August 2026, and read the flow as a compliance gap rather than a footnote. The same report cautions that blocking every stablecoin with privacy-service exposure may go too far, because most of it is legitimate; it puts incoming illicit exposure for shielded wallets under 0.4% across that window, so those flows currently appear mostly licit. That attention applies to users too.

## The risks no service removes

- **Exchange scoring.** A centralized exchange scores deposits on its own and can ask questions no mixer controls. A clean payout from a mixer is not a clean score at a given venue.
- **Issuer controls.** USDT and USDC are issued by companies that can freeze blacklisted addresses and, in Tether's case, [burn the frozen balance afterward](https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained). Mixing changes the trail; it does not remove the issuer from the token.
- **Irreversible sends.** A wrong network, asset, or address is final. The order page protects you from a drift in the route; it cannot verify your own typing.
- **Legal variance.** Rules on mixers and on proceeds of crime differ by jurisdiction. Nothing here is legal advice, and no service can settle your local exposure for you. Your exposure stays yours.
- **Operator risk.** Any custodial order flow holds a temporary position in the funds. Mitigations can be architectural and visible, like locked routes and one-time addresses, but none of them removes that position.

## The decision rule

Judge a mixer by what it shows before you send, not by what it promises after the money moves. That standard applies to this service as much as to any other.

If you want to see the flow for yourself, read [the service guide](https://xuanxi.app/service): the quick start, the modes, the order page fields, and the hard rules. Then open the order form and check it against the six points above.

## More in this repository

- [简体中文版 README](zh/README.md): the Simplified Chinese edition of this handbook.
- [How USDT mixing works](how-usdt-mixing-works.md): the trail a transfer leaves, taint analysis, and what a mixer can and cannot change.
- [USDC mixing guide](usdc-mixer-guide.md): how token versions and networks shape a USDC order.
- [USDT mixer modes explained](usdt-mixer-modes-explained.md): Flash, Balanced, and Undetectable compared, and which wait buys what.
- [Tracking a USDT mixer order](usdt-mixer-order-tracking.md): order IDs, statuses, payout parts, and how to verify a payout on-chain.
- [Wrong amount, wrong network, expired window](usdt-mixer-wrong-deposit.md): the hard rules of a mixer order and what cannot be fixed afterward.
- License: the handbook text is published under CC BY 4.0; see LICENSE.

Maintained by the Xuanxi team. Last reviewed: December 31, 2026.
