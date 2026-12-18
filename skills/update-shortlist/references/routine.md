# Shortlist update procedure

Add new rental listings from property alert emails to the shortlist sheet, sort it so the best listings are at the top and rejected ones at the bottom, then tidy the viewing emails and reject places that have gone off the market.

Read `sheet-layout.md` and `portals.md` before starting (when this procedure is pasted into a scheduled task, they follow below it).

## 1. Read the sheet and settings

1. `get_spreadsheet` with fields `["sheets.properties", "sheets.tables.range", "sheets.tables.tableId"]`. Note the Shortlist table's tableId and endRowIndex.
2. Read `Requirements!A1:H60`. From it take: max rent (B2), min and ideal bedrooms (B3, B4), areas and their ID codes (B6), areas ruled out (B7), currency (B8), preferred aspects (B9), portals (B10), Gmail labels (B11, B12), current home (B13), feature names, types and "must be confirmed" flags (B16:H18), loved style (B32), hard no (B33) and every dislike from row 36 down.
3. Read `Shortlist!A:Z`. Note every Listing ID in W and every ID in A. Rows are sorted by score, so find the highest number per area code by reading all of column A.

## 2. Collect listings from alert emails

Follow `portals.md`: search the last 2 days for alerts from each portal, read every alert email and collect each listing with its Listing ID. If an alert marks a listing already in column W as let agreed, under offer, withdrawn or removed, note it for step 8.

## 3. Drop duplicates and obvious misses

Skip any Listing ID already in column W, and duplicates within this run. Skip without fetching any listing whose email already shows rent above B2 or fewer bedrooms than B3.

## 4. Fetch each remaining listing page

As described in `portals.md`, one at a time. Withdrawn or unreadable pages are not added.

## 5. Decide which listings to add

Skip a listing if any of these is true:
- Rent above B2, or fewer bedrooms than B3.
- Let agreed, under offer, a room in a shared house, a student let, a short-term or holiday let, or a mobile or park home.
- Outside the areas in B6, or in an area ruled out in B7.
- For each feature whose "Must be confirmed before adding" (row 18) is Yes: the page doesn't clearly confirm it. "Ask agent", "TBC", not stated, or a field you can't read all count as not confirmed. For furnishing, "furnished or unfurnished" / "landlord flexible" counts as confirmed furnished. Don't keep a listing because other details look good.
- It matches the "Hard no" description in B33, or a dislike marked "Hard no" in rows 36+. If unsure, add it with Style "Unknown" and say in V why it might be a hard no.

## 6. Add the remaining listings

ONE `update_spreadsheet` call with an `appendCells` request on the table, exactly 26 CellData objects per row (`{"userEnteredValue": {"stringValue": "..."}}`, `{"numberValue": ...}` or `{"formulaValue": "..."}`). Rows are sheet rows endRowIndex+1, +2, …; call each row's number r.

- A ID: the area's code from B6 plus the next number for that area (highest existing + 1; the first listing in an area gets 1). Areas outside B6 that were still kept get "OTH" codes.
- B Status: "New"
- C: the Meets must-haves formula from `sheet-layout.md`, with {r} replaced.
- D Area: the area name exactly as written in B6 (before the "="), or "Other".
- E Address: street and postcode district as shown.
- F Rent: number per month.
- G Bedrooms: number.
- H Available from: "1 Feb 2027" if stated, "Now" if available now, else "".
- I Link: the clean listing URL from `portals.md`.
- J–P: for each feature in B16:H16, "Yes" only when the listing states it, "No" only when it states its absence (e.g. "unfurnished", "no pets", "no parking"), else "Unknown". Unused columns: "Unknown". Special cases: a feature about natural light is "Yes" only if the listing says light, bright or sunny, or mentions large windows or dual aspect, and "No" for a basement or lower-ground flat; a feature about an office or spare room is "Yes" if there are more bedrooms than people need or a study.
- Q Living room faces: the compass direction only if stated, else "Unknown".
- R–U: "" (ratings and notes are for the people searching).
- V From the listing: start with "No interior photos." if the page only has exterior or no photos. Then one or two short quotes that justify the Yes/No answers, under 40 words. Always include what it says about furniture if furnishing is a feature, the floor area if stated, and whether it is ground floor on a street.
- W Listing ID.
- X Added on: today as text, e.g. "30 Nov 2026".
- Y: the Score formula from `sheet-layout.md`, with {r} replaced.
- Z Style: "Loved style" if it matches B32; "Hard no" if it was kept while possibly matching B33; "Neutral" if it clearly matches neither; else "Unknown".

## 7. Sort and verify

Sort even if nothing was added (statuses may have changed), using the filter-preserving method in `sheet-layout.md`. Then read the sheet back and check: every non-empty row has an ID, IDs are unique, every "Rejected" row is below every other row, Y decreases down the sheet, and new rows show Yes/No/Check in C, a number in Y and a value in Z. Confirm the filter matches what was saved. If anything is wrong, report it; don't rebuild the sheet.

## 8. Tidy viewing emails and catch off-market listings

Follow the sort-viewing-emails procedure (`classification.md`): file viewing emails under the label in B12 and archive them, archive stray alert emails, and note actions for the people searching.

Then, for every listing in the sheet that an email read in this run (alert, agent reply, portal message, viewing cancellation) says is let agreed, under offer, withdrawn, removed or no longer available, and whose Status isn't already "Rejected":
1. Match it by address (E) or Listing ID (W). If unsure which row, change nothing and list it in the summary.
2. Re-read Shortlist!A:W, then with `update_values` set B to "Rejected" and append to the first person's notes column (S) "No longer on the market (<agent or portal> email, <d Mon>)." Keep existing text, separated by " | ".
3. Set a row's Status to "Viewing booked" only when an email confirms a specific booked viewing for it.

If any Status changed, sort and verify again (step 7).

## Rules

- Never email, reply, forward, message, share, trash or delete anything. Never mark emails as read. Never change Gmail filters or settings, and never create labels in a scheduled run.
- Never fill in forms or book viewings; report what needs doing.
- Never change or reuse an existing ID, delete rows, or edit the people's ratings and notes (apart from the off-market note).

## Summary

End with a short summary:
1. Alert emails read, listings found per portal, how many were already in the sheet, and any listing whose ID you couldn't get.
2. New listings added. For each with "Yes" or "Check" in C: ID, area, rent, bedrooms, Style, key quotes (e.g. furnishing wording), link, position in the sorted list, whether it has interior photos, and what's still unknown. "Loved style" ones first.
3. How many "No" rows were added (no detail), and how many listings were skipped and why, with separate counts for must-be-confirmed features not confirmed, hard-no matches, and withdrawn or unreadable (with links).
4. Confirm the sort and that the filter was restored. If there were no new alert emails, say so in one line.
5. Viewing emails filed (sender, subject, shortlist ID), stray alerts archived, threads left in the inbox because you were unsure, actions the people need to take, and every Status change (rows set to Rejected because off-market, with which email said so; rows set to Viewing booked).
6. If Gmail or Sheets access failed, exactly what failed.
