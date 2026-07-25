# WaGo Enterprise — Next.js

This is your original static site (HTML/CSS/JS) converted into a
Next.js 14 (App Router) project.

## What changed vs. the original

- `index.html` → split into `app/layout.js` (the `<html>`/`<head>` shell,
  Font Awesome link, page `<title>`/metadata) and `app/page.js` (everything
  that was inside `<body>`, converted to JSX: `class` → `className`,
  inline `style="..."` strings → `style={{ ... }}` objects, SVG attributes
  like `stroke-width` → `strokeWidth`, and all `<img>`/`<br>`/etc. tags
  self-closed).
- `theme.css`, `navbar.css`, and `home.css` are concatenated (in that
  same load order) into `app/globals.css` and imported once in
  `app/layout.js` — no visual/behavioral change, just how Next.js loads them.
- `script.js` → `app/useSiteEffects.js`, a `"use client"` React hook
  (`useEffect`) that runs the exact same logic (stat counters,
  testimonials carousel, hero tilt, live status feed, mobile sliders,
  hamburger menu, scroll-based navbar, scroll-reveal animations) after
  the page mounts, with proper `cleanup` on unmount (removes listeners /
  clears timers — the original `DOMContentLoaded` listeners never did
  this, which is fine for a plain static page but matters in React).
- `app/page.js` is a Client Component (`"use client"`) because it calls
  `useSiteEffects()`, which relies on the browser DOM (`document`,
  `window`, `IntersectionObserver`, etc.).

## Missing image assets

The original site referenced `assets/images/toyota.png`, `sony.png`,
`mitsubishi.png`, `rakuten.png`, and `softbank.png`, but those image
files weren't part of what you gave me — only the HTML/CSS/JS. Drop
them into `public/assets/images/` (see the README.txt placeholder
already sitting in that folder) and they'll load automatically at
`/assets/images/<file>.png`, since Next.js serves everything in `public/`
from the site root.

## Getting started

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Build for production

```bash
npm run build
npm start
```

## Deploying

This is a completely standard Next.js app, so it deploys as-is to
Vercel, Netlify, or any Node host:

```bash
vercel
```
(or connect the repo in the Vercel/Netlify dashboard)
