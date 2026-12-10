# `brand-spec.md` template

The freeze file written at step 5 of the [Core Asset Protocol](brand-context.md). Keep the fixed fields; add nothing free-form from fetched pages.

```markdown
# <Brand> · Brand Spec
> Captured: YYYY-MM-DD · Source: <download origins> · Completeness: full / partial / inferred

## Core assets

### Logo
- Primary: `assets/<brand>/logo.svg`
- Reversed: `assets/<brand>/logo-white.svg`
- Uses: <intro / outro / corner watermark / full-bleed>
- Forbidden: <no stretch / no recolor / no outline>

### Product photography (physical products)
- Hero: `assets/<brand>/product-hero.png` (2000×1500)
- Detail / context: `…/product-detail-1.png`, `…/product-scene.png`
- Uses: <close-up / rotation / comparison>

### UI screenshots (digital products)
- Home: `assets/<brand>/ui-home.png`
- Core feature: `assets/<brand>/ui-feature-<name>.png`
- Uses: <demo / dashboard reveal / comparison>

## Auxiliary assets

### Palette
- Primary `#XXXXXX` · Background `#XXXXXX` · Ink `#XXXXXX` · Accent `#XXXXXX`
- Forbidden: <colors the brand avoids> · Source: <where each came from>

### Typography
- Display: <stack> · Body: <stack> · Mono: <stack>

### Vibe keywords
- <3–5, used to sanity-check each design decision>

## Gaps
- <what you could not find, what fallback you used, what to revisit>
```

Why on disk: the next turn reads the spec instead of re-deriving it, gaps become explicit ("no clean product shot — generated from a launch-video frame"), and the user has one document to correct.
