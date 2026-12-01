# FAILED: boss-pest-control

**Business**: Boss Pest Control, 185 SE Osprey Rdg, Port St. Lucie, FL 34984
**Phone**: +1 772-985-9101
**Rating**: 4.9 (116 reviews on Google Maps)
**Date**: 2026-12-01
**Status**: failed

## Reason

Fewer than 5 real, own, usable work photos (PIPELINE.md fase 1 punto 4 / fase 3 punto 2 and 5:
"si quedan menos de 5 buenas, mejor menos secciones con buenas fotos que rellenar con malas" and
"failed se reserva para cuando faltan los MINIMOS: menos de 5 fotos reales propias").

All 10 downloaded Google Maps photos (`assets/raw/gmaps-1.jpg` through `gmaps-10.jpg`) were
viewed individually (mandatory visual curation, not chosen by filename). Result:

1. `gmaps-1.jpg`: stock macro photo of a flying ant with a text-overlay infographic ("Flying Ant /
   Narrow Waist, Bent Antenna, & Unequal Wings"). Graphic overlay, disqualified.
2. `gmaps-2.jpg`: stock family-with-suitcases photo with headline text "Get bed bugs out of your
   house" and the Boss Pest Control oval logo stamped on it. Marketing graphic, disqualified.
3. `gmaps-3.jpg`: stock cockroach macro photo with "AMERICAN COCKROACH" headline and the business
   logo. Marketing graphic, disqualified.
4. `gmaps-4.jpg`: real, unedited photo of a hand holding a small variegated banana-plant seedling
   in a yard. No overlay, but it is not pest-control work and not evidently this business's own
   content (looks like an unrelated customer's photo attached to the Maps listing). Not usable.
5. `gmaps-5.jpg`: stock rodent photo with "Unexpected Guests Moving In? Let The Boss Handle Them."
   text and logo. Marketing graphic, disqualified.
6. `gmaps-6.jpg`: stock German-roach macro photo with "German Roaches are infamous..." text and
   logo. Marketing graphic, disqualified.
7. `gmaps-7.jpg`: real, unedited photo of a variegated banana plant in a yard (same subject as #4,
   different angle/location). Same problem: not pest-control work, not representative of the
   business.
8. `gmaps-8.jpg`: close-up termite photo with "772-985-9101 / Formosan Termites" text watermark and
   logo. Marketing graphic, disqualified.
9. `gmaps-9.jpg`: stock photo of a man and a baby playing on a carpet, with the Boss Pest Control
   logo stamped in the corner. Generic lifestyle stock photo with an intimate family-portrait
   framing, disqualified (overlay + portrait-type shot, not a work photo).
10. `gmaps-10.jpg`: stock photo of a rat's head/face with "Rat Problems? let the Boss handle it!"
    text and logo. Marketing graphic, disqualified.

**Usable count: 0 / 10.** Every photo is either a licensed stock/marketing graphic with a text or
logo overlay (8 of 10) or a real photo of an unrelated subject with no connection to pest-control
work (2 of 10, a backyard banana plant). There is no real photo of a technician at work, a treated
home, a truck, equipment, or any actual job site for this business in the provided set, so hero,
about (2 images) and gallery (6 tiles) cannot be built without either reusing marketing graphics
banned by the visual-curation rule or fabricating a visual narrative the photos don't support. This
matches the documented precedent of `output/davenportbestlocksmith` (all Maps photos were recycled
stock/marketing imagery, 0 usable against the 5-minimum bar).

## Step 1: website / email search (done regardless, for the record)

- Google Maps field `website` is empty/null (confirmed in `data.json`).
- Domain guesses via `curl -s -o /dev/null -w "%{http_code}" --max-time 8 -L https://<domain>`:
  - `bosspestcontrolpsl.com` -> no DNS (000)
  - `bosspestcontrolfl.com` -> no DNS (000)
  - `bosspestcontrolflorida.com` -> no DNS (000)
  - `bosspestcontrolporstlucie.com` -> no DNS (000)
  - `bosspestcontrol.com` -> **HTTP 200**, live on Netlify. Fetched the full page: it has the
    correct phone (772-985-9101, appears ~35 times) and "Port St. Lucie" in the copy, so it is
    unambiguously about this exact business. However the page itself carries
    `<meta name="robots" content="noindex, nofollow">` and an HTML comment: "Preview setting:
    remove the noindex tag above when this page is published on the public website." This reads
    as an **unpublished preview/mockup** (most likely another vendor's own outreach demo for this
    same business, structurally similar in purpose to this pipeline), not a live site the business
    runs or links to: it is not referenced from the Google Business Profile (`website: null`), it
    is deliberately deindexed, and the page's own copy says it is not yet published. Treated as
    **not** a disqualifying "real working own-website" for this purpose, but flagged here since a
    competing demo already exists at the vanity domain and the owner may already be mid-pitch with
    another vendor.
- WebSearch "Boss Pest Control Port St Lucie Facebook David": no Facebook page found. Hits were
  Thumbtack, HomeAdvisor, Angi, MapQuest listings for this and nearby competing businesses.
  Thumbtack/HomeAdvisor reviews independently confirm a technician/owner named David.
- WebSearch "Boss Pest Control Port St. Lucie email contact David owner": no public email found.
  A Lantern.llc directory listing and HomeAdvisor/Thumbtack profiles confirm phone
  (772) 985-9101 and address 185 SE Osprey Rdg, but none publish an email address or officer name.
- **Email: null** (no public channel found after this search).
- **has_own_site: false** for the purposes of this pipeline (no live, Google-linked, indexed site).

## What was verified (research itself is solid, only the build is blocked)

- Name, address, phone, rating (4.9) and review count (116) verified against `data.json`.
- Two genuinely positive review quotes available (Priscilla Olberding, Leann), both naming David
  and praising promptness/professionalism/clear communication; a third reviewer (Mike Rubin) has a
  negative recurring-billing complaint that was correctly excluded per the brief.
- Hours (Mon-Sat 6 AM-8 PM, Sun 6 AM-5 PM) verified against `data.json`.

## Next step if revisited

If a future session has access to the business's Thumbtack or HomeAdvisor profile photos, or the
owner can send 5+ real job photos directly, this business is otherwise fully buildable: strong
rating, clear positive review quotes, verified contact details, no live public website.
