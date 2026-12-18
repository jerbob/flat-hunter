# Shortlist spreadsheet layout

Every skill in this plugin reads and writes one Google Sheet, made by the setup-rental-search skill. It has two tabs.

## Tab "Shortlist" (sheetId 0)

A Google Sheets table (header in row 1) with exactly 26 columns, A to Z:

| Col | Header | Content |
|---|---|---|
| A | ID | Permanent label: area code + running number per area, e.g. BRI3, BAT6. Never change or reuse. |
| B | Status | Dropdown: New, Interested, To view, Viewing booked, Viewed, Applied, Rejected |
| C | Meets must-haves | Formula (below): Yes / No / Check |
| D | Area | Dropdown of the search areas, plus "Other" |
| E | Address | Street and postcode district |
| F | Rent | Number, per month |
| G | Bedrooms | Number |
| H | Available from | Text: "1 Feb 2027", "Now" or "" |
| I | Link | Clean listing URL (no tracking links) |
| J–P | Feature 1–7 | Each Yes / No / Unknown. Header = the feature name from Requirements!B16:H16 (unused ones are headed "(unused)" and always "Unknown") |
| Q | Living room faces | S, SW, W, SE, E, NW, NE, N or Unknown |
| R | `<Person 1>` (1–5) | Rating, left blank by Claude |
| S | `<Person 1>`'s notes | Left for the person; Claude only appends off-market notes |
| T | `<Person 2>` (1–5) | Rating (if searching alone, headed "Second opinion (1–5)") |
| U | `<Person 2>`'s notes | |
| V | From the listing | Short quotes justifying the Yes/No answers, under 40 words |
| W | Listing ID | `<portal>-<numeric id>`, e.g. rightmove-123456789. Used to skip duplicates |
| X | Added on | Text date, e.g. "30 Nov 2026" |
| Y | Score | Formula (below) |
| Z | Style | Loved style, Neutral, Hard no, Unknown |

Conditional formats: whole row grey with strikethrough when B = "Rejected"; C and J:P green when "Yes", red when "No"; C amber when "Check"; Q green when it is one of the preferred aspects.

### Per-row formulas

Replace every `{r}` with the 1-based sheet row number.

C (Meets must-haves):

```
=IF(F{r}="","",IF((F{r}>Requirements!$B$2)+(G{r}<>"")*(G{r}<Requirements!$B$3)+SUMPRODUCT((J{r}:P{r}="No")*(Requirements!$B$17:$H$17="Must have"))+(Z{r}="Hard no")>0,"No",IF(SUMPRODUCT((J{r}:P{r}<>"Yes")*(Requirements!$B$17:$H$17="Must have"))+(G{r}="")=0,"Yes","Check")))
```

Y (Score):

```
=IF(F{r}="",,(B{r}="Rejected")*Requirements!$B$30+SUMPRODUCT((J{r}:P{r}="Yes")*Requirements!$B$19:$H$19)+SUMPRODUCT((J{r}:P{r}="No")*Requirements!$B$20:$H$20)+Requirements!$B$23*((F{r}>Requirements!$B$2)+(G{r}<>"")*(G{r}<Requirements!$B$3))+Requirements!$B$24*(G{r}=Requirements!$B$4)+Requirements!$B$25*(G{r}>Requirements!$B$4)+Requirements!$B$26*(Q{r}<>"")*ISNUMBER(SEARCH(","&Q{r}&",",","&SUBSTITUTE(Requirements!$B$9," ","")&","))+Requirements!$B$27*F{r}/1000+Requirements!$B$28*(Z{r}="Loved style")+Requirements!$B$29*(Z{r}="Hard no"))
```

## Tab "Requirements" (sheetId 1)

The search settings. Every skill reads them from here rather than from memory, so the people searching can change them in the sheet. Write B2, B3, B4 and all weights as numbers, not text.

| Row | A | B (and C–H where stated) |
|---|---|---|
| 1 | Setting | Value |
| 2 | Max rent per month | number, e.g. 2225 |
| 3 | Min bedrooms | number |
| 4 | Ideal bedrooms | number |
| 5 | Move-in date | text, e.g. "1 Feb 2027" |
| 6 | Areas and ID codes | `Name=CODE; Name=CODE`, e.g. `Bristol=BRI; Bath=BAT; Frome (incl. Beckington)=FRO`. Codes are 3 capital letters |
| 7 | Areas ruled out | free text |
| 8 | Currency | symbol, e.g. £ |
| 9 | Preferred living-room aspects | comma list, e.g. `S,SW` (blank if none) |
| 10 | Property portals | comma list, e.g. `Rightmove, Zoopla, OnTheMarket, OpenRent` |
| 11 | Gmail label for alerts | e.g. `Property alerts` |
| 12 | Gmail label for viewing emails | e.g. `Property viewings` |
| 13 | Current home (never file emails about it) | address and current letting agent |
| 14 | | |
| 15 | Feature columns | B15:H15 = J, K, L, M, N, O, P |
| 16 | Feature | B16:H16 = feature names, e.g. Dishwasher, Dryer or washer-dryer, Good natural light, Furnished or part-furnished, Parking, Spare room for an office, Pets allowed. Unused = "(unused)" |
| 17 | Type | B17:H17 = Must have / Nice to have / Unused |
| 18 | Must be confirmed before adding | B18:H18 = Yes / No. Yes means a listing is skipped unless its page confirms the feature |
| 19 | Points if Yes | B19:H19 numbers (defaults: must have 10, nice to have 4–6, unused 0) |
| 20 | Points if No | B20:H20 numbers (defaults: must have -30, nice to have -3, unused 0) |
| 21 | | |
| 22 | Ranking weights (Score column) | |
| 23 | Rent over max or too few bedrooms (each) | -30 |
| 24 | Exactly the ideal number of bedrooms | 8 |
| 25 | More bedrooms than ideal | -5 (0 if they don't mind) |
| 26 | Living room faces a preferred aspect | 3 |
| 27 | Per 1,000 of rent | -1 |
| 28 | Loved style | 8 |
| 29 | Hard no style | -500 |
| 30 | Rejected | -1000 |
| 31 | | |
| 32 | Loved style | description, e.g. "Character or period homes: cottages, Victorian/Edwardian conversions, original features" |
| 33 | Hard no | description, e.g. "New-build estates of near-identical houses; named developments" |
| 34 | | |
| 35 | Dislikes and lessons | header (C35 = "Strength") |
| 36+ | one dislike per row | A = short name, B = detail and examples (shortlist IDs), C = Hard no / Avoid |

Rows 36 onward grow as the people searching reject listings and say why. Read all of them every time.

## Finding the sheet

1. Use the spreadsheet ID if this conversation, the scheduled task prompt or memory has it.
2. Otherwise search Google Drive for spreadsheets whose title contains "shortlist" and that have a "Requirements" tab whose A2 is "Max rent per month".
3. If none or several match, ask the person which sheet to use (or offer to run setup-rental-search).

## Writing rows

- Add rows with ONE `update_spreadsheet` call containing an `appendCells` request on the table (`{"appendCells": {"tableId": "<tableId>", "fields": "userEnteredValue", "rows": [...]}}`), exactly 26 CellData objects per row. Never write below the table with `update_values`.
- Get the tableId and endRowIndex with `get_spreadsheet` fields `["sheets.tables.range", "sheets.tables.tableId"]`. New rows are sheet rows endRowIndex+1, endRowIndex+2, ….
- To change single cells of existing rows (Status, notes), re-read A:W first (sorting moves rows) and use `update_values` on those cells only.
- Never delete rows. Rejected rows stay; the score sends them to the bottom.

## Sorting without losing the person's filter

1. `get_spreadsheet` with fields `["sheets.basicFilter", "sheets.tables.range", "sheets.tables.tableId"]`; save the basicFilter's filterSpecs exactly as returned (may be absent).
2. One `update_spreadsheet` call with three requests, in order:
   - `{"setBasicFilter": {"filter": {"tableId": "<tableId>"}}}`
   - `{"sortRange": {"range": {"sheetId": 0, "startRowIndex": 1, "endRowIndex": <endRowIndex>, "startColumnIndex": 0, "endColumnIndex": 26}, "sortSpecs": [{"dimensionIndex": 24, "sortOrder": "DESCENDING"}]}}`
   - `{"setBasicFilter": {"filter": {"tableId": "<tableId>", "filterSpecs": <saved filterSpecs>}}}` (or without filterSpecs if none were saved). Never pass both tableId and range in a filter.
3. Read the sheet back and confirm rejected rows are at the bottom, Y decreases, IDs are unique, and the filterSpecs match what was saved.
