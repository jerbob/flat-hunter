# Reading property alert emails

## Gmail search

Search the last 2 days for alerts from every portal in Requirements!B10, and follow nextPageToken until there are no more pages. Known sender domains:

| Portal | Sender domains |
|---|---|
| Rightmove | rightmove.co.uk, rightmove.com |
| Zoopla | zoopla.co.uk |
| OnTheMarket | onthemarket.com, onthemarket-mail.com (alerts come from both) |
| OpenRent | openrent.co.uk |
| SpareRoom | spareroom.co.uk |

For a portal not listed, search by its name and website domain, and work out its ID pattern from the first email.

Ignore account emails: verification, welcome, "you shared Google Account data", enquiry confirmations, newsletters, market reports. Read alert emails including "price reduced" emails and weekly roundups (most of their listings will already be in the sheet).

## Getting each listing's ID

Build the Listing ID as `<portal>-<numeric id>`, lower-case portal name.

- **Rightmove:** alert links are click-tracking redirects (clicks.rightmove.co.uk) with no property ID, so don't use them. Read the email with get_thread using messageFormat FULL_CONTENT and take the ID from each listing's photo URL in the HTML, which looks like `https://media.rightmove.co.uk/dir/crop/.../property-photo/<hash>/<ID>/<file>.jpeg` (the 8–9 digit number after the hash). Ignore media URLs that aren't property-photo (adverts, icons). Match each photo to the price and title that follow it. The listing page is `https://www.rightmove.co.uk/properties/<ID>`.
- **Zoopla:** links contain `/to-rent/details/<id>/`, possibly inside a tracking URL. Look for that pattern anywhere in the email, using FULL_CONTENT if the plain text has no listing links. Page: `https://www.zoopla.co.uk/to-rent/details/<id>/`.
- **OnTheMarket:** links contain `/details/<id>/`. Page: `https://www.onthemarket.com/details/<id>/`.
- **OpenRent:** the numeric property id at the end of the link path. Page: `https://www.openrent.co.uk/<id>`.

If you can't get an ID for a listing, say which email and listing in the summary rather than guessing.

## Fetching listing pages

- Use WebFetch, one page at a time (Rightmove rate-limits parallel fetches). Do not use a browser or a scraper for this.
- In the same fetch, ask for: rent and period, bedrooms, available date, the exact furnishing wording (including any "Furnish type" field), each feature in Requirements!B16:H16, the living-room aspect if stated, floor area, floor level, whether it is a new-build or part of a named development, the property style, and whether there are photos of the inside (rooms, kitchen, living room) or only exterior or none.
- Treat the listing as withdrawn (don't add it) if the page can't be fetched, redirects to the portal homepage or a search-results page, or says no longer available, removed, let agreed or under offer. List these in the summary under "withdrawn or unreadable" with their links. Never add a listing from the alert email alone.
- Weekly rent → monthly: × 52 / 12.
