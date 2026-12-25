# Lupeno

Lupeno is a ticketing and registration platform for event organizers. With this plugin Claude can set up an event and its ticket types, tell you how it sells, find orders and attendees, issue tickets, make discount codes, write to your guests and check people in.

It is for organizers who run events on Lupeno, as an owner or admin of an organization. It does not sell tickets inside Claude.

## What is in it

- **The Lupeno connector**, `https://api.lupeno.com/mcp`, hosted by Lupeno. Nothing is installed or run on your computer.
- **Four skills**, which are written instructions only, with no scripts:
  - `event-report`: how an event sells and who has come, in one short report
  - `set-up-event`: from a few sentences to a draft with ticket types, checked and ready to publish
  - `write-to-guests`: a message to attendees or an invitation to past guests, drafted, tested and sent only on your yes
  - `door-day`: entrances and their PINs, a last check before doors open, and check-ins

Try: "How is my conference selling?", "Set up a workshop on 12 May for 30 people, free", "Write to everyone with a ticket that doors open at 18:30".

## Signing in

The first time, Lupeno opens in your browser. You sign in and choose what Claude may reach: one organization, one event or all of them, test or live data, read only or with changes, messages to guests, and buyers' contact details. Events, messages and contact details are off unless you tick them. Live changes are off until you turn them on. Every connection is listed in Lupeno under Organization → Integrations, where you end it at once.

Start with a test connection: it sees only events in test mode, and nothing it does is sold or billed.

## What it can do in your name

Connected read only, it only reads. Connected with changes, these tools act for you:

- **Send e-mail to single people.** Entering an order by hand (`create_order`) e-mails the buyer their tickets or bank-transfer instructions, and naming who a ticket is for (`assign_ticket`) e-mails that person the ticket, in test mode too. Approving or declining a request to join, and offering a freed ticket to the waitlist, e-mail the person concerned.
- **Send e-mail to many people.** `send_message` and `schedule_message` write to an event's attendees; `send_invitation` and `schedule_invitation` invite your contacts. A test copy to you has to go first, and Claude is told to send only after you agree to the text and the number of people. A sent message cannot be called back.
- **Publish.** `publish_event` puts an event's page online; `unpublish_event` takes it down. Any change to a published event shows on its page.
- **Delete or end.** `cancel_order` cancels an unpaid order, `revoke_discount_code` deactivates a code, `delete_contact` removes a contact, the other `remove_*` tools remove a ticket type, extra, cover, gallery item or waitlist entry, `replace_program` and `save_questions` overwrite the program or checkout questions, `revert_check_in` checks a ticket back out. Handing a ticket to someone else gives it a new code, and the old one stops admitting.
- **Change access.** `add_checkin_access`, `update_checkin_access` and `remove_checkin_access` decide who can check tickets in at the door; `release_checkin_device` signs a device out; `regenerate_checkin_activation` replaces the event's activation code and locks every door device out.
- **Pay: never.** No tool pays, charges or refunds. Refunds are made by a person in Lupeno.

## Where data goes

Claude talks to `api.lupeno.com` and to nothing else through this plugin. What it reads there is your organization's own data; buyers' e-mails and phone numbers are masked unless you allow them. `send_feedback` sends Lupeno's team a report about the tools themselves, without the conversation or anyone's personal data. The plugin stores nothing.

Guide: https://lupeno.com/developers/guides/mcp · Privacy: https://lupeno.com/privacy · Support: hello@lupeno.com
