# Sorting rental emails out of the inbox

The people searching want emails about viewings and enquiries filed under the label in Requirements!B12 (e.g. "Property viewings") and archived, and alert emails filed under the label in Requirements!B11 (e.g. "Property alerts") and archived. Nothing is deleted or marked as read.

## 1. Labels

Call `list_labels` and find the IDs of both labels by name. If the viewing label doesn't exist: in a scheduled run, report it and skip this procedure; in a conversation, offer to create it with `create_label`.

## 2. Candidates

Run these searches and read each candidate thread in full with `get_thread` before deciding:
- `in:inbox newer_than:3d (enquiry OR enquiries OR viewing OR viewings OR "book a viewing" OR lettings OR letting OR questionnaire OR tenancy OR property OR applicant OR referencing OR holding deposit OR <each portal name> OR street.co.uk OR inspectrealestate)` (widen `newer_than` when the person asks for a full sweep).
- `in:inbox (label:<viewing label> OR label:<alerts label>)` (written with spaces replaced by hyphens, e.g. `label:property-viewings`) to catch labelled threads that came back to the inbox with a new reply.
- `in:inbox from:<each alert sender domain>` to catch alerts that missed the Gmail filter.

## 3. What goes in the viewing label

A thread about a rental home the people have enquired about or may view in the search areas:
- letting agent or landlord replies to enquiries ("Your Rightmove enquiry", "Your enquiry for <address>", "<Agent> Lettings Enquiry", "Booking in a viewing")
- viewing invitations, bookings, confirmations, reminders, reschedules and cancellations
- pre-viewing questionnaires, applicant or registration forms and their confirmations
- messages from agents or landlords sent through a portal (Rightmove, Zoopla, OnTheMarket, OpenRent, SpareRoom)
- portal emails asking to verify an email address so an enquiry can be sent to agents
- verification codes and receipts from agents' booking systems (e.g. Street.co.uk, InspectRealEstate/Reapit, Goodlord, Fixflo) that relate to those enquiries
- offers, holding deposits, referencing and tenancy paperwork for a new home in the search

## 4. What does NOT go in the viewing label

- property alert emails (they get the alerts label instead)
- portal welcome, account and newsletter emails; Google "you shared Google Account data" notices
- anything about the current home in Requirements!B13 (rent reminders, maintenance, change of tenant, its agent's auto-replies)
- unrelated "enquiry" emails: insurance, health, banks, ombudsmen, shops

If unsure, leave the thread in the inbox and list it in the summary.

## 5. Filing

- Viewing thread: `label_thread` with the viewing label ID, then `unlabel_thread` with `["INBOX"]`.
- Alert email in the inbox: `label_thread` with the alerts label ID if it lacks it, then `unlabel_thread` with `["INBOX"]`.
- Never remove UNREAD, trash, delete, reply, forward or send anything, and never change filters or settings.

## 6. Note actions and status changes

While reading, note:
- anything the people need to do: reply with availability, fill in a questionnaire or booking form, confirm an email address, a booked viewing time, documents or money requested
- emails saying a listing is let agreed, under offer, withdrawn or no longer available
- confirmed viewings (a specific date and time)

Match each to its shortlist row by address (column E) or Listing ID (column W) and quote the shortlist ID. Do not fill in forms or book anything; report it.
