---
name: set-up-event
description: Set up an event on Lupeno from a short description, with ticket types, questions and a program, up to a checked draft ready to publish. Use when an organizer wants to create a new event, repeat an earlier one on a new date, or get a draft ready to go on sale.
---

# Set up an event

The result is a draft the person can look at. Publishing is a separate step with its own yes.

## Before creating anything

1. `get_organization` says whether the connection is test or live and what it may do. Creating events needs the Events permission. If it is missing, say that the connection has to be made again with *Events* ticked, and stop.
2. If the event repeats an earlier one, use `duplicate_event`: it carries over texts, look, ticket types, program, questions and how buyers pay. Then change what differs.
3. Otherwise gather: title, start and end with the time zone, where (a venue, online or both), free or paid, and the ticket types with price and number of places. Ask for what is missing in one message. Do not make up a venue, a price or a capacity. A sensible end time or description may be proposed, marked as a proposal.

## Create

1. `create_event`, then `add_ticket_type` for each type. Prices are minor units: 450 Kč is `45000`. A priced type needs a paid event.
2. Only if asked for: `replace_program`, `save_questions`, `add_extra`, `set_event_theme`, `create_discount_code`.
   - `replace_program` and `save_questions` replace the whole list. On an event that already has one, read it first and send it back with the change, keeping the ids.
   - Ask guests only for what the organizer will use. Name and e-mail are asked already.
3. Every create takes an `idempotencyKey`. If a call fails without an answer, retry with the same key, so nothing is made twice.
4. Pictures cannot be uploaded from here. Say that the cover is added in Lupeno.

## Check and hand over

1. `get_event_readiness` names what stands between the event and its page. Fix what the tools can fix. The rest, such as verifying the organization, connecting a way to take money or accepting the terms, a person does in Lupeno: say which.
2. Read the draft back: title, date and time with the zone, place, a table of ticket types with prices as people write them, and what is still missing.
3. Ask whether to publish. Call `publish_event` only after a yes given to this draft. With a test connection, publishing makes a rehearsal page where nothing sells; say so.

An event that is already published is live: every change shows to visitors at once. Say what will change before calling `update_event`, `update_ticket_type` or `remove_ticket_type` on it.
