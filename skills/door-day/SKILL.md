---
name: door-day
description: Get a Lupeno event ready for the door and help during entry, with entrances and PINs for the check-in app, a last check of the guest list, finding a guest and checking them in. Use before or on the day of an event, or when an organizer asks who has arrived.
---

# The day of the event

## The day before

1. `get_event`: read back the start, the place and how many tickets are sold.
2. `list_checkin_accesses`: each entrance has a name and its own PIN, and one device opens it at a time. Add one with `add_checkin_access` for every phone that will scan.
3. `get_checkin_activation` gives the event's code and link for the Lupeno check-in app. A phone opens an entrance with that code and the entrance's PIN.
4. `list_orders` for orders still unpaid and requests still waiting. They hold no valid ticket, so those people cannot be let in by scanning.

PINs and the activation code open the event to whoever has them. Give them only to the person you are working with, never in a text meant for a group, a shared document or a message to guests.

## At the door

- **Who is here:** `list_check_ins`, newest first. For who is still missing, `list_tickets` with `checkedIn` set to false.
- **A guest without a ticket at hand:** find them with `list_attendees`. If several names match, ask for something that tells them apart, such as the order number or the ticket type. Do not pick one.
- **Check in:** `check_in_ticket` for one ticket, after saying whose it is. A ticket that is in already answers with the time it first came in: tell the person that time, because it may mean the ticket was used twice.
- **A mistake:** `revert_check_in`, on the person's word.

Do not check in a whole list at once because somebody asks for the numbers to look right. The record says who came.

`regenerate_checkin_activation` locks every phone at every entrance out at once. During entry, use it only when the code has leaked, and only after saying what it does. To sign out one phone, use `release_checkin_device`.
