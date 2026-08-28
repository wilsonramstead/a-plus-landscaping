# A Plus Landscaping — demo site

Demo build for **A Plus Landscaping**, North Port, FL.
Single self-contained `index.html` + self-hosted `img/`. No build step, no dependencies.

- **Live demo:** https://wilsoninnovations.net/a-plus-landscaping/
- **Wave:** 81 (south file), lead index 5
- **Built:** 2026-08-28
- **Tier:** 1 — Clean Slate (no existing website)
- **Status:** demo (`<meta name="robots" content="noindex">` is set — remove when the site goes live)

## Business facts (all from the manifest record, nothing invented)

| Field | Value | Source |
|---|---|---|
| Phone | (941) 769-7261 | manifest — matched at enrichment |
| Locality | North Port, FL | manifest (street address deliberately withheld — see below) |
| Rating | 5.0 from 18 Google reviews | manifest (full display allowed at 5.0) |
| Hours | Mon–Fri 8:00 AM – 6:00 PM, Sat and Sun closed | manifest `hours` array |
| Owner | Mark | named in two separate reviews |
| Existing website | **none** | manifest `website_status: none`, verified at enrichment |

Services on the page are only those with direct review evidence:

- **Yard drainage** — assessment of "how to properly drain our yard and how much dirt we needed to
  create that drainage system" (Kathleen M.)
- **Chain link fence installation** (Kathleen M.)
- **Full landscaping projects** — "major project… the transformation is incredible" (Michael R.)
- **Shrub transplanting, new palm, careful digging around irrigation lines**, one-day completion (Linda C.)
- **Tree trimming**, repeat visits, cleans up after (Kristin S.)
- **Condo-community / board work**, responsive on bids, competitive price, leaves the area clean (Kathy B.)

No licenses, no founding year, no pricing, no email, no "free estimate" claim — none of that is
evidenced anywhere, so none of it appears on the page.

### Address privacy

**4185 Amari Rd, North Port is a residential address.** It appears nowhere on the page: no street
address, no map, no embed. The site is written as service-area only — North Port / Port Charlotte /
Venice — and the JSON-LD `PostalAddress` carries `addressLocality` + `addressRegion` only, with no
`streetAddress`.

## The trust centerpiece

The page leads on the **yard-drainage niche**, not on mowing. Directly under the hero, a dark band
carries Kathleen M.'s review quoted **verbatim**, with the drainage-engineering clause set in the
accent color:

> Mark came promptly when called for an estimate to make an assessment on *how to properly drain our
> yard and how much dirt we needed to create that drainage system*. He also installed a chain link
> fence. Please know there is an honest hardworking business man who stands behind his work.
> — Kathleen M.

Four more reviews run in a 2-column desktop grid (1-column mobile), first name + last initial, no
dates, wording untouched — including the original "preformed" spelling in Kathy B.'s review. The
5.0 × 18 aggregate is a plain stat strip, never styled as a quote.

## Images — 9 Unsplash stock, 0 own

The business has **no own photos available by name-match**, so the page is stock-led with honest
alt text and captions: no caption claims a photo is an A Plus job.

| File | Unsplash ID | What it shows |
|---|---|---|
| `hero-florida-street.jpg` | photo-1651590815406-d6d30e0c1aec | Florida street: live oaks, single-story home, mown lawns (also `og-cover.jpg`) |
| `standing-water-lawn.jpg` | photo-1776837048959-b7439cd9fdf7 | rainwater standing in puddles across a lawn |
| `excavator-drain-pipe.jpg` | photo-1759950344779-86b5aeb1349e | mini excavator on grass beside coiled black drainage pipe |
| `palm-bed-lawn.jpg` | photo-1759009237149-c0df7135f31f | palm planted in a circular flower bed in a lawn |
| `rock-trench-lawn.jpg` | photo-1759967495843-3edc416114a9 | rock-filled drainage trench across a mown lawn |
| `drain-basin-lawn.jpg` | photo-1721068062115-a8ccc44513d4 | square drain grate set flush into a lawn |
| `drain-grate-rock.jpg` | photo-1770827693899-59f5170870d0 | drain grate ringed with river rock |
| `community-grounds.jpg` | photo-1761418022194-cd930509f60f | condo building, palms, clipped shrubs, small fountain |
| `chain-link-fence.jpg` | photo-1593617056478-fcf0db0a5f20 | chain link fence along the edge of a green field |

Checks run before shipping:

- **Cross-portfolio ID dedup.** Every candidate ID was greped against `websites/*/index.html`,
  `websites/*/README.md` and `templates/*/index.html` before download and again before commit —
  **zero collisions**. No `premium_` assets used.
- **Perceptual-hash sweep** against the unknown-ID folders and the green/landscape siblings
  (woods-fencing, da-costa-construction, coastal-irrigation, out-fox-welding, marquez-pavers,
  polks-tree-lawn, tees-affordable-lawn-care, anthony-stone-landscaping, ram-landscaping,
  dcs-landscaping-hardscape, south-state-irrigation, a-plus-plumbing, acs-irrigation,
  all-florida-tree-care, coastal-arbor-care, mr-vincent-tree). **Minimum Hamming distance 20/64** —
  no near-duplicates.
- **Painted-phone check.** No phone number is legible in any shipped image, so nothing conflicts
  with (941) 769-7261. The one vehicle in frame (hero, far left) carries no readable decal.
- Every alt text was written after looking at the actual image; each file re-encoded with PIL,
  ≤340KB, progressive, self-hosted in `img/`.
- Candidates rejected on inspection included CGI renders, a branded UK building site, and
  non-Florida northern scenes.

## Design

- **Fonts:** Alumni Sans Inline One (display) + Karla (body) — the manifest's pre-assigned pair.
  The display face was live-verified on `fonts.googleapis.com/css2` on build day and confirmed
  absent from the rest of the portfolio (name, URL and `font-family` forms).
- **Palette:** fresh white + **report-card green** (`#0C7A45`) with a **graphite** dark band
  (`#141A1D`–`#2A353B`). No orange or terracotta anywhere, deliberately parting it from the
  same-region green lawn siblings — polk's white/green/**tangerine** and tee's lawn-green/**terracotta** —
  and from the name-adjacent a-plus-plumbing (navy/copper).
- H1 renders as exactly **2 lines at 390px** and at 360px; hero stack sits above the fold at 1440×900.
- Scroll reveals are JS-gated and JS-off safe (verified with JavaScript disabled: 21/21 reveal
  elements fully visible), gated behind `prefers-reduced-motion`, with a momentum-scroll safety sweep.
- Base `img` rule includes `height:auto` so the HTML width/height attributes cannot override the CSS
  aspect ratios and stretch the galleries.
- No contact form (phone/text CTAs only). No fixed bottom call bar. Reviews 2-col desktop, 1-col mobile.
- Zero horizontal overflow at 360px, 390px and 1440px; every link and button ≥44px tall.

## Call items for Wilson

1. **Hours conflict — ask Mark.** The manifest's structured `hours` array says **Mon–Fri 8–6,
   Saturday and Sunday closed**, but the manifest note summarizes it as "Mon–Sat 8–6". The page and
   the JSON-LD follow the structured array (weekdays only). Confirm which is right — it is a
   two-line change.
2. **Photos.** Zero own photos were available, so the whole page is stock. Ask Mark for project
   photos — especially a drainage job before/after and a shot of the machine on a yard. That single
   swap would lift this page more than anything else.
3. **Service area** is shown as North Port / Port Charlotte / Venice with a "call to check your
   address" hedge. Only North Port is directly evidenced — confirm the real run.
4. **Business name.** Kathy B.'s review names the company "A Plus Landscaping LLC". The site displays
   "A Plus Landscaping". Confirm which he wants on the header, footer, title and JSON-LD.
5. **The HOA/condo lane is live evidence.** A board member at The Colony at Sabal Trace in North Port
   wrote one of the reviews. Worth asking whether he wants more community/HOA work — that is a
   different pitch than homeowners, and the page already has a lane for it.
6. **Re-check website status at call time** — it was verified as *none* at enrichment, but leads age.

## Deploy

Static. GitHub Pages, `main` branch, root. `.nojekyll` present.
