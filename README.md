# Flat Hunter

Run a rental home search from your inbox. You set up property alerts on the portals once. Claude then keeps a scored shortlist of every listing that fits, files away the agent emails, tells you what you need to do next, and fills in the agents' forms for you.

Built for UK portals (Rightmove, Zoopla, OnTheMarket, OpenRent), but the portals, currency, areas and features are all settings.

## What you need

- Gmail, Google Sheets and Google Drive connected to Claude
- Claude in Chrome (or another browser tool) for filling in forms
- Email alerts set up on the property portals you use

## Installing

Zip the repo (without `.git`) into a `.plugin` file and open it in Claude:

```
zip -r ../flat-hunter.plugin . -x ".git/*"
```

## Skills

| Skill | Say something like | What it does |
|---|---|---|
| setup-rental-search | "Set up my rental search" | Asks about your budget, areas, must-haves and dealbreakers, then creates the shortlist sheet and Gmail labels, explains the Gmail filter and portal alerts, and schedules a daily update |
| update-shortlist | "Update the shortlist" | Reads new alert emails, opens each listing, skips ones that fail your rules, adds the rest with a score, sorts the sheet, files viewing emails and rejects places that have been let |
| sort-viewing-emails | "Sort my viewing emails" | Files agent replies, viewing bookings, questionnaires and portal messages under a label and archives them, and leaves emails about your current home alone |
| review-rental-actions | "What do I need to do for the flats?" | Lists what each agent is waiting for, matched to the shortlist IDs |
| fill-rental-forms | "Fill in the forms for BRI3 and BAT1" | Fills in agents' booking forms and questionnaires in your browser using what it can find, asks you once for the rest, and checks with you before submitting |

## The shortlist sheet

- **Shortlist tab**: one row per listing, with a permanent ID (area code + number, e.g. BRI3), status, rent, bedrooms, your features (Yes / No / Unknown), quotes from the listing, a rating and notes column for each person, and a score. Rows that meet every must-have turn green; rejected ones are greyed out and sink to the bottom.
- **Requirements tab**: all the settings. Change your budget, areas, features, scoring weights or dislikes here and the next update uses them. When you reject a listing, tell Claude why and it can add the reason as a dislike.

## Privacy and safety

- Claude never sends, replies to, deletes or marks emails as read, and never changes Gmail filters without asking.
- It never types passwords or one-time codes, pays deposits or accepts terms for you.
- Personal answers from forms (income, credit history) are only remembered if you say so, and never go in the shared sheet.
- The daily update only reads email, edits the sheet and moves emails between labels.

## Ending the search

Ask Claude to turn off the daily Flat Hunter update. The sheet and labels stay as they are.
