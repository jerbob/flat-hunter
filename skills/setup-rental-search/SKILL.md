---
name: setup-rental-search
description: Sets up an inbox-driven rental home search: interviews the person about budget, bedrooms, must-haves, areas and dealbreakers, creates a scored Google Sheets shortlist, creates Gmail labels for alerts and viewing emails, guides them through portal alerts and a Gmail filter, and schedules a daily shortlist update. Use when the person says "set up my rental search", "help me find a flat/house to rent", "start a flat shortlist", "set up Flat Hunter" or "change my search settings".
---

# Set up a rental search

Work through these stages in order. Keep the conversation plain: talk about "your shortlist sheet", "your alerts", "a daily update", never about files, JSON or tool names.

## 1. Check the connections

The search needs Gmail and Google Sheets (plus Google Drive to create the sheet) connected. Check the available tools. If one is missing, search the connector registry and suggest it, then wait.

If a shortlist sheet already exists (see `${CLAUDE_PLUGIN_ROOT}/skills/update-shortlist/references/sheet-layout.md`, "Finding the sheet"), ask whether to change its settings or start a new one. To change settings, edit the Requirements tab and skip to stage 6.

## 2. Interview

Infer what you can from memory and the conversation first, then ask only for the rest. Use AskUserQuestion with concrete options where possible, at most four questions at a time, in about three rounds:

1. **The basics:** who is searching (one name or two, used for the rating columns), max rent per month and currency, min and ideal bedrooms, move-in date.
2. **Where:** the towns or areas to search, and any ruled out. Give each area a 3-letter code (first three letters of the name in capitals, made unique) and show the codes.
3. **What the home needs:** up to 7 features. For each: must have or nice to have, and whether a listing should be skipped entirely unless the listing confirms it (good for furnishing, for example). Suggest common ones: dishwasher, washing machine or washer-dryer, good natural light, furnished or part-furnished, parking, outdoor space, pets allowed, spare room for an office, bills included.
4. **Taste:** preferred living-room aspect (e.g. south or south-west, or none), a style they love (e.g. period homes), a hard no (e.g. new-build estates, ground-floor flats on a main road), and any other dislikes.
5. **Practical:** their current address and letting agent (so emails about it are never filed away), which portals they use (default: Rightmove, Zoopla, OnTheMarket, OpenRent), and the time they'd like the daily update (default 7am in their time zone).

Summarise the answers in a short list and get a yes before building.

## 3. Build the shortlist sheet

1. Create a new Google Sheet titled "Rental shortlist" (or "<Name> & <Name>'s rental shortlist") with Google Drive `create_file` (mimeType `application/vnd.google-apps.spreadsheet`) or the Sheets connector. Note its ID.
2. Take `references/build-requests.json` and fill in the placeholders: area names in the Area dropdown (plus "Other"), feature names in columns J–P ("(unused)" for spare ones, keep their Yes/No/Unknown dropdown), and the people's names in R–U (for one person: "<Name> (1–5)", "<Name>'s notes", "Second opinion (1–5)", "Second opinion notes"). Send all requests in ONE `update_spreadsheet` call. If `addTable` is rejected for a header-only range, retry with `endRowIndex` 2; the routine ignores rows with no rent.
3. Fill in `references/requirements-values.json` with the interview answers and write it with `update_values` (USER_ENTERED). Use numbers, not text, for rent, bedrooms and all points. Defaults for features: must have = 10 if Yes, -30 if No; nice to have = 4 to 6 if Yes (bigger for what they care about more), -3 if No (0 if a No doesn't matter); unused = 0, 0. If they have no preferred aspect, leave B9 blank and set B26 to 0. If more bedrooms than ideal doesn't matter, set B25 to 0. Add one row per dislike from row 36.
4. Read both tabs back. Check the table has 26 headed columns and the Requirements values landed in the right rows (B2 is a number, B17:H17 are types). Fix anything off.
5. Offer to share the sheet with the other person searching, by email address. Sharing gives them access, so only do it after a clear yes.

## 4. Gmail

1. Create two labels with `create_label`: the names in Requirements!B11 and B12 (default "Property alerts" and "Property viewings"), unless they exist.
2. A Gmail filter can't be made through the connector. Give the person short steps to make one: Settings → Filters and blocked addresses → Create a new filter; From: each portal's alert sender (e.g. `rightmove.co.uk OR zoopla.co.uk OR onthemarket.com OR onthemarket-mail.com OR openrent.co.uk`) and "Doesn't have": `enquiry OR message OR viewing OR application OR booking OR offer`; then "Skip the Inbox" and "Apply the label: Property alerts". If a browser tool is available, offer to do it for them; a filter is a standing rule, so describe it and get a yes first.

## 5. Property alerts

Tell the person to create a saved search with instant or daily email alerts on each portal for each area, using their max rent and min bedrooms, sent to the Gmail account just set up. Mention that alerts with "furnished" or "pets" filters often hide listings that don't state it; the shortlist handles those rules instead. Offer to help in the browser.

## 6. Schedule the daily update

1. Build the scheduled task's prompt as one standalone text (a scheduled run starts fresh and may not have this plugin):
   - First line: "Flat Hunter daily update for <names>. Shortlist spreadsheet ID: <ID>. Timezone: <tz>."
   - Then the full text of `${CLAUDE_PLUGIN_ROOT}/skills/update-shortlist/references/routine.md`, followed by `sheet-layout.md`, `portals.md` and `classification.md` from the same folder, each under its own heading, with references to "`sheet-layout.md`" etc. left as they are (the sections follow in the same prompt).
2. Check the person's existing scheduled tasks first to avoid a duplicate. Create the task with `create_trigger`, named "Flat Hunter daily update", at the time they chose (jitter the minute, e.g. 06:47 rather than 07:00), with push notifications on.
3. Tell them in one sentence whether its runs go ahead automatically or will ask for approval, and that they can change that in the task's settings.

## 7. Wrap up

Briefly list what now exists: the sheet (with link), the two labels, the filter (made or to make), the alerts to set up, and the daily update time. Then explain how to use it day to day:
- Rate listings 1–5 and set Status; set "Rejected" with a note on why, and say why to Claude so it can learn the dislike.
- Ask "update the shortlist" any time, "what do I need to do for the flats" for actions, and "fill in the forms for <ID>" for agent questionnaires.
- When the search is over, ask Claude to turn off the daily update.
