# FAILED: caribe-electrical-contractors

**Reason:** research_degradado

Google Maps photo gallery did not yield usable photos after 2 attempts (initial automated research pass, and a manual retry run from this session using `railway-forge/scripts/maps_research.py` with `CHROME_PATH=/opt/pw-browsers/chromium`). Both attempts returned `fotos: []` (0 photos downloaded to `assets/raw/`).

There is no Instagram handle, no website, and no other known social presence for this business (`instagram_handle: null`, `has_own_site: false`, `website: null` in `data.json`) to rescue photo assets from.

Per pipeline rule: a phase that fails twice (photo research gallery click) is marked failed with fewer than 5 real usable photos available (0 found), and the demo build is skipped rather than using invented/placeholder/stock imagery.

No `content.json` or `index.html` was written for this business.

## What IS available in data.json
- Business name, address, phone, rating (4.5), review count (15), hours (7 days 8AM-8PM), maps_url
- 3 unique real review quotes (reviewSamples, with duplicates) covering: outdoor lighting wiring installation, EV charger installation, emergency breaker panel repair for an office
- No website, no photos, no Instagram handle
