# The Mango Villa — Market Positioning & SEO Audit

**Property:** The Mango Villa  
**Location:** Nachane Road, Ratnagiri, Maharashtra  
**Property type:** Family-run homestay / mango-orchard retreat  
**Audit date:** November 2026  
**Status:** Editorial concept site (static HTML + Lenis + GSAP, noindex/nofollow)

---

## 1. Executive Summary

The Mango Villa is a family-run homestay on Nachane Road, Ratnagiri, set within a working Alphonso mango orchard. Ratnagiri is the Alphonso mango capital of India and a growing coastal-getaway destination for Mumbai/Pune travelers, but the property has no meaningful independent digital presence beyond listing sites and WhatsApp inquiries.

This concept site (`mango-villa/`) is a single-page editorial experience: a pinned "walk through the mango canopy" hero, botanical branch linework, saffron bloom, a 58vh culinary interlude, staggered suite reveals, and a floating booking dock with drawer. It is intentionally `noindex, nofollow` — a design pitch, not a public launch — so this audit treats it as a conversion and positioning blueprint for when the property goes live.

---

## 2. Market Positioning

| Dimension | Assessment |
|---|---|
| **Primary segment** | Mumbai/Pune weekenders, mango-season travelers (March–June), slow-tourism couples |
| **Secondary segment** | Workation travelers, small family reunions, Alphonso food-tourism guests |
| **Price tier** | Mid-range homestay ($$) |
| **Differentiator** | Working mango orchard, Alphonso season immersion, family-run hospitality, Konkan coastal setting |
| **Competitive set** | Ratnagiri homestays, Goa beach resorts (longer drive), Konkan farm-stays, Airbnb in Ratnagiri |
| **Weakness vs. comp set** | No independent website; discovery depends on OTAs, WhatsApp word-of-mouth, listing sites |
| **Opportunity** | Own "Alphonso season retreat" narrative; direct WhatsApp + IPMS247 booking; seasonal mango-tourism content |

---

## 3. SEO Audit (pre-launch readiness)

| Element | Status | Recommendation |
|---|---|---|
| Indexing | Intentionally `noindex, nofollow` | Flip to indexable on public launch; keep disclaimer |
| Title tags | Concept present | "The Mango Villa — Alphonso Mango Orchard Homestay, Ratnagiri" |
| Meta descriptions | Concept present | 150–160 char, Ratnagiri + mango orchard + family homestay |
| H1 | Concept present | One H1: "An orchard sanctuary in the heart of Ratnagiri" |
| Image alt text | Concept present | Descriptive alt with villa/mango/orchard context |
| Schema.org | None | Add Hotel, LodgingBusiness, Offer, BreadcrumbList on launch |
| Page speed | Optimized (WebP, responsive images) | Keep sharp pipeline; preload hero image |
| Mobile usability | Tested (390×844) | No horizontal overflow; dock stacks to 2-column |
| Local SEO | Not started | Google Business Profile, Ratnagiri tourism directories |
| Canonical tags | N/A (single page) | Self-referencing canonical on launch |

### Seasonal SEO opportunity
- Alphonso season (March–June) is a high-intent window: "mango farm stay Ratnagiri", "Alphonso orchard homestay", "Ratnagiri mango season resort"
- Off-season (July–February): "Konkan weekend getaway", "Ratnagiri beach homestay", "monsoon stay Ratnagiri"

---

## 4. Conversion & UX (concept verified)

- **Honest two-step booking handoff** — live IPMS247 engine OR prefilled WhatsApp (`+91 84229 26232`), never a fake "book now" that dead-ends.
- **Floating booking dock** — persistent check-in/check-out/guests; drawer opens with today +7/+9 defaults, one-night minimum validation.
- **Guest/room state** — adults/children/room selection carried into WhatsApp prefill and IPMS247 submit.
- **Drawer UX** — scroll lock, Escape/backdrop close, focus trap and focus return, Tab cycling.
- **Reduced motion** — static hero (no pin), visible headings, reset parallax.

---

## 5. Recommended Next Steps (public launch)

1. Remove `noindex, nofollow`; add self-referencing canonical.
2. Create Google Business Profile; list on Ratnagiri/Konkan tourism directories.
3. Publish 4–6 seasonal journal posts (Alphonso season, monsoon Konkan, Ganpatipule day trip).
4. Add Hotel + LodgingBusiness + Offer schema; breadcrumb schema.
5. Connect WhatsApp Business API for inquiry tracking.
6. Set up IPMS247 rates/availability sync; test booking engine handoff.
7. Add guest-review section and cancellation policy page.
8. Compress all imagery via the existing `tools/build-images.mjs` sharp pipeline.

---

*This is an independent design concept, not the official The Mango Villa website. Intentionally `noindex, nofollow`. All photography and property details belong to The Mango Villa.*
