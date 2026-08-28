# Rob Kirkus Heating & Air — demo site

Demo single-page site built by Wilson Innovations for pitch purposes. Not the client's site, not live
for them yet — `<meta name="robots" content="noindex">` is in place and must be removed if it ships.

## Provenance

- **Wave:** 81 (south file), lead index 9
- **Built:** 2026-08-28
- **Live demo:** https://wilsoninnovations.net/rob-kirkus-heating-air/
- **Tier:** 1 — Clean Slate (trust trade)
- **Business:** Rob Kirkus Heating & Air — heating & air conditioning, Port Charlotte, FL
- **Owner:** Rob Kirkus (owner-named business — his name on the door is the positioning)
- **Phone used everywhere:** (941) 625-6221 (matched at enrichment; landline)
- **Google:** 5.0 from 15 reviews — full rating display allowed
- **Existing website:** none at enrichment (re-check before the call)

## Build notes

- **Palette:** "kirkus blue" — deep petrol navy (`#07182A` → `#3E92CE`) on cool-white surfaces, with a
  warm amber accent (`#E8A317` / `#C9820A`) carrying every primary CTA. Deliberately pushed away from
  the wave-79 North Port HVAC sibling (nova-air-cooling: ultramarine + coral) and from ac-pro-service
  (glacier/ember). No coral anywhere.
- **Structure** (also differentiated hard from nova-air): light split hero with an offset photo card and
  a "15 jobs" proof badge instead of a dark full-bleed hero; numbered service rows instead of an icon-card
  grid; a dark pull-quote proof band; a second-opinion split; a landlord/flipper lane; a photo-backed
  service-area band. No gallery grid (no owner photos exist — see below). No bottom call bar.
- **Fonts:** Dorsa (display) + Inter (body). Dorsa was live-verified on `fonts.googleapis.com/css2` and
  is absent from the rest of the portfolio.
- **Dorsa tuning (documented, as required):** Dorsa is ultra-condensed and ships a single 400 weight.
  Three adjustments were needed for legibility:
  1. Headline measure widened to `22ch` and sizes run much larger than a normal display face
     (`clamp(4.4rem, 9vw, 6.4rem)` for h1) — otherwise the ch-based measure broke the H1 into three
     dense lines. H1 is 2 lines at 390px and at 1440px.
  2. **All numerals moved off Dorsa onto Inter 800** — its condensed digits read as vertical strokes
     ("15" looked like "|5", "01" like "||"). Affects the hero proof badge, the service row numbers and
     the reviews aggregate.
  3. **Header/footer brand name moved to Inter 800** — Dorsa's single light weight is too fine at
     header sizes. Dorsa now carries h1, section h2s and the CTA phone number only.
- **Reviews:** 2-column grid on desktop, 1-column on mobile. Quotes verbatim (original typos kept:
  "yo be in our home", "Very Happ."), attributed first name + last initial, no dates. One reviewer has
  no surname on the profile, so he is shown as "Michael". The only edit to any quote is the removal of
  emoji star glyphs from Ken T.'s review (wording untouched) — consistent with the rest of the portfolio.
  The aggregate (5.0 / 15) is a plain pill, never quote-styled.
- **No contact form** — phone and SMS CTAs only.
- **CSS base rule** includes `height:auto` on the base `img` rule (w81+ standard) so HTML width/height
  attributes cannot stretch a crop.
- **Verified:** puppeteer-core + Edge at true 390px, 1366×768, 1440×900 and 1440 full page. Zero
  horizontal overflow at every width. Full hero stack (eyebrow → H1 → sub → CTA pair → trust chip)
  above the fold at both 1440×900 and 1366×768. Reveals are JS-gated and all 26 render visible with
  JavaScript disabled. All motion behind `prefers-reduced-motion`.

## Image sources

No photos on the Google profile are attributable to this business by name-match (10 photos, 0 own), so
the build is stock-led with honest, literal alt text — nothing is captioned or implied to be Rob's own job.

Unsplash (free, non-premium; global dedup grep run against `websites/*/index.html`,
`websites/*/README.md` and `templates/*/index.html` immediately before download **and** again before
commit; perceptual-hash checked against the unknown-ID folders — closest match was a Hamming distance
of 51, i.e. no collision):

| File | Unsplash ID | Use |
| --- | --- | --- |
| `img/hero-driveway-condensers.jpg` | `photo-1765947388552-b33db4895cfd` | hero |
| `img/og-cover.jpg` | `photo-1765947388552-b33db4895cfd` | og/twitter card (1200×630 crop of the hero) |
| `img/condenser-wall-mount.jpg` | `photo-1757800159710-080b937f517d` | second-opinion split |
| `img/condenser-yard.jpg` | `photo-1746077688741-049e1d910411` | second-opinion split |
| `img/neighborhood-palms.jpg` | `photo-1782012670361-299bcf88c30a` | service-area band background |

All re-encoded with PIL, every file ≤ 350 KB. Every image was viewed before use; no visible phone
numbers, no competitor branding on any vehicle or unit.

## Facts deliberately left out

- **No hours anywhere on the site.** The Google profile lists none, and none were invented. The site
  says only that calling is the fastest way in.
- **No license number.** A CAC certification is likely but was not evidenced anywhere, so no license
  claim, badge or footer chip appears. Nothing to remove if it turns out he holds one — it just gets added.
- **No street address displayed.** 22471 New York Ave is a residential-grid address, so the site runs
  locality-lean: "Port Charlotte, FL" plus a service area of Port Charlotte, Punta Gorda and North Port.
  JSON-LD carries locality/region only, no street address and no `openingHoursSpecification`.
- **No years-in-business, no crew size, no pricing, no email.**

## Call items for Wilson

1. **Opener — no hours on Google.** His profile has no hours at all, so anybody searching at 9pm with a
   dead AC sees a listing that looks closed or abandoned. Cheap, concrete, and it is a CRM-worthy hook.
2. **The 15-job proof is the whole pitch.** A contractor who flips houses wrote that he has used Rob for
   "15 jobs or more". That review is the hero of the site — repeat professional work is the strongest
   signal a trade can show, and right now it is buried on page 3 of Google reviews instead of on a website.
3. **Second-opinion lane.** Ed C.'s review (installer wanted "major expenses and a 2-week delay"; Rob
   charged 1/3 and had it repaired in a week) is a whole service offer he is not advertising anywhere.
4. **Verify the CAC license number** on the call — it goes in the footer the moment he gives it.
5. **Painted-phone check.** Confirm the number painted on his truck matches (941) 625-6221 before
   showing the demo; every CTA, `tel:`, `sms:` and the JSON-LD use that number.
6. **Re-check website status** at call time — verified as none at enrichment.
7. He is the brand: "Rob and his crew". Lead with accountability — his name is on the company, so the
   site is built around the record rather than around a logo.
