# Blaggregator RCade Reader - Design Spec

## Overview

A daily-edition RSS reader for the RCade arcade cabinet (336x262px). Fetches the Blaggregator Atom feed at build time, sanitizes and bakes article content into the static build, and presents it as a scrollable reader with three swappable visual themes.

No network access at runtime. No truncation of articles. No start screen — launches directly into the feed.

## Build Pipeline

### Prebuild Script (`scripts/fetch-feed.ts`)

Runs before `vite build`. Responsibilities:

1. Fetch `https://blaggregator.recurse.com/atom.xml?token=<TOKEN>` (token from `BLAGGREGATOR_TOKEN` env var)
2. Parse Atom XML
3. For each entry, sanitize HTML content with a strict allowlist:
   - **Allowed tags:** `p`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `ul`, `ol`, `li`, `pre`, `code`, `blockquote`, `em`, `strong`, `br`
   - **`<a>` tags:** Convert to `<span class="link">` (visually distinct, but inert — no navigation)
   - **Strip everything else:** images, iframes, scripts, tables, figures, video, audio, all event handler attributes
4. Write `src/data/feed.json`

**Libraries:** Use `fast-xml-parser` for Atom XML parsing and `sanitize-html` for HTML sanitization. Both are Bun-compatible.

### Data Shape (`src/data/feed.json`)

```json
{
  "buildDate": "2026-05-19",
  "postCount": 12,
  "posts": [
    {
      "title": "Building a Lisp in Rust",
      "author": "Sarah Chen",
      "date": "2026-05-18",
      "content": "<p>sanitized HTML content...</p>",
      "url": "https://original-blog-url.com/post"
    }
  ]
}
```

Posts are sorted by date descending (newest first), regardless of feed order.

### Build Command Chain

- `bun run fetch` — runs `scripts/fetch-feed.ts`
- `bun run build` — runs `vite build` (bundles app with inlined JSON data)
- GitHub Actions chains: fetch -> build -> deploy

## Runtime Application

### Technology

- DOM-based rendering (no canvas)
- TypeScript + Vite
- `@rcade/plugin-input-classic` for D-pad and buttons
- `@rcade/plugin-input-spinners` for spinner scroll input
- No external runtime dependencies beyond RCade plugins

### Views

**Article List (home screen):**
- Themed header showing edition date and post count
- Scrollable list of articles: title, author, date per entry
- Currently selected article is visually highlighted
- Control hints at bottom: `SPIN/DPAD scroll | A read | B theme`

**Article Reader:**
- Header with article title and author
- Scrollable sanitized HTML content
- Scroll progress indicator: thin bar at the right edge showing position within the article
- Control hints at bottom: `SPIN/DPAD scroll | B back`

### Controls

| Context       | Spinner         | D-pad Up/Down   | A Button       | B Button      |
|---------------|-----------------|------------------|----------------|---------------|
| Article list  | Scroll list     | Scroll list      | Open article   | Cycle theme   |
| Article reader| Scroll content  | Scroll content   | (none)         | Back to list  |

Spinner and D-pad up/down are redundant in both views — both scroll. This gives users flexibility based on preference.

### Scroll Behavior

**Article list:** D-pad and spinner move the selection one item at a time. Each spinner step = one item. No acceleration.

**Article reader:** D-pad and spinner scroll the content by a fixed step (~20px per tick). Spinners fire at ~60Hz when held, so scrolling feels continuous. No acceleration.

**Boundaries:** Scrolling stops at the top and bottom — no wrapping.

### Empty State

If `feed.json` contains zero posts, the article list shows a centered message: "No posts today. Check back tomorrow!" styled per the active theme.

### Themes

Three themes, cycled with B button on the article list. Current theme stored in `localStorage`.

**Magazine (default):**
- Warm sepia/cream background (`#f5f0e8`)
- Serif fonts (Georgia), body text ~9px, line-height 1.4
- Crimson accent (`#c44`) left border on the selected item
- Selected item gets a white background card with subtle border, slightly elevated from the list

**Newspaper:**
- Dark background (`#1a1a2e`)
- Clean sans-serif fonts
- Masthead with thick horizontal rules above and below the title ("THE RECURSE REVIEW")
- Light text on dark

**Terminal:**
- Black background (`#0a0a0a`)
- Green monospace text (`#0f0`)
- Numbered entries
- `>` cursor on selected item
- TUI aesthetic

Theme switching is implemented by toggling a CSS class on the root element (e.g., `theme-magazine`, `theme-newspaper`, `theme-terminal`). All three themes share the same HTML structure.

## GitHub Actions

### Workflow Triggers

- **Push to `main`/`master`** — deploy on code changes
- **Daily cron** — e.g., `0 6 * * *` (6am UTC) — rebuild with fresh feed content

### Secrets

- `BLAGGREGATOR_TOKEN` — the Atom feed authentication token

### Steps

1. Checkout code
2. Setup Bun (latest) + Node.js 20
3. `bun install`
4. `BLAGGREGATOR_TOKEN=${{ secrets.BLAGGREGATOR_TOKEN }} bun run fetch`
5. `bun run build`
6. Deploy to RCade via `fcjr/rcade/action-deploy@main`

## Local Development

- `.env` file at project root with `BLAGGREGATOR_TOKEN=<token>` (gitignored)
- `bun run fetch` reads from `.env` and fetches live feed
- `bun run dev` runs Vite dev server + RCade emulator
- Optionally commit a sample `src/data/feed.json` so the app works without the token (for contributors who don't have access)

### Keyboard Mapping (Local Dev)

Per RCade plugin conventions:

| Action          | Key |
|-----------------|-----|
| D-pad Up        | W   |
| D-pad Down      | S   |
| A Button        | F   |
| B Button        | G   |
| Spinner Left    | C   |
| Spinner Right   | V   |

## Out of Scope

- Following links / external navigation
- Images or media rendering in articles
- Player 2 controls
- Runtime network access
- Search or filtering of articles
- Article bookmarking or favorites
- Truncation of long articles

## Setup Notes

- Add `.env` and `.superpowers/` to `.gitignore` before first use
- Add `@rcade/plugin-input-spinners` to `package.json` dependencies
- Add `@rcade/input-spinners` to `rcade.manifest.json` dependencies
- Add `fetch` script to `package.json`: `"fetch": "bun run scripts/fetch-feed.ts"`

## File Structure

```
blaggregator-rcade/
  .env                          # Local token (gitignored)
  .github/workflows/deploy.yaml # CI: daily cron + push deploy
  scripts/
    fetch-feed.ts               # Prebuild: fetch + sanitize feed
  src/
    data/
      feed.json                 # Generated at build time
    main.ts                     # App entry point
    views/
      article-list.ts           # Article list view
      article-reader.ts         # Article reader view
    themes/
      styles.css                # All three themes in one file
    input.ts                    # Spinner + classic input handling
    types.ts                    # TypeScript types
    style.css                   # Base/reset styles
  index.html
  package.json
  vite.config.js
  rcade.manifest.json
```
