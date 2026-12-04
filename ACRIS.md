# ACRIS Lot Lookup

`acris-lookup.html` — a single-file tool that lists every document recorded
against one NYC tax lot: deeds, mortgages, satisfactions, assignments, liens.

Open the file in a browser. There is no build step, no server and no
dependency beyond two Google Fonts.

## Why a file and not a Claude artifact

Published artifacts run under a content security policy that blocks `fetch`
to any outside host, and none of the page capabilities on offer (connectors,
uploads, storage) gives a page plain HTTP access. A lookup tool has to reach
the API live, so it has to be a page you open yourself.

## Where the data comes from

Four ACRIS tables on NYC Open Data (Socrata), queried from the browser:

| Table | Role |
| --- | --- |
| Real Property **Legals** | The BBL index. Borough + block + lot in, `document_id`s out |
| Real Property **Master** | Per document: type, dates, amount, CRFN, reel |
| Real Property **Parties** | Per document: names, party roles, addresses |
| **Document Control Codes** | `doc_type` → description, class, party role labels |

The lookup runs Legals first, then fetches Master and Parties for the ids it
found, in batches of 60 `document_id`s per request. Document type and the
party role labels ("Grantor", "Mortgagee") come from the code table rather
than being hardcoded, so renamed or newly added document types keep working.

Block and lot are queried unquoted first and re-queried quoted on an HTTP 400,
so the tool survives those columns being typed as either numbers or text.

## What is in the page

- Four summary tiles: document count, recorded span, conveyances, open mortgages
- Filter chips per document class, generated from what the lot actually has
- Free-text search across party names, address, CRFN and document id
- Sort by recorded date or amount
- Per-document cards with a colour-coded status pill and collapsible party list
- CSV export, and a saved-lots list kept in `localStorage`
- A self-test panel that pings all four datasets and lets you correct an id

## Status pills

Derived from the document type description, by keyword:

| Pill | Matches |
| --- | --- |
| Released (green) | satisfaction, release, discharge, termination, cancellation |
| Encumbrance (amber) | mortgage, consolidation, assignment of mortgage, subordination, UCC |
| Lien / notice (red) | lis pendens, foreclosure, federal or tax lien, judgment |
| Conveyance (neutral) | deed, conveyance |

## Caveats that matter

**This is not a title search.** ACRIS is the recording index. "Open mortgages"
is `mortgages recorded − satisfactions recorded`: arithmetic on document types,
not a lien determination. Assignments and consolidations break the pairing.

**Coverage starts in 1966.** Earlier instruments are generally absent, and
Staten Island / Richmond County is thinner than the other four boroughs.

**Lot numbers move.** Merges, apportionments and condo conversion all change
them, and documents stay filed under the lot in force at recording. A thin
result for a large building usually means the lot number changed; condo units
carry their own lots, typically in the 1000s.

**Amounts are as recorded.** Deeds recording $0 or $10 are routine and are not
sale prices.

## Unverified at the time of writing

The session that generated this file had no network access to either
`data.cityofnewyork.us` or `a836-acris.nyc.gov`, so two things were written
from prior knowledge and never checked against the live services:

1. **The four dataset ids.** Run **Test all four** in the Data sources panel.
   A failure there means an id changed; correct it in the same panel and it is
   remembered in your browser.
2. **The two document link patterns** (`DocumentDetail?doc_id=` and
   `DocumentImageView?doc_id=`). If a document link 404s, the pattern is what
   needs fixing — the constants are at the top of the script block.

Everything else — the query construction, the join, the filtering, the
rendering — was exercised against built-in sample data in a headless browser.
