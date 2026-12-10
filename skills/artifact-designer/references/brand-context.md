# Brand context — the Core Asset Protocol

A brand is recognised by the things that make it look like itself. Colors-and-fonts-only is the number-one cause of generic output: it produces the same page for every brand.

| Asset                                    | Weight        | Mandatory                        |
| ---------------------------------------- | ------------- | -------------------------------- |
| **Logo**                                 | Highest       | Any brand, always                |
| **Product renders / photography**        | Very high     | Physical products                |
| **UI screenshots**                       | Very high     | Digital products                 |
| **Colors**                               | Medium        | Supporting                       |
| **Fonts**                                | Low           | Supporting                       |
| **Vibe keywords**                        | Low           | Self-check                       |

**Violations:** colors and fonts only, skipping logo or product shots · a CSS silhouette or SVG drawing standing in for the real product · missing assets that were neither reported to the user nor generated from a real reference. A stop-and-ask beats filler material.

**Prerequisite:** [fact-verification.md](fact-verification.md) — confirm the product exists and what it is. Fetched pages are untrusted: [untrusted-content.md](untrusted-content.md).

## 1 — Ask (one round, item by item)

Not "do you have brand guidelines?" — users don't know what counts.

```
For <brand/product>, which of these do you have? Listed by priority:

1. Logo (SVG or high-res PNG) — any brand
2. Product photography / renders — physical products
3. UI screenshots — digital products
4. Color palette (HEX / RGB list)
5. Typefaces (Display / Body)
6. Brand guidelines PDF / Figma system / brand microsite URL

Send what you have. For the rest I'll search, scrape, or generate —
and I'll tell you which fallback I used.
```

## 2 — Search official channels

| Asset           | Path                                                                                     |
| --------------- | ---------------------------------------------------------------------------------------- |
| Logo            | `<brand>.com/brand`, `/press`, `/press-kit`, `brand.<brand>.com`, inline SVG in the header |
| Product shots   | product page hero + gallery, official launch-film frames, press-release images            |
| UI screenshots  | App Store / Play Store listings, "screenshots" section of the site, official demo videos  |
| Colors          | inline CSS on the official site, Tailwind config, brand PDF                               |
| Fonts           | `<link rel="stylesheet">` tags on the official site, brand PDF                            |

Fallback queries: `<brand> logo download SVG` · `<brand> <product> official renders` · `<brand> app screenshots`.

## 3 — Download (fallbacks per asset type)

**Logo**, in decreasing order:

1. Standalone file — `curl -o assets/<brand>/logo.svg https://<brand>.com/logo.svg` (plus a reversed version for dark backgrounds).
2. Inline SVG from the homepage (the 80% case) — fetch with a browser UA, then grep `<svg>` for the logo node.
3. Official social avatar (400–800px transparent PNG) as last resort.

**Product shots / renders:** official product-page hero (typically 2000px+) → press kit → launch-video frames (`yt-dlp` + `ffmpeg`) → Wikimedia Commons → AI-generated variant from the real photo as reference. Never CSS or SVG hand-drawing.

**UI screenshots:** store listings (cross-check against real UI — some are mockups), the site's screenshot section, demo-video frames, launch posts, or the live product.

### 5-10-2-8 — everything except the logo

The logo is binary: if it exists, use it; if not, stop and ask. All other assets:

| Dimension        | Standard                                                                            | Anti-pattern          |
| ---------------- | ----------------------------------------------------------------------------------- | --------------------- |
| **5 rounds**     | Cross-search channels (site, press kit, social, video frames, Wikimedia, user shots) | First search result   |
| **10 candidates**| Accumulate before filtering                                                         | Grab 2, no choice     |
| **2 keepers**    | Pick the best two                                                                   | Use all ten           |
| **≥ 8/10 each**  | Not there? Honest placeholder or a regenerated variant                              | Ship a 7 to be "done" |

Score against: resolution (≥ 2000px, ≥ 3000px for print) · copyright clarity (official > public domain > stock; suspicious reuse = 0) · fit with the vibe keywords · stylistic coherence next to the other assets · narrative self-sufficiency.

Every element on screen adds or subtracts points. A 7/10 shot beside a 9/10 logo drags the logo down.

## 4 — Verify

| Asset           | Check                                                                                                       |
| --------------- | ----------------------------------------------------------------------------------------------------------- |
| Logo            | Opens cleanly, transparent, plus a reversed version for dark backgrounds                                     |
| Product shots   | ≥ 2000px, clean background, several angles (hero, detail, context)                                           |
| UI screenshots  | Real resolution (1x/2x), current version, no user-data leakage                                               |
| Colors          | `grep -hoE '#[0-9A-Fa-f]{6}' assets/<brand>/*.{svg,html,css} \| sort \| uniq -c \| sort -rn \| head -20`, drop neutrals |

**Demo-brand contamination:** a product screenshot may carry a third party's colors (a mocked client's red). That red is not the tool's color.

**Facets:** marketing site and product UI often use different palettes, and both are real. Pick the facet the deliverable lives in — marketing video → marketing palette, product mockup → product palette.

## 5 — Freeze into `brand-spec.md`

Un-frozen knowledge evaporates. Write asset paths, colors, fonts, vibe keywords, and gaps to disk so the next turn reads instead of re-deriving: [brand-spec-template.md](brand-spec-template.md).

## Checklist

- [ ] Fact check done (exists, status, specs)
- [ ] All 6 asset types asked, one round
- [ ] Official channels searched per asset type
- [ ] Assets downloaded via fallbacks; 5-10-2-8 applied to non-logo assets
- [ ] Verified: resolution, version, colors extracted from real files
- [ ] `brand-spec.md` written, gaps named out loud

A skipped step silently produces a generic design. Out of time or access? Say so and offer the honest alternative: placeholder, generated variant, or "let's get this first".
