# Scruggs Electric - Build Skipped (has_own_site = true)

## Reason
Deep email/domain search (PIPELINE.md fase 1 punto 7) found a real, live, own website for this
exact business. Per instructions, the build was stopped before creating content.json or any
other demo assets.

## Evidence

- Domain: **https://scruggselectric.com** (also reachable at `/contact/`)
- Hosting: GoDaddy Website Builder (WordPress, godaddy-launch mu-plugin), live and actively
  maintained (last modified 2025-12-16, originally published 2019-07-26). Not parked, not a
  for-sale/domain-squatter page - it is a real functioning small-business marketing site.
- Page title: "Expert Seminole Heights Electrician | Scruggs Electric: Your Local Choice"
- Contact page (`https://scruggselectric.com/contact/`) lists:
  - Phone: **(813) 690-5135** - matches our data.json phone exactly
  - Address: **5609 N. Central Ave.** - matches our data.json address exactly (5609 N Central Ave, Tampa, FL 33604)
- Cross-check via Birdeye review aggregator (`https://reviews.birdeye.com/scruggs-electric-170432204537593`)
  independently lists the same business (5609 N Central Ave, phone (813) 690-5135) with
  `"url":"http://scruggselectric.com/contact/"` as its official website.

This is conclusively the same business ("Scruggs Electric", Dennis, Seminole Heights, Tampa,
5609 N Central Ave, +1 813-690-5135, Google rating 5.0 / 63 reviews) already having its own
working website, even though the Google Maps listing's website field was empty.

Note: a second, unrelated/different domain (`scruggselectrictampa.com`) was also found, for a
differently-named legal entity ("Scruggs Electric II, LLC") with a different marketing site
(Vite/React SPA) - this appears to be either a different company or a competitor using a
similar name, and was not used to make this determination; the determination rests entirely on
`scruggselectric.com` matching our target business's exact phone and address.

## Outcome
No content.json, index.html, derive.py run, gate.py run, or outreach draft was produced for
this business. No files in `data/processed.json` were touched.

status: skipped_has_website
has_own_site: true
own_site_domain: scruggselectric.com
