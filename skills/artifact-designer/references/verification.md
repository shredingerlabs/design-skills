# Verification — a real browser load

"Looks right in my head" is a guess. A font that 404s, a React error, unscaled content on a small viewport: each costs the user a round trip.

## The loop

1. **Load the HTML in a real browser** — host preview, headless browser, browser MCP, whatever the environment offers.
2. **Read the console.** Any red error, 404, or React mount warning is a bug. Fix, reload.
3. **Test scaling** — resize the viewport; fixed-size content letterboxes and controls stay usable.
4. **Click the primary flow** — sign-up, onboarding, core interaction. Don't infer handlers from code.
5. **Check font loading** — system-font fallback where a brand font belongs means a silent CDN failure.

Done only when all five pass.

## Console clean

No 404s, no `Uncaught …`, no missing-`key` warnings, no CORS/CSP errors on fonts or images, no mixed content. Yellow deprecation warnings are tolerable; red never is.

## Per format

**Deck** — prev/next and keyboard both work · counter updates · index persists across refresh · letterboxes below 1920px · body ≥ 24px, headers ≥ 64px · `data-screen-label` 1-indexed · speaker notes follow the slide index.

**Prototype** — primary flow end-to-end without errors · inputs accept text and update state · hover/focus/active defined · no `scrollIntoView` · device frame matches the platform.

**Animation** — scrubber spans the full duration · play/pause toggles · position persists · no visible frame drops · loops or holds the final frame (not a frozen mid-state).

**Canvas** — every cell labeled with what it explores · equal sizes · background doesn't fight the variants · nothing cropped by cell overflow.

## When a check fails

Fix the root cause — wrong font URL, bad prop, Babel scope bug. Never hide the element with `display: none`, swallow the error in try/catch, drop the font import, or skip the click-through. Each is a silent "later" that makes the artifact brittle.

## Match the check to the change

A CSS value edit gets a local visual check. A new flow gets a click-through. A new scaffold gets a full pass. Asked mid-task ("check the spacing on slide 3")? Verify now, report, continue — while the context is fresh.

Speculative screenshots and full click-throughs after a one-line change waste context; shipping unloaded work wastes the user's time.
