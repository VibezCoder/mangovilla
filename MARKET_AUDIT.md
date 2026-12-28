# The Mango Villa, Ratnagiri: market and website audit

**Research date:** 26 December 2026 · **Measured website baseline:** 28 December 2026  
**Shared methodology and scoring rules:** [docs/research/audit-methodology.md](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/audit-methodology.md)  
**Raw measurements:** [official/mangovilla.json](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/site-audits-2026-12-28/official/mangovilla.json) · [official/mangovilla-mobile.json](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/site-audits-2026-12-28/official/mangovilla-mobile.json)

## Executive summary

The Mango Villa is a small homestay-style proposition in Ratnagiri rather than a conventional large resort. Its strongest public narrative is “home-like surroundings,” personally managed hospitality and in-city peacefulness, set around a working Alphonso mango orchard on Nachane Road.[10] The official site has room categories and a direct IPMS247 booking path, so the earlier claim that the property had no independent website is corrected: a site exists at `themangovillas.com`, but it is thin, heavy (6.5 MB) and technically untidy. Public search evidence indicates strong OTA/review visibility and a favourable, if not uniform, rating profile.

## Official website and digital funnel

The official site describes a husband-and-wife-founded homestay resort and explains that travellers value “well kept home like surroundings rather than glitzy hotels.”[10] It lists room categories (Deluxe, Super Deluxe and Premium Deluxe), amenities and direct “Book Now” links to the IPMS247 engine (`live.ipms247.com/booking/book-rooms-themangovilla`).[10] The direct-funnel structure is more complete than a listings-only property, but the page carries an invalid reCAPTCHA error and the public pages should be checked for booking-engine uptime, mobile weight and accurate availability.

The likely funnel is social/maps/search or OTA discovery → official room/facility pages → direct engine or OTA → stay → review. The direct engine is a strong commercial asset, but the official site should ensure that room differences, policies and inclusions are explicit.

## Measured website baseline (28 December 2026)

Single cold-cache load per width in headless Chrome (desktop 1440×900; phone 390×844 emulating an Android device and touch), native motion preference, 3.5 s after `load`. Lab snapshot, not field data.

| Measure | Desktop | Phone |
|---|---:|---:|
| Page weight (transfer) | 6,540 KB | 6,502 KB |
| Completed requests | 132 | 132 |
| TTFB | 438 ms | 507 ms |
| First Contentful Paint | 500 ms | 568 ms |
| DOMContentLoaded | 1,759 ms | 1,646 ms |
| Load | 6,759 ms | 5,135 ms |
| Largest Contentful Paint | 3,276 ms (`DIV` — late-rendered element) | 3,004 ms (`DIV`) |
| Cumulative Layout Shift | 0.018 | 0.048 |
| Long-task blocking time (sum of time past 50 ms per long task) | 613 ms across 10 tasks | 640 ms across 10 tasks |
| Document decoded | 47 KB | 47 KB |
| Horizontal overflow | 0 px | 0 px |

- **What makes the page heavy:** WordPress room photographs served at full size: `02-Super-Deluxe-Room-scaled.jpg` 490 KB, `Deluxe-Room2-scaled.jpg` 463 KB, `01-Premium-Deluxe-Room2-scaled.jpg` 428 KB, `explore.jpg` 412 KB, `Deluxe-Room1-scaled.jpg` 382 KB, plus a 359 KB reCAPTCHA script.
- **Third parties (15 hosts):** `live.ipms247.com` (13 requests), Google Fonts, Tag Manager, Analytics, Ads/DoubleClick and Tripadvisor widgets, jQuery CDN, `gstatic` reCAPTCHA. The advertising tags are worth confirming; they are unusual weight for a homestay.
- **Images:** 61; 6 miss the `alt` attribute and 18 have no alt text; **0 lazy-loaded** and 18 carry no dimensions.
- **Other elements:** 4 iframes-embedded widgets, 1 form, 0 videos; 54 links (31 internal, 23 external); 387 words desktop / 300 phone.
- **Console error (both widths):** `Invalid site key or not loaded in api.js: 6Le84rsZAAAAAM7xmM3FuQGqd41RllCHDsIswvsQ` — the reCAPTCHA on the page/contact form is misconfigured. No submission was attempted, so form delivery is unverified.

## Technical SEO and metadata

From the same homepage load on 28 December 2026:

| Check | Finding |
|---|---|
| Title (64 characters) | `Hotel in Ratnagiri \| Best Hotel in Maharashtra - The Mango Villa` — generic, long, no orchard/homestay hook |
| Meta description (66 characters) | `The Mango Villa is one of the Best Hotel in Ratnagiri, Maharashtra` — under-length, no offer or call to action |
| Canonical | Present, self-referencing: `https://themangovillas.com/` |
| Robots meta | None (indexable) |
| Viewport | `width=device-width` (no initial-scale) |
| Open Graph / Twitter | **None** |
| H1 / headings | 1 H1 element with **empty text**; 9 H2, 4 H3 |
| Images | 61; 6 missing alt attribute, 18 with no alt text; 0 lazy-loaded; 18 without dimensions |
| Structured data | **None** |
| Language / links / words | `lang=en-US`; 54 links (31 internal, 23 external); 387 words desktop / 300 phone |
| Other elements | 4 iframes, 0 videos, 1 form |
| Console errors | 1 (reCAPTCHA site key) |

## Conversion path (28 December 2026)

- Direct booking engine detected: `https://live.ipms247.com/booking/book-rooms-themangovilla`; five “Book Now” labels plus “Check Availability”.
- Phone link `tel:+918422926232`; email `mailto:info@themangovillas.com`; no WhatsApp link detected; one form is embedded.
- The booking engine, contact form and payment steps were not entered or submitted. The site publishes no explicit room-comparison table, cancellation summary or direct-booking benefit above the fold.

## Review signals

A MakeMyTrip search snippet on 26 December 2026 reported **4.48/5 from 202 guest reviews** for “The Mango Villa | Rooms & Wi-Fi,” with dimension scores including location 4.4, cleanliness 4.7, value 4.3, food 4.2, facilities 4.2 and check-in 4.6.[11] These are search-result figures and should be live-validated before operational use.

Tripadvisor search evidence showed The Mango Villa rated **4/5**, ranked #2 of 31 Ratnagiri B&Bs/inns in the result excerpt, with 410 user photos. The excerpt did not expose a trustworthy review count, so none is reported.[12] The property’s own site reproduces favourable guest commentary emphasising location, comfort, food and helpful staff.[10]

This triangulation suggests generally favourable positioning, but methods and populations differ. The MakeMyTrip 202-review base is specific enough to be a useful snapshot; the Tripadvisor count should not be inferred from photo count or rank. Potential sentiment themes to code:

- peaceful in-city location;
- helpful management/staff;
- cleanliness and homely ambience;
- food;
- room type/facility consistency;
- value;
- check-in and transport.

## Customer journey

1. Search/maps/OTA discovery.
2. Review location, room type and photos.
3. Check official or OTA availability.
4. Book via OTA or IPMS247.
5. Receive pre-arrival/check-in instructions.
6. Experience service, room and food.
7. Review and potential repeat/direct relationship.

The property’s personal-story branding can be an advantage if verified with authentic owner/manager profiles, local recommendations and responsive communication.

## Festive and seasonality evidence

No dated property-specific festive campaign or occupancy calendar was retrieved on 26 December. Ratnagiri and Konkan seasonality should be considered — coastal monsoon, Ganesh Chaturthi, summer holidays and Alphonso mango season (March–June) — but no claim is made about Mango Villa demand unless property-level evidence is obtained. The official site was not found to publish a seasonal calendar or packages.

## Commercial and distribution signals

- Official direct IPMS247 booking engine and phone/email contact.
- OTA presence, with MakeMyTrip and Tripadvisor references.
- Small independent/homestay positioning around a working mango orchard.
- Limited amenities, implying a lean operating model.
- Official website includes rooms and guest testimonials; no evidence of sophisticated channel management or loyalty programme was captured.
- No occupancy, ADR, RevPAR or channel-mix data was available.

## Named comparator set

Selected for location and segment overlap on 28 December 2026. They frame the commercial discussion only: **no competitor website was audited and no competitor metric is claimed.**

| Comparator | Location | Why included |
|---|---|---|
| Villa Mangoes & Seashells | Ganeshgule / Ratnagiri | Small Konkan boutique stay with a similar coastal-garden positioning |
| Atithi Parinay | Ratnagiri | Established homestay-style Konkan property competing for the same leisure guests |
| The Fern Samali Resort Dapoli | Dapoli, Ratnagiri district | Mid-upscale Konkan resort drawing the same Mumbai/Pune weekend market |

## Scored priorities

Score = Impact × (6 − Effort); bands: **20–25 do first (0–30 days)**, **12–19 schedule (30–90 days)**, **≤11 later (90–365 days)**. Scores rank actions within this property only.

| Action | Impact | Effort | Score | Band |
|---|---:|---:|---:|---|
| Rewrite the title to ~60 characters and expand the 66-character meta description with the orchard/homestay story | 4 | 1 | 20 | Do first |
| Put real text in the empty H1 | 4 | 1 | 20 | Do first |
| Recompress the five 380–490 KB room/explore images and enable lazy-loading | 5 | 2 | 20 | Do first |
| Fix the invalid reCAPTCHA site key and test the contact form | 4 | 1 | 20 | Do first |
| Add alt text to the 18 images lacking it and width/height dimensions | 3 | 2 | 12 | Schedule |
| Add Open Graph/Twitter cards and Hotel/LodgingBusiness/Offer schema | 3 | 2 | 12 | Schedule |
| Publish explicit room comparisons, cancellation/policies and direct-booking benefits | 4 | 2 | 16 | Schedule |
| Add seasonal content (Alphonso season, monsoon Konkan) and a Google Business Profile | 4 | 3 | 12 | Schedule |
| Confirm why ad tags (`googlesyndication`/`doubleclick`) load on the site and trim 4 iframes/third parties | 3 | 3 | 9 | Later |
| Sample reviews by segment and respond consistently | 3 | 3 | 9 | Later |

## Strengths

- Strong public ratings in accessible search evidence (MakeMyTrip 4.48 from 202 reviews; Tripadvisor 4/5, #2 of 31 B&Bs).
- Official direct IPMS247 booking engine plus phone/email contact.
- Personal, homely proposition built on a real family story and mango orchard.
- Fits the phone screen without horizontal overflow; FCP is fast (500 ms desktop).

## Risks

- Small scale makes service inconsistency highly visible.
- Official homepage is 6.5 MB with 0 lazy-loaded images, large room JPEGs and 15 third-party hosts.
- Empty H1, missing OG/schema, 64-character title, 66-character description, missing alt text and an invalid reCAPTCHA key.
- OTA ranking/rating can change quickly; food or room performance may vary by season and staffing.
- Limited amenities versus resorts; monsoon and regional seasonality could create demand volatility.
- Location description or postal/address inconsistencies should be checked.

## Opportunities

1. Build a direct-guest database and post-stay rebooking sequence.
2. Publish precise room-type and amenity differences.
3. Create Ratnagiri/Konkan itineraries and local travel guides around the orchard.
4. Package family, festival and monsoon stays only if operationally appropriate.
5. Ask for reviews by segment and respond consistently.
6. Promote manager accessibility and local recommendations.

## Priorities (narrative)

**Immediate (0–30 days):** live-validate scores/counts, address, booking engine and OTA content; fix metadata, H1, image weight and the reCAPTCHA error.  
**Near term (30–90 days):** direct-benefit proposition, room comparison and review-response protocol.  
**Medium term (90–365 days):** seasonal packages, partnerships and repeat-guest CRM.

## Methodology and limitations

Shared definitions, device settings and scoring rules are in [docs/research/audit-methodology.md](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/audit-methodology.md). The official site was accessible on 26 December 2026 and its homepage measured on 28 December 2026. OTA pages were represented by search snippets and not fully rendered. The MakeMyTrip figures are a search snapshot, not a live guarantee. The booking engine and form were not submitted. No occupancy, ADR or revenue data was available.

## Source register

10. The Mango Villa official: https://themangovillas.com/ (accessed 26 Dec 2026; homepage measured 28 Dec 2026)
11. MakeMyTrip search/listing evidence: https://makemytrip.global/hotels/the_mango_villa_rooms_wi_fi-details-ratnagiri.html (accessed 26 Dec 2026)
12. Tripadvisor: https://www.tripadvisor.in/Hotel_Review-g641715-d10758168-Reviews-The_Mango_Villa-Ratnagiri_Ratnagiri_District_Maharashtra.html (accessed 26 Dec 2026)
- [M] Measured baseline: `docs/research/site-audits-2026-12-28/official/mangovilla.json` and `mangovilla-mobile.json` (28 Dec 2026), produced with `docs/design/site-check/audit.mjs`.

---
