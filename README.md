# NY & VT Real Estate Listings

Interactive, filterable map + table of for-sale real estate listings, with Excel export.
Static site hosted on GitHub Pages — all filtering and export run in the browser.

**Live site:** https://danmcooper-ops.github.io/ny-vt-real-estate-listings/

## Data
- `listings.json` — normalized for-sale listings (source: [RentCast](https://www.rentcast.io)).
- Currently Vermont only. Refresh/expand by re-running the generator (see below).

## Filters
Price, ZIP code, minimum beds/baths, and property type (residential, condo,
apartment, land). Commercial is shown but not provided by the current data source.

## Updating the data
This repo is the published output. To refresh, in the source project run:

```bash
python scripts/fetch_listings.py --states VT          # or: NY VT
python scripts/build_static_site.py                   # writes site/listings.json
```

Then copy `site/index.html` and `site/listings.json` here and push.
