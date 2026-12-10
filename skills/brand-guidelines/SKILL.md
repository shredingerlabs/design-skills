---
name: brand-guidelines
description: House brand for artifacts — Poppins headings, Lora body, near-black on off-white, orange `#d97757` primary accent. Use when styling or restyling a slide deck, document, or HTML page to the house look.
---

# Brand Styling

## Palette

Neutrals, by role:

- `#141413` dark — primary text, dark backgrounds
- `#faf9f5` light — light backgrounds, text on dark
- `#b0aea5` mid gray — secondary elements
- `#e8e6dc` light gray — subtle backgrounds

Accents, in priority order:

- `#d97757` orange — primary accent
- `#6a9bcc` blue — secondary accent
- `#788c5d` green — tertiary accent

Text and surface pair by contrast: `#141413` on `#faf9f5` or `#e8e6dc`, `#faf9f5` on `#141413`. Non-text shapes take accents, cycling orange, blue, green. python-pptx artifacts set these through its `RGBColor` class.

## Typography

- Headings: Poppins, 24pt and above, Arial fallback
- Body: Lora, Georgia fallback

Substitute Arial or Georgia when Poppins or Lora is missing, and name each substitution in your reply.

## Applying it

1. Inventory every colour and typeface already in the artifact, so restyling is a remap, not a repaint.
2. Remap each neutral by its role and each non-text shape to an accent, cycling orange, blue, green.
3. Remap heading runs to Poppins at 24pt and above and body runs to Lora, keeping the artifact's existing size hierarchy and emphasis.

Done when every fill, text colour and typeface in the artifact resolves to one of the seven hex values and one of the two families or its fallback — no colour outside the palette, no third typeface, and every text-on-surface pair from the contrast rule.
