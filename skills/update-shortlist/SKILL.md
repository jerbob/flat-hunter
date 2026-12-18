---
name: update-shortlist
description: Updates the rental shortlist Google Sheet from property alert emails (Rightmove, Zoopla, OnTheMarket, OpenRent and others), scores and sorts it, files viewing emails and rejects listings that have gone off the market. Use when the person asks to "update the shortlist", "check for new flats/houses", "add new listings", "process my property alerts", "re-sort the sheet" or "what's new on the market".
---

# Update the rental shortlist

Run the shortlist update procedure on demand. The same procedure runs on a schedule if the person set one up with setup-rental-search.

## Steps

1. Find the shortlist sheet as described in `references/sheet-layout.md` ("Finding the sheet"). If there isn't one, offer to run setup-rental-search and stop.
2. Read `references/sheet-layout.md`, `references/portals.md`, `references/routine.md` and `references/classification.md`.
3. Follow `references/routine.md` step by step. The settings come from the sheet's Requirements tab, never from assumptions about the person.
4. Finish with the summary described at the end of `references/routine.md`, keeping it short. Put the listings worth looking at first.

## When the person reacts to listings

- When they reject a listing and say why, set its Status to "Rejected" and, if the reason is a new kind of dislike, offer to add it as a row under "Dislikes and lessons" on the Requirements tab (so future runs skip or down-rank similar places). Ask whether it's a "Hard no" or "Avoid".
- When they change their criteria (budget, areas, features), update the Requirements tab rather than remembering it elsewhere. If they add an area, give it a new 3-letter code in B6 and add it to the Area dropdown in column D.
- When they ask for a listing's ID ("what's the ID for the Bath one?"), read columns A, D, E, I and W and answer with the ID and address.
