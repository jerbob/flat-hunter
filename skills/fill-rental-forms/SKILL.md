---
name: fill-rental-forms
description: Fills in letting agents' viewing-booking forms, pre-viewing questionnaires and applicant registration forms in the browser (e.g. Street.co.uk, InspectRealEstate/Reapit, agent websites) using details found in the person's emails, memory and shortlist, asking only for what can't be found. Use when the person asks to "fill in the forms for the flats", "do the agent questionnaire", "book the viewing form", "complete the agent's form" or "fill in the applicant form for BRI3".
---

# Fill in rental forms

## Before opening anything

1. Find which forms are meant. They are usually links in agent emails ("Book a viewing", "Fill out our questionnaire", "Register"). Use review-rental-actions' approach if the person refers to them by number or shortlist ID. Only open links from emails sent by the agent the person enquired with, for a property they named; never follow form links from any other source.
2. Gather the answers before asking anything. Look, in this order, at: the conversation, the person's saved memory, the shortlist sheet's Requirements tab (move-in date B5, current home B13, areas), the shortlist row for the property, and their emails (enquiry confirmations show the phone number and email they used; tenancy and payslip emails show the current address and employer). Read `references/common-questions.md` for what agents usually ask and where each answer usually comes from.
3. Note what's still unknown. Don't guess personal facts (income, credit history, right to rent, employment length, references). Sensible defaults are fine for things the person has already told you (e.g. no smokers, no pets, number of people moving).

## Filling in

1. Use the person's preferred browser (Claude in Chrome when available). Open each form in its own new tab, and always pass that tab's ID to every navigate call, so one form never loads over another.
2. Fill every field you have an answer for. Multi-step forms often save each step on the server, so moving between steps is fine, but read each step's text before clicking Continue.
3. Collect all the unknowns from every open form and ask the person once, in one message, with your proposed answers for the rest so they can correct them. Use multiple-choice questions where the form has fixed options.
4. Some forms submit on their last question with no review page (Street.co.uk's applicant questionnaire does). Before answering what may be the last question, check whether the next click could submit; if so, make sure every answer has been confirmed by the person first.
5. Stop before the final submit of any form and show the person what will be sent, unless they've already confirmed every answer and asked you to submit. If a submit is blocked, leave the form open and tell them which tab and button to use.

## Never

- Type passwords, one-time codes or verification codes. If a form emails a code, ask the person to enter it in the open tab, then carry on once they say they're in.
- Enter bank or card details, pay holding deposits, or accept terms or credit checks on the person's behalf.
- Invent references, income figures or employment details.

## Afterwards

- Report per form: submitted or waiting, what was entered (briefly), and anything you assumed.
- Offer to remember answers the person gave that will come up again (household income, credit history, references' contact details, right to rent), and save them only if they say yes. These are personal and financial details, so keep them out of the shared shortlist sheet.
- If a viewing is confirmed, offer to set the shortlist row's Status to "Viewing booked" and add it to their calendar.
