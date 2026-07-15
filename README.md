# atulrauthan-resume

A single-page resume site for Atul Rauthan, Enterprise Architect.

**Live source:** [`index.html`](index.html)

## What this is

One self-contained HTML file. No build step, no dependencies, no framework, no
network requests. Open `index.html` in a browser and it works.

## Design

The page is laid out as a drafting sheet, borrowing from the vernacular of the
work itself: a monospace annotation rail carries orgs, dates, and locations
while the content field sits offset to the right.

- **Palette:** cool slate paper with a single annotation-rust accent
  (`#ad3f1b` light, `#e8734a` dark). Every text/background pair passes
  WCAG AA in both themes; the lowest ratio is 4.87:1.
- **Type:** system grotesk for content, system monospace for the annotation
  layer. No webfonts, so nothing to load and nothing to fall back from.
- **Themes:** follows the OS by default. The `LIGHT`/`DARK` switch in the nav
  overrides it and persists to `localStorage`.

## Structure

Everything lives in `index.html`:

| Part | Where |
| --- | --- |
| Design tokens (both themes) | `:root` custom properties at the top of `<style>` |
| Early script (theme + reveal, pre-paint) | first `<script>`, before the content |
| Content | `<nav>` and `<main>` |
| Behaviour | final `<script>` |

## Accessibility and robustness

- Content is visible by default. The reveal animation only engages once script
  has confirmed `IntersectionObserver` exists, so no-JS never yields a blank
  page.
- If the observer is present but never fires, a 4s fallback reveals everything
  and settles the figures to their real values.
- All motion is gated behind `prefers-reduced-motion`.
- Scroll effects use native CSS scroll-driven timelines behind `@supports`, so
  unsupported browsers get a clean static page rather than a broken one.
- A print stylesheet collapses the page to black-on-white for save-to-PDF.

## Editing

Content is plain HTML in `<main>` — edit it directly.

Note that a copy of this page is also published as a Claude Artifact. That host
injects its own `<!doctype>`, `<head>`, and `<body>`, so the artifact source
omits them while `index.html` here is a complete standalone document. If you
change one, mirror the change in the other.

## Publishing

To serve this from GitHub Pages: **Settings → Pages → Source: `main`, folder
`/ (root)`**. It will publish at `https://atulr5124.github.io/atulrauthan-resume/`.

## Contact

Email and LinkedIn are in the page footer. The phone number is deliberately
kept out of this public repository.
