# Chase Roofing — skipped (has_own_site: true)

## Verdict
Chase Roofing already has an established own website. Do **not** build a demo site for this
business. This was confirmed through two independent sources before any content.json or
index.html was written.

## Evidence

1. **Visual evidence in the business's own real photos** (already downloaded in
   `assets/raw/`):
   - `gmaps-6.jpg`: a Chase Roofing box truck, parked at what appears to be the owner's home,
     explicitly printed with `www.ChaseRoofing.com`, the phone `954-680-8588` (Broward) and
     `305-ROOFING` (Dade), the business name "CHASE ROOFING" and tagline "Roof Repairs are our
     Specialty".
   - `gmaps-9.jpg`: an aerial shot of the company's own building/yard at the business address,
     with a large pole sign reading "CHASE ROOFING" and multiple branded box trucks with the
     same `ChaseRoofing.com` livery and phone numbers.
   - `gmaps-10.jpg`: a staff photo holding a branded yard sign reading "Chase'n Leaks",
     `954.680.8588`, and `ChaseRoofing.com` plus the "CHASE ROOFING" logo.

   These are not stock or third-party images; they are the business's own marketing materials,
   photographed at its own Google Business Profile location, and they carry the exact phone
   number on file for this business (+1 954-680-8588).

2. **Domain research**:
   - `chaseroofing.com` currently fails to resolve from this sandbox (proxy reports
     `connect_unreachable` — no public DNS / host down right now), so a live curl HEAD check
     could not reach it directly.
   - However, the Wayback Machine's availability API
     (`archive.org/wayback/available?url=chaseroofing.com`) returns a snapshot from
     **2026-08-08** (`http://web.archive.org/web/20260808220524/https://chaseroofing.com/`,
     status 200) — i.e. the domain was live and serving a page only ~4 months before today
     (2026-12-01). Fetching the archived page itself was blocked by archive.org from this
     environment (403), so the page content could not be re-read here, but the recent "available"
     snapshot timestamp confirms the domain was an active, working website very recently.
   - Web search cross-references the exact same business: "Chase Roofing & Contracting Inc",
     address **1150 SW 10th Ave, Pompano Beach, FL 33069** (identical to our target address,
     `1150 SW 10th Ave #201w, Pompano Beach, FL 33069`), phone numbers including
     **954-680-8588** (identical to our target phone), a GuildQuality profile linking to
     `chaseroofing.com`, a Birdeye profile (4.7-4.8 rating, 684-725 reviews, matching our
     4.7/684), and a GAF factory-certified contractor listing for "Chase Roofing & Contracting"
     in the Fort Lauderdale/Pompano Beach area.

   City, street address, and phone number all match exactly — this is the same business, not a
   different "Chase Roofing" in another state (the Virginia/Yorktown "Chase Roofing LLC" and the
   South Dakota "Chase Roofing & Sheet Metal" found in search are unrelated companies with a
   coincidentally similar name).

## Conclusion
`has_own_site: true`, domain: **chaseroofing.com**. Google Maps simply had an empty website
field, but the business runs its own site and brands every truck and yard sign with it. Per
instructions, no `content.json` or `index.html` was created for this slug.
