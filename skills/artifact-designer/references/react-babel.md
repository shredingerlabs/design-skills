# React + Babel for inline-JSX prototypes

No build step, but four traps fail silently. Copy these loaders exactly — versions, integrity hashes, order.

```html
<script src="https://unpkg.com/react@18.3.1/umd/react.development.js"
  integrity="sha384-hD6/rw4ppMLGNu3tX5cjIb+uRZ7UkRJ6BPkLpg4hAu/6onKUg4lLsHAs9EBPT82L"
  crossorigin="anonymous"></script>
<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"
  integrity="sha384-u6aeetuaXnQ38mYT8rp6sbXaQe3NL9t+IBXmnYxwkUI2Hw4bsp2Wvmx4yRQF1uAm"
  crossorigin="anonymous"></script>
<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"
  integrity="sha384-m08KidiNqLdpJqLq95G/LEi8Qvjl/xUYll3QILypMoQ65QorJ9Lvtp2RXYGBFj1y"
  crossorigin="anonymous"></script>
```

Babel after React and ReactDOM. Unpinned URLs (`react@18`) occasionally serve a different build; a typo'd hash makes the browser drop the script silently, and you then debug a phantom `React is not defined` inside correct JSX. Wrong version? Fetch the real hash, never guess.

Import JSX with `<script type="text/babel" src="components.jsx">` — **never** `type="module"` (silent evaluation failures in some browsers).

## Trap 1 — style-object collisions

All Babel scripts share one global scope, so a second top-level `const styles = {...}` silently redeclares the first; components then render with the wrong object or throw `Cannot read property 'foo' of undefined`, with no error at the collision.

Name style objects per component (`terminalStyles`, `sidebarStyles`), or use inline styles.

## Trap 2 — scripts don't share scope

Each script transpiles in its own context, so a component defined in `components.jsx` is not visible in `app.jsx` just because both loaded.

Export explicitly and treat `window` as the module system:

```jsx
// components.jsx
Object.assign(window, { Terminal, Line, Spacer, Gray });

// app.jsx
const { Terminal, Line, Spacer, Gray } = window;
```

## Trap 3 — `scrollIntoView` breaks embedded previews

It can scroll the embedding app, not just the iframe, and the preview jumps. Use `element.scrollTop = n`, `element.scrollTo(...)`, or `parent.scrollTop`.

## Trap 4 — integrity hashes must match byte-for-byte

See above: silent script drop, misleading `React is not defined`.

## Layout

```
prototype/
├── index.html       # pinned loaders + script tags
├── components.jsx   # reusable pieces, exported to window
├── app.jsx          # screens and top-level layout
├── styles.css       # reset, font imports, globals
└── assets/
```

Over ~1000 lines, split by domain (one file per screen, or per component group) — targeted edits get unreliable above that.

## Optional libraries

```html
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/popmotion@11.0.5/dist/popmotion.min.js"></script>
<script src="https://unpkg.com/lucide@latest"></script>
```

Tailwind via CDN is fine for prototypes. Set the theme before the CDN script runs:

```html
<script>
  tailwind.config = { theme: { extend: {
    colors: { brand: { 500: '#D97757', 600: '#B85C3E' } },
    fontFamily: { display: ['Söhne', 'sans-serif'] },
  }}};
</script>
```

## Calling a model from the prototype (host-defined)

Some hosts expose a model bridge; the name below is a placeholder — check before relying on it, and always feature-detect.

```javascript
if (typeof window.host?.complete === 'function') {
  const text = await window.host.complete({ messages: [{ role: 'user', content: '...' }] });
} else { /* canned responses */ }
```

Caps, rate limits, and model choice are host-defined: show a loading state, treat it as best-effort.

## Before running

- [ ] Pinned React/ReactDOM/Babel with integrity hashes, Babel last
- [ ] Every style object uniquely named
- [ ] Shared components on `window`
- [ ] No `type="module"` on Babel scripts
- [ ] No `scrollIntoView`
