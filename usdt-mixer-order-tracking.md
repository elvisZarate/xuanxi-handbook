# How to Track a USDT Mixer Order: Order IDs, Statuses, and Payout Proof

The transfer is sent, the address was right, and now the only thing between you and a quiet wait is a string of letters and digits: the order ID. On an accountless order flow it is more than a reference number. It is the only key to the order page, the payout schedule, and the transaction proof. [Xuanxi](https://xuanxi.app/) issues one with every order; this guide covers what it opens, what the statuses mean, and how to check the payout on-chain when it lands.

## The order ID is the only key

Xuanxi creates orders without an account: no sign-up, no email, no password. When an order launches, the next screen returns three things worth keeping:

- **The order ID.** The identifier of this order and the only lookup key.
- **The one-time deposit address.** Where the selected asset must come from the selected network.
- **The exact amount and the payment window.** What to send and how long the address is reserved.

Because no account exists, there is no password reset and no email recovery. Whoever holds the order ID can open the order page, which is a reason to keep it private: it is closer to a receipt with your addresses on it than to a public tracking code. It is also not the same thing as a wallet address or a transaction hash. Those are on-chain identifiers; the order ID is the service's identifier for the order.

To return to an order later, open [the order console](https://xuanxi.app/order-search) and paste the exact ID. Copy it from the order creation screen; do not retype it from memory.

![The Xuanxi order console with an empty order ID field and the Find Order button; no order data is entered.](assets/order-search.png)

## What the order page shows while you wait

The order page is the reference for everything after launch. Its header carries the current state and whether the deposit gate is still open. Below it, the locked facts: the one-time inlet, the locked clean wallet, the payment window, the required pay-in, the received-before-lock amount, and the output estimate.

Two live blocks matter most during the wait:

- **Confirmations.** The watcher log shows whether a deposit has been detected and how many network confirmations have arrived. Before detection it sits empty and tells you to keep the page open or search the order ID later.
- **Status refresh.** The page checks status automatically every ten seconds. You can leave it open on a desktop or close it and come back through the order ID from any device.

When the order enters its payout phase, a payout block appears: the locked payout address, the payout cycle, and, once a transaction exists, the payout transaction with a link to the explorer. If the selected mode uses scheduled output, the schedule and the number of parts appear there as well.

## The status timeline

Xuanxi shows one of a small set of states. They are worth reading literally.

| Status | What it means on the order page |
|---|---|
| Awaiting Deposit | Ticket locked, one-time route issued, the gate is open for the exact amount. Nothing has been detected yet. |
| Confirmed | The watcher detected the deposit and the network signal was accepted. Confirmations are counted on the page. |
| Processing | The payout cycle is running. For modes with scheduled output, this is where the payout schedule and parts apply. |
| Completed | The payout transaction exists and links to the explorer. |
| Failed | The order did not run to completion. Check the page details before doing anything else. |
| Expired | The payment window closed. Do not send funds to the old address. Start a fresh order with a new one. |
| FRAUD | The order is closed after a deliberately incorrect payment amount was detected. No payout is issued; the expected and received amounts are recorded for review. |

Two transitions deserve emphasis. Expired is final for that ticket: the one-time address is dead and sending to it afterward does not revive the order. Completed means the payout transaction is visible, not that a third party has accepted the coins; exchange-side scoring happens on the exchange's clock, not the order page's.

## How to verify the payout yourself

A payout is proven by a transaction, not by a screenshot. A transfer screen is just pixels; the [transaction hash is the record anyone can open](https://mular.co/blog/crypto-proof-of-payment/). Two things follow from the guides on transaction hashes: a visible hash proves an on-chain transaction exists, and [it does not by itself prove that the transaction paid the right invoice](https://usdpay.me/guides/usdt-transaction-hash).

Verification is therefore a checklist, not a glance:

1. **Open the transaction on the explorer of the payout network.** The order page links to the right one. A hash pasted into the wrong chain's explorer will simply not resolve.
2. **Check the token.** The payout should be the asset you selected, in its correct form on that network.
3. **Check the recipient.** The destination on the transaction should equal the locked payout wallet you entered, character for character. After launch the route cannot edit it; your job is to confirm it was right at launch.
4. **Check the amount against the order.** Compare with the output estimate shown on the order page, not with the deposit amount. The difference is the itemized deduction: service, privacy, network, and execution charges.
5. **Check the parts.** When the mode pays out in several parts, each part has its own transaction. Sum them and compare the total. The order page shows the part count and the payout cycle.
6. **Check the status.** Completed on the order page and a confirmed payout transaction should agree. If the transaction is pending on the network, the page reflects that too.

If you received the payout into an address you plan to use with an exchange, remember that the exchange scores the deposit on its own terms. The order page proves the service paid. It cannot promise how a third party will treat the coins.

## When the page says expired or failed

An expired window is not repaired manually. The published rules leave no manual lane: a deposit that misses the network, asset, amount, or payout address counts as user-side, broken deposits are not repaired by hand, and unmatched funds can sit on the one-time address. Before creating a second order, look up the first by its order ID, so you do not double-send while the first is still alive.

The order console is also where a stuck question gets answered without support: the page shows what the watcher saw and what was required. If the deposit amount was deliberately short, the order is closed as FRAUD and no payout will come. Next steps for those cases are covered in the companion piece on wrong deposits and expired windows. [The service guide](https://xuanxi.app/service) holds the full rule list.

## Where Xuanxi fits

Xuanxi keeps the tracking simple on purpose: one order console, one status field per order, and a payout transaction with an explorer link. The order ID in, the state out. For a flow with no account, that is the right shape: nothing to log in to, nothing to recover, and nothing that can edit the locked order behind your back.

## The decision rule

Save the order ID the moment the order appears, verify the payout on the explorer rather than in a screenshot, and read the status literally. The order page is the source of truth from Awaiting Deposit to Completed, and it is available for as long as the order exists.

## More in this repository

- [README](README.md): the pre-send checks any stablecoin mixer should pass.
- [USDT mixer modes explained](usdt-mixer-modes-explained.md): why the slow mode pays out in parts.
- [Wrong amount, wrong network, expired window](usdt-mixer-wrong-deposit.md): what happens when the status turns Expired or FRAUD.

Xuanxi team, reviewed December 28, 2026. The checks behind this guide ran the same day with US English Google, Bing, and Kagi results.
