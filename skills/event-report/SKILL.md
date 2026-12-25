---
name: event-report
description: Report how a Lupeno event is selling and who has come. Use when an organizer asks how their event or events are doing, how many tickets are sold or left, what came in this week, who has not paid, or wants a short update to pass on to a team or a sponsor.
---

# Report how an event is doing

Reads only. Nothing in this skill changes anything.

1. Call `get_organization` once: it says whether the connection sees live or test data. If it is a test connection, say so in the first line of the report, because its numbers are test orders.
2. Find the event with `list_events`. If the person named none and several are upcoming, report the nearest one and list the others in one line. If two names could match, ask.
3. Read `get_event`. Each ticket type has its price, capacity and sold count, and `availability` as a buyer sees it now. These counts are the truth about sales: do not count orders to get them.
4. Read more only for what was asked:
   - **Money or recent orders:** `list_orders`, newest first. Stop at the first page that reaches past the period asked about.
   - **Unpaid orders, or requests waiting for a decision:** `list_orders` with its `state`.
   - **Who came:** `list_check_ins`, or `list_tickets` with `checkedIn`.
   - **People waiting:** `get_waitlist`.
   - **Discount codes:** `list_discount_codes`.

## Write it like this

Start with the one number that matters: tickets sold out of the capacity, and how many days are left. Then a table with one row per ticket type: name, price, sold, left. Then at most three lines on what needs the organizer: a type about to sell out, sales that have not opened, requests or unpaid orders waiting.

- Money comes in minor units with a currency: `25000` with `CZK` is 250 Kč. Never add up two currencies.
- An amount computed from sold count times price ignores discounts. If you give one, say so, or add up the orders instead.
- Say which period a number covers. If you read only part of the orders, say that too.
- Do not guess a trend from one reading. Compare with an earlier number only if the person gives it or the orders' dates show it.
- Leave guests' names and addresses out of a report meant for someone else.
