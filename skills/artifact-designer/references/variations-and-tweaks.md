# Variations and Tweaks

Design gives options, not an answer. Make the comparison productive.

## The variation set

3+ genuinely different directions, not three shades of one idea. Axes:

layout · typography · color · imagery (photo / illustration / none, full-bleed / contained) · interaction · metaphor (terminal / document / studio / workshop / assistant) · CSS texture and motion.

For a landing hero: **A Editorial** (serif, photograph, quiet CTA) · **B Product-forward** (mono, screenshot, tight rhythm) · **C Remix** (no hero image; the product's signature interaction *is* the hero).

Start basic, then bolder. Bold options show what's possible; basic ones give a baseline. Users often fuse them — basic structure with one bold element. That is the point.

## Presentation

| Varying                                        | Present as                          |
| ---------------------------------------------- | ----------------------------------- |
| One static element in ≥ 3 treatments           | Design canvas, labeled cells        |
| A prototype with minor variants                | Tweaks panel in one prototype       |
| A narrative angle (deck outlines, pitch)       | Labeled sections in one deck        |
| A major UX fork                                | Separate HTML files, linked         |

Never N copies of the whole artifact when one file with Tweaks works — every future change multiplies.

## Tweaks protocol

In-artifact controls for color, type, copy, layout, feature flags. Off = the design looks final.

### With a host toolbar

1. **Register first, announce second.** A `postMessage` availability sent before the handler exists loses the host's activate message.

```javascript
window.addEventListener('message', (e) => {
  if (e.data?.type === '__activate_edit_mode') showTweaksPanel();
  if (e.data?.type === '__deactivate_edit_mode') hideTweaksPanel();
});
window.parent.postMessage({ type: '__edit_mode_available' }, '*');
```

2. **Persist through the host** on every change:

```javascript
window.parent.postMessage({ type: '__edit_mode_set_keys', edits: { [key]: value } }, '*');
```

3. **Mark the defaults** so the host can rewrite them on disk:

```javascript
const TWEAK_DEFAULTS = /*EDITMODE-BEGIN*/{
  "primaryColor": "#D97757",
  "fontSize": 16,
  "dark": false,
  "variant": "A"
}/*EDITMODE-END*/;
```

Markers: valid JSON (double quotes), exactly one block, inline in the root HTML file.

### Standalone

No host toolbar → floating in-page panel, `localStorage` instead of `postMessage`:

```javascript
const TWEAKS = loadTweaksFromStorage() ?? { primaryColor: '#D97757', fontSize: 16, dark: false, variant: 'A' };
function onTweakChange(key, value) {
  TWEAKS[key] = value; applyLive(key, value);
  localStorage.setItem('tweaks', JSON.stringify(TWEAKS));
}
```

Start from [../assets/tweaks-starter.html](../assets/tweaks-starter.html).

### UI

Bottom-right floating panel titled "Tweaks", collapsible, draggable, related controls grouped, no tabs or scroll. Inline gear handles on hover when a tweak belongs to one element; a top toolbar only when there are many.

Unspecified → expose 3–5: primary color, typography, density, variant cycle, copy tone, one feature flag. Specified → exactly that plus 1–2 bonus.

### Cycling variants

One element with alternatives inside a larger design → a variant tweak, not copies:

```javascript
{heroVariant === 'A' && <HeroEditorial/>}
{heroVariant === 'B' && <HeroProduct/>}
{heroVariant === 'C' && <HeroRemix/>}
```

## Unanswered variation count

Ask — it is the most commonly mis-answered question. If you must commit: **3**, conservative → novel, with a note that more are cheap in any direction.
