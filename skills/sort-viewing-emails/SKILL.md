---
name: sort-viewing-emails
description: Files rental viewing and enquiry emails (agent replies, viewing bookings, questionnaires, portal messages) under a Gmail label and archives them out of the inbox, and archives stray property alerts. Use when the person asks to "sort my viewing emails", "clean property emails out of my inbox", "label the agent emails", "keep flat emails out of my inbox" or "file my enquiry replies".
---

# Sort rental emails out of the inbox

## Steps

1. Find the shortlist sheet (see `${CLAUDE_PLUGIN_ROOT}/skills/update-shortlist/references/sheet-layout.md`, "Finding the sheet") and read `Requirements!A1:H60` for the label names (B11, B12), portals (B10), search areas (B6) and current home (B13). If there's no sheet, ask the person for the label names and their current address, and carry on without shortlist IDs.
2. Read `${CLAUDE_PLUGIN_ROOT}/skills/update-shortlist/references/classification.md` and follow it. For an on-demand run with no date in the request, search the last 14 days instead of 3.
3. If the viewing label doesn't exist yet, create it with `create_label` (the person asked for this sort) and say so.
4. Read `Shortlist!A:W` so each filed email can be matched to its shortlist ID.

## Reply

- How many threads were filed and archived, as a short list: sender, subject, shortlist ID.
- What was left in the inbox and why (current home, unrelated, unsure).
- Any actions the emails ask for, with the shortlist ID. Offer to run review-rental-actions for a full list or fill-rental-forms for any forms.
- If emails keep landing in the inbox, offer to set up a Gmail filter. A filter is a standing rule, so describe it (sender or keywords, label, skip the inbox) and get a clear yes before creating it in the browser; otherwise give the person the steps.
