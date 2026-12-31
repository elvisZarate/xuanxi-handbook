# Wrong Amount, Wrong Network, Expired Window: What a Mixer Order Can and Cannot Fix

In the public flow there is only one moment when you can still change a mixer order: before you launch it. From launch on, the site states, the machine executes the order as created. Xuanxi publishes that as a hard rule, and the rest of its Hard rules section reads like the manual for everything that can go wrong at the deposit step: a wrong network, a wrong asset, a rounded amount, a typo in the payout wallet, a payment that arrives after the window closes. [Xuanxi](https://xuanxi.app/) spells out the consequences. Read them before you need them. The Xuanxi team writes this page about its own rules; take it as the service speaking for itself.

## Paid means locked

An order-based mixer decides everything that matters before money moves: which asset, which entry network, which clean payout route, which payout wallet, how much, and which mode. On Xuanxi all of it is shown in a review step, and launching the order locks it. The order page states the rule in plain words: this ticket keeps the original route, wallet, and amount locked, and no edits are applied after launch.

That design is the product. A single-use deposit address, an exact figure to send, and a fixed payout wallet are what let a watcher match the deposit and a payout routine fire with no human in the middle. The cost of removing the human is that there is no human to ask for an exception. The order page puts it this way: wrong chain, wrong amount, or edited wallet stops the ticket.

## The four user-side failures

The Hard rules section lists four errors and assigns them to the user: wrong network, wrong asset, wrong amount, wrong payout address. Each behaves differently on-chain, and none is repaired by hand.

**Wrong network.** The one-time address belongs to one network. A transfer of the same ticker on another chain does not arrive there in any way the order can use. The tokens stay on the chain you actually used, at the address you sent them to. An address format check would not have saved you: EVM networks share formats, so a valid-looking address proves very little.

**Wrong asset.** USDT and USDC are different tokens, and a USDC transfer to a USDT order's address is a wrong asset even when the dollar value matches. USDT itself exists as several tokens on different chains; the form makes you pick the network for a reason.

**Wrong amount.** The order expects an exact amount for detection, and the site warns against rounding it. The watcher adds up transfers that reach the one-time address inside the order window. Sending less leaves the order short, but a top-up whose transfer lands on-chain before the window closes (or inside the short grace) can bring the total to the expected amount and complete the order: a second transfer is a race against the payment window and grace cutoff, not a repair after that cutoff. Sending more does not make the payout larger: the payout amount was fixed at launch from the expected amount, and once the expected total or more has arrived the order is funded, with the excess adding nothing to the payout.

**Wrong payout address.** The wallet you enter is locked with the route. If it belongs to the wrong network, is mistyped, or is not yours, the payout still goes there. A locked route protects you from drift after launch. It cannot verify that you typed the destination correctly.

For all four, the published rule is the same: it is a user-side failure, broken deposits are not manually repaired, and a transfer that cannot be matched to a valid order may simply remain on the one-time deposit address. The site adds that it does not manually move failed deposits. Read those lines as the operator's stated policy: whether the operator's own staff ever step into an order behind the page is not something an outside reader can check. In the public flow there is no support desk with a reverse button, and a service that quietly offers one for a fee is describing a different and riskier process.

## Expired and far short: the FRAUD label

One case sits apart from the rest. When the payment window closes with a positive amount no greater than a tenth of the expected total received, the service labels the order FRAUD; an expired ticket that received nothing stays a plain Expired. The page headline reads "Deliberate underpayment detected." and the line under it says "This order is closed and no payout will be issued. The expected and received amounts were recorded for review."; the payout block is disabled. A larger partial payment on an expired ticket is flagged for internal review instead of FRAUD; the public ticket page still shows Expired.

The word "deliberate" is the page's headline, not a finding of intent: the trigger is a risk rule for expired tickets that arrived with a positive amount of at most one tenth of the expected total. For the person who simply underpaid, the outcome on a FRAUD ticket is the same: no payout, no manual repair. Read the exact amount twice.

## What happens when the window expires

Every order gets a payment window: the one-time address stays reserved only for a set stretch of time. Once the window closes while the order is not fully funded (after a short grace period), the order moves to Expired, the deposit gate closes, and the page warns you off sending funds to the expired ticket. A partial payment does not keep the ticket open.

The recovery path is not to top up the old address. It is to start a new order, verify the route again, and send only to the new one-time address. The rule that catches people is the second transfer: a late payment can miss the order entirely, and the same "may remain on the one-time address" language applies. What the watchers do after expiry is narrower than "you have a day to top up": they re-check recently expired standard-mode tickets (fraud-flagged ones excluded) for about a day, yet they credit only transfers whose block timestamp falls inside the original window plus a five-minute grace. A payment that left your wallet near the deadline and confirmed after expiry can still close the gap; a new transfer sent once that grace is over is ignored, whatever the rescan window says. Flash orders follow the provider's status on sync. None of this makes a late send a recovery plan; the page's instruction stands.

![The Xuanxi service guide hard rules section: paid means locked, the machine executes the order as created, and wrong network, asset, amount or payout address is user-side failure.](assets/service-guide.png)

## If the transfer already left your wallet

A wrong-network or wrong-amount transfer is alarming, and the first instinct is the wrong one: send a correction payment. Do not. The guidance written for general wrong-network transfers is blunt: [do not send another payment to fix the first](https://xtether.com/help/wrong-network), save the public transfer record, and accept that recovery may not be possible.

What to do instead, in order:

1. **Stop sending.** No second transfer to the same address, no "correction" deposit, no top-up.
2. **Secure the evidence.** Copy the transaction hash from the wallet or exchange you sent from, and open it on the explorer of the network you actually used. Confirm the network, the token, the amount, and the destination on the record.
3. **Open your order by its order ID.** The header gives the current state: Awaiting Deposit, Expired, Failed, or FRAUD. Until the ticket is closed as expired or flagged FRAUD, read the first two rows of the summary: Required pay-in until the ticket leaves pending (the label stays even after a partial deposit shows up under Watcher detected), then Original pay-in, followed by Watcher detected. A closed ticket instead shows the window as Closed, with Received before lock and Output estimate alongside. To size the shortfall, subtract Received before lock from the expected amount shown in the header (both in the deposit asset); do not use Output estimate, which is a payout-side figure after fees.
4. **Check who controls the receiving address.** This is the factor that decides whether anything can be recovered at all. If you sent to your own wallet on a network where the address also exists, the tokens may be accessible from that wallet on the other chain. If the destination was an exchange address, the exchange decides whether to help and what it charges; [Daya's write-up on wrong-network USDT](https://daya.co/blog/sent-usdt-on-wrong-network) walks through why control of the address decides the outcome. Xuanxi's hard rules already state the policy for a one-time address: no manual repair and no manual move.
5. **Check the order state before creating a duplicate.** The service guide says to use Find Order before creating duplicates; a second order while the first is still alive is a second payment problem, not a fix.
6. **Start fresh if you still need the transfer.** Create a new order with a new one-time address and send the exact amount it asks for. The previous window and address stay closed.

If the money landed somewhere you do not control, such as a smart contract or a service address on the wrong chain, only the controller of that address can return it. Many exchanges handle wrong-network deposits only as a paid, case-by-case process, if at all, as [Stablecoin Insider's recovery guide](https://stablecoininsider.org/recover-usdt-wrong-network/) describes. None of that changes the mixer's rule.

## Why the rules are this strict

It is fair to ask why a service would not simply correct an honest mistake. The answer it gives is in the same Hard rules section: the machine executes the order as created. The one-time address and exact amount are what let a watcher match a deposit to one order without asking anyone anything; the lock on payout details is what lets the payout run without a second review. The published rules present manual exceptions as the thing that would put a human back in the middle of the flow; whether internal operations ever step in is not observable from outside.

Read the hard rules as the architecture, not as a threat. Every automated order flow you will meet in this category carries a version of the same constraints; some print them, and some let you find out after the fact. [The service guide](https://xuanxi.app/service) states Xuanxi's version in full.

## Xuanxi's published rules

Xuanxi publishes the four user-side failures, the no-manual-repair rule, the FRAUD closure, and the expired-window warning on one page. The order page repeats the relevant part exactly when it matters: the expired ticket tells you not to send funds, and the underpaid one says no payout will be issued. Tracking lives in the order console: [Find Order](https://xuanxi.app/order-search) looks the order up by ID, and the hard rules say to use it before creating duplicates.

## Read the fields before you send

Before the deposit, read the five fields out loud: asset, entry network, payout network, payout wallet, exact amount. Then check the payment window. After the deposit, nothing about the order can change, so a minute of reading before you send is worth more than any recovery step after.

## Related notes in this repository

- [README](README.md): the six checks that belong before a deposit.
- [Tracking a USDT mixer order](usdt-mixer-order-tracking.md): reading the order page after a failed or expired deposit.
- [How USDT mixing works](how-usdt-mixing-works.md): why one-time addresses and locked routes work the way they do.

Chinese edition: [错付与过期](zh/usdt-mixer-wrong-deposit.md)

Xuanxi team note, December 31, 2026. Re-checked against the live site.
