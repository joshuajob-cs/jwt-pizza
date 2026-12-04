# Incident: 2026-12-04 08-52-17

## Summary

The factory received orders but then failed them all with a "chaos monkey" error. Customers received the error message "Failed to fulfill order at factory" whenever they tried to purchase pizza and were not able to buy any. Customers spent cryptocurrency but received no pizza back. Everything else in the service was functioning like normal.

## Detection

I started up my laptop for the day a little bit late (around 9:00 rather than 8:00). That was still less than 4 hours of downtime for our customers, but it would help to run the synthetic testing on a server constantly rather than having to rely on my laptop being open and running.

## Impact

We lost revenue from anyone who tried to order pizzas during the time frame that pizza was down: up to an hour of revenue.

The customers were charged and their order recorded before a request was sent to the pizza factory, which means customers were charged cryptocurrency and received no pizza in return. This could hurt customer trust astronomically. We immediately need to reach out to any customer who was impacted and offer them a refund.

## Timeline

All times are MST (UTC−7).

| Time | What happened |
| --- | --- |
| 00:11 | Laptop went down and the traffic script stopped. Last good order was at 00:10. |
| 08:52 | Traffic restarted. The very first order failed with `chaos monkey`. |
| 08:53 | Three alerts fired and paged me: Pizza order failures, Error logs, and Unusual factory replies. |
| ~08:58 | Diagnosed it: the latency spike was only startup, and the Factory was failing orders on purpose. Only `/api/order` was failing (17 × 500); everything else returned 200. |
| ~09:05:30 | Opened the Factory's report URL and got "Problem resolved. Pizza is back on the menu!" |
| 09:05:57 | First successful order after the fix. Every order since has returned 200. |

## Response

As soon as I turned the synthetic testing back on, I got a call from Grafana. I found the error in the logs and fixed it. The problem was that my laptop was running the traffic, and I have my laptop shut off overnight.

## Root cause

Cryptocurrency is charged and the order is recorded before the pizza comes back to the customer. Internal issue with the pizza factory.

## Resolution

Opened the factory's report URL at ~09:05:30, which ended the chaos; orders returned 200 from 09:05:57 on.

## Prevention

Run synthetic testing on another server that is not reliant on my laptop running. Automatically refund users and erase the order on their end when the order does not go through. Better yet, once we know that it is down, we should stop accepting orders completely until it comes back up again. This could have been automated if the synthetic testing was up, because the alerts noticed it almost immediately. Talk to the pizza factory about what they are doing to resolve the issue on their end.

## Action items

The pro of taking the customer's money before the order is made is that an order is expensive, and if something goes wrong with receiving the money after I have already placed the order, then the order would be created and not paid for. So the solution is that if the order fails, the order should be undone and the money refunded, so on the user's side it will look like it never happened.
