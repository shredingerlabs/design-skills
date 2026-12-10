---
name: theme-factory
description: Themes artifacts (slide decks, docs, reports, HTML pages) with one of ten preset color-and-font themes in themes/, or a generated custom one. Use when an artifact needs styling, when a theme must be chosen, or when an existing artifact already carries one.
---

# Theme Factory

A theme is four hex colors plus a header/body font pairing. Ten presets live in `themes/`, one file each; `theme-showcase.pdf` renders them all.

## Presets

| Theme | File | Fits |
| --- | --- | --- |
| Ocean Depths | `ocean-depths.md` | corporate, financial, consulting |
| Sunset Boulevard | `sunset-boulevard.md` | creative pitches, marketing, events |
| Forest Canopy | `forest-canopy.md` | environmental, sustainability, outdoor |
| Modern Minimalist | `modern-minimalist.md` | tech, architecture, data |
| Golden Hour | `golden-hour.md` | restaurants, hospitality, autumn |
| Arctic Frost | `arctic-frost.md` | healthcare, clean tech, winter sports |
| Desert Rose | `desert-rose.md` | fashion, beauty, interiors |
| Tech Innovation | `tech-innovation.md` | startups, software launches, AI |
| Botanical Garden | `botanical-garden.md` | food, farms, natural products |
| Midnight Galaxy | `midnight-galaxy.md` | gaming, nightlife, entertainment |

## Choose and apply

1. **Artifact already themed**: keep its theme and change only what the user asked for. A different theme is a fresh choice, taken only when the user asks for one.
2. **User named a theme**: the name is a match even abbreviated or misspelled; take the row closest to it.
3. **No theme named**: display `theme-showcase.pdf` unchanged for the user to view, ask which theme, and wait for an explicit choice.
4. **No preset fits**: go to Custom theme.
5. **Apply**: read the row's file, then set every slide or page to its palette and fonts — hex codes for backgrounds, text, and accents, header font for titles, body font for text.

Done when every slide or page carries only that theme's four colors and two fonts, and every text/background pair stays readable.

## Custom theme

When none of the ten presets fit:

1. Name it for the pairing it encodes, in the style of the presets.
2. Choose four hex colors and a header/body font pairing that fit the artifact's subject and audience.
3. Write `themes/<slug>.md` with the presets' sections: Color Palette, Typography, Best Used For.
4. Show it to the user, wait for approval, then Apply it.

Done when the new file carries those three sections and the user has approved it.
