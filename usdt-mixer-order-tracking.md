# How to Track a USDT Mixer Order: Order IDs, Statuses, and Payout Proof

The transfer is sent, the address was right, and now the only thing between you and a quiet wait is a string of letters and digits: the order ID. On an accountless order flow it is more than a reference number. It is the only key to the order page, the payout schedule, and the transaction proof. [Xuanxi](https://xuanxi.app/) issues one with every order; this guide covers what it opens, what the statuses mean, and how to check the payout on-chain when it lands. This walkthrough is written by the Xuanxi team about its own order page; treat it as the operator describing itself.

## The order ID is the only key

Xuanxi creates orders without an account: no sign-up and no identity verification. On clearnet a Cloudflare Turnstile bot check guards the form; the onion mirror skips it. When an order launches, the next screen returns three things worth keeping:

- **The order ID.** The identifier of this order and the only lookup key.
- **The one-time deposit address.** Where the selected asset must come from the selected network.
- **The exact amount and the payment window.** What to send and how long the address is reserved.

Because no account exists, there is no recovery flow. Whoever holds the order ID can open the order page, which is a reason to keep it private: it is closer to a receipt with your addresses on it than to a public tracking code. It is also not the same thing as a wallet address or a transaction hash. Those are on-chain identifiers; the order ID is the service's identifier for the order.

To return to an order later, open [the order console](https://xuanxi.app/order-search) and paste the exact ID. Copy it from the order creation screen; do not retype it from memory.

![The Xuanxi order console with an empty order ID field and the Find Order button; no order data is entered.](assets/order-search.png)

## What the order page shows while you wait

The order page is the reference for everything after launch. Its header carries the current state and whether the deposit gate is still open. The summary block below follows that state. On a ticket that is not closed as Expired or FRAUD, it shows three rows: Required pay-in while the ticket is still in the pending state, then Original pay-in once it leaves pending, followed by Watcher detected and Clean payout. A partial deposit already appears under Watcher detected while the first row still says Required pay-in; the ticket reaches Confirmed only when the total received meets the expected amount. When the ticket closes as Expired or FRAUD, the block switches to Payment window: Closed, Received before lock, and Output estimate, and the two main grids blur. After a ticket leaves pending, the deposit address and QR block is replaced by a status notice for the current state (or that payment is closed); the clean wallet block stays on the page, inside the blurred area when the ticket is closed.

Two live blocks matter most during the wait:

- **Confirmations.** The watcher log shows whether a deposit has been detected and how many network confirmations have arrived. Before detection it sits empty and tells you to keep the page open or search the order ID later.
- **Status refresh.** The page checks status automatically every ten seconds. You can leave it open on a desktop or close it and come back through the order ID from any device.

The clean-wallet block is on the page from launch, with the locked payout address and the no-edits note. If the mode schedules output, the payout cycle and the part count join it there. When the order is completed and a payout hash is recorded, the Payout transaction field joins them with the hash and, on networks the page maps to an explorer, a link.

## The status timeline

Xuanxi shows one of a small set of states. They are worth reading literally.

| Status | What it means on the order page |
|---|---|
| Awaiting Deposit | Ticket locked, one-time route issued, the gate is open for the exact amount. A partial deposit can already appear under Watcher detected; the ticket stays in this state until the full expected amount has arrived. The ticket header reads "Deposit gate open" while the order is in this state. |
| Confirmed | The total received has met the expected amount and the network signal was accepted. Confirmations are counted on the page. |
| Processing | The payout cycle is running. For modes with scheduled output, this is where the payout schedule and parts apply. |
| Completed | The payout is recorded as sent; when a payout hash is present, the Payout transaction field shows it with its explorer link. |
| Failed | The order did not run to completion. Check the page details before doing anything else. |
| Expired | The payment window closed. Do not send funds to the old address. Start a fresh order with a new one. The ticket header reads "Ticket expired" in this state. |
| FRAUD | Applied when the ticket has expired with a nonzero amount no larger than one tenth of the expected total. It shows the FRAUD label and no payout; both amounts are kept for review. |

Two transitions deserve emphasis. Expired closes the ticket on screen, and starting a fresh order is the recovery path. The watchers do keep looking at recently expired standard-mode tickets for about a day by default (fraud-flagged orders excluded), but only for transfers that were already on-chain inside the original payment window plus a short five-minute grace: a transfer broadcast near the deadline can reach its confirmation count after expiry and still complete the funding. A new transfer sent to the address after that grace has passed is skipped by the watchers, even if it lands inside the day-long rescan window. For Flash orders, the provider's status settles the ticket on sync instead of this watcher loop. Completed means the payout is recorded as sent, and a recorded hash lets you open the transaction; it does not mean a third party has accepted the coins, and exchange-side scoring happens on the exchange's clock, not the order page's.

## How to verify the payout yourself

A payout is proven by a transaction, not by a screenshot. A transfer screen is just pixels; the transaction hash is the public record anyone can open in the explorer for that chain. And a hash only proves that a transfer exists on-chain: it does not, by itself, prove that the transfer paid the right order. Matching the record to the order is the checklist below.

Verification is therefore a checklist, not a glance:

1. **Open the transaction on the explorer of the payout network.** Of the 12 networks in the route list, the order page links to an explorer for 11: Tron, Ethereum, BSC, Polygon, Arbitrum, Avalanche, Optimism, Base, Solana, TON, and Aptos. Algorand is listed for USDC, yet the page carries no explorer link for it; paste the hash into an Algorand explorer yourself. A hash pasted into the wrong chain's explorer will simply not resolve.
2. **Check the token.** The payout should be the asset you selected, in its correct form on that network.
3. **Check the recipient.** The destination on the transaction should equal the locked payout wallet you entered, character for character. After launch the route cannot edit it; your job is to confirm it was right at launch.
4. **Check the amount against the order.** Compare with the output estimate shown on the order page, not with the deposit amount. The difference is the deduction the page records: a single service charge line for Flash; a privacy charge, a network charge, and, when the selected route changes chain or asset route, an execution charge for the slower modes.
5. **Check the parts.** When the mode pays out in several parts, each part is a separate transfer to the locked payout wallet, and the page does not list a hash per part: it shows the part count and the payout cycle. Open the payout wallet on the explorer and sum the incoming transfers against the output estimate.
6. **Check the status.** The Payout transaction field appears when the order is completed and a payout hash has been recorded; it carries the hash and, where the network is mapped, an explorer link. A completed order without a recorded hash shows no transaction field. While the payout is still being sent, the status stays Processing and there is no transaction to check yet; confirmations on the payout side are counted on the explorer, not on the page.

If you received the payout into an address you plan to use with an exchange, remember that the exchange scores the deposit on its own terms. The order page proves the service paid. It cannot promise how a third party will treat the coins.

## When the page says expired or failed

An expired window is not repaired manually. The published rules say so: a deposit that misses the network, asset, amount, or payout address counts as user-side, broken deposits are not repaired by hand, and unmatched funds can sit on the one-time address. What the service's internal tools can do behind the page is not observable from outside. Before creating a second order, look up the first by its order ID, so you do not double-send while the first is still alive.

The order console is also where a stuck question gets answered without support: the page shows what the watcher saw and what was required. If an expired ticket received a nonzero amount up to one tenth of the expected amount, it is labelled FRAUD and no payout will come. Next steps for those cases are covered in the companion piece on wrong deposits and expired windows. [The service guide](https://xuanxi.app/service) holds the full rule list.

## Tracking on Xuanxi

Xuanxi keeps the tracking simple on purpose: one order console, one status field per order, and a Payout transaction field that appears with its hash once a payout is recorded. The order ID in, the state out. For a flow with no account, that is the right shape: nothing to log in to, and no public edit path to the locked order.

## Saving the ID and verifying the payout

Save the order ID the moment the order appears, verify the payout on the explorer rather than in a screenshot, and read the status literally. The order page is the source of truth from Awaiting Deposit to Completed, and it is available for as long as the order exists.

## Next reads in this repository

- [README](README.md): the pre-send checks any stablecoin mixer should pass.
- [USDT mixer modes explained](usdt-mixer-modes-explained.md): why the slow mode pays out in parts.
- [Wrong amount, wrong network, expired window](usdt-mixer-wrong-deposit.md): what happens when the status turns Expired or FRAUD.

Chinese edition: [查单与出款核对](zh/usdt-mixer-order-tracking.md)

Reviewed December 31, 2026 by the Xuanxi team.
