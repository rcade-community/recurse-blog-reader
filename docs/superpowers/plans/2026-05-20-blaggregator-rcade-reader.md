# Blaggregator RCade Reader Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a daily-edition RSS reader for the RCade arcade cabinet that fetches the Blaggregator Atom feed at build time and presents articles with three swappable visual themes.

**Architecture:** A prebuild script (`scripts/fetch-feed.ts`) fetches and sanitizes the Atom feed into a JSON file. The Vite-bundled TypeScript app renders two DOM-based views (article list + article reader) with theme switching via CSS classes. Spinner and D-pad controls handle navigation and scrolling.

**Tech Stack:** TypeScript, Vite, Bun, `fast-xml-parser`, `sanitize-html`, `@rcade/plugin-input-classic`, `@rcade/plugin-input-spinners`

**Spec:** `docs/superpowers/specs/2026-05-19-blaggregator-rcade-reader-design.md`

---

## File Map

| File | Responsibility |
|------|---------------|
| `.gitignore` | Modify: add `.env`, `.superpowers/`, `src/data/` |
| `package.json` | Modify: add deps, scripts |
| `rcade.manifest.json` | Modify: add spinner dependency |
| `.github/workflows/deploy.yaml` | Modify: add cron trigger + fetch step |
| `scripts/fetch-feed.ts` | Create: prebuild feed fetcher + sanitizer |
| `src/types.ts` | Create: shared TypeScript types |
| `src/data/feed.json` | Create: sample data for dev (generated at build time in CI) |
| `src/input.ts` | Create: unified input handling (classic + spinner) |
| `src/main.ts` | Rewrite: app entry point, view routing, theme management |
| `src/views/article-list.ts` | Create: article list view |
| `src/views/article-reader.ts` | Create: article reader view |
| `src/style.css` | Rewrite: base/reset styles |
| `src/themes/styles.css` | Create: all three theme CSS definitions |
| `index.html` | Modify: add theme CSS import |

---

### Task 1: Project Setup — Dependencies and Configuration

**Files:**
- Modify: `.gitignore`
- Modify: `package.json`
- Modify: `rcade.manifest.json`

- [ ] **Step 1: Update `.gitignore`**

Add these lines to the end of `.gitignore`:

```
# Environment
.env

# Generated data
src/data/

# Superpowers
.superpowers/
```

- [ ] **Step 2: Install new dependencies**

Run:
```bash
bun add fast-xml-parser sanitize-html @rcade/plugin-input-spinners
bun add -d @types/sanitize-html
```

- [ ] **Step 3: Add `fetch` script to `package.json`**

In `package.json`, add to the `"scripts"` object:
```json
"fetch": "bun run scripts/fetch-feed.ts"
```

- [ ] **Step 4: Add spinner plugin to `rcade.manifest.json`**

Add to the `"dependencies"` array:
```json
{
  "name": "@rcade/input-spinners",
  "version": "1.0.0"
}
```

- [ ] **Step 5: Commit**

```bash
git add .gitignore package.json bun.lock rcade.manifest.json
git commit -m "setup: add dependencies and configuration for feed fetcher and spinner input"
```

---

### Task 2: Prebuild Feed Fetcher Script

**Files:**
- Create: `scripts/fetch-feed.ts`
- Create: `src/types.ts`

- [ ] **Step 1: Create shared types**

Create `src/types.ts`:

```typescript
export interface Post {
  title: string;
  author: string;
  date: string;
  content: string;
  url: string;
}

export interface FeedData {
  buildDate: string;
  postCount: number;
  posts: Post[];
}

export type ThemeName = "magazine" | "newspaper" | "terminal";

export function escapeHtml(text: string): string {
  const div = document.createElement("div");
  div.textContent = text;
  return div.innerHTML;
}
```

- [ ] **Step 2: Create the fetch script**

Create `scripts/fetch-feed.ts`:

```typescript
import { XMLParser } from "fast-xml-parser";
import sanitize from "sanitize-html";
import { mkdirSync, writeFileSync } from "fs";
import { join } from "path";
import type { FeedData, Post } from "../src/types";

const token = process.env.BLAGGREGATOR_TOKEN;
if (!token) {
  console.error("BLAGGREGATOR_TOKEN environment variable is required");
  process.exit(1);
}

const FEED_URL = `https://blaggregator.recurse.com/atom.xml?token=${token}`;

const SANITIZE_OPTIONS: sanitize.IOptions = {
  allowedTags: [
    "p", "h1", "h2", "h3", "h4", "h5", "h6",
    "ul", "ol", "li", "pre", "code", "blockquote",
    "em", "strong", "br",
  ],
  allowedAttributes: {},
  transformTags: {
    a: (tagName: string, attribs: sanitize.Attributes) => ({
      tagName: "span",
      attribs: { class: "link" },
    }),
  },
};

async function fetchFeed(): Promise<void> {
  console.log("Fetching feed...");
  const response = await fetch(FEED_URL);
  if (!response.ok) {
    throw new Error(`Failed to fetch feed: ${response.status} ${response.statusText}`);
  }

  const xml = await response.text();
  console.log("Parsing feed...");

  const parser = new XMLParser({
    ignoreAttributes: false,
    attributeNamePrefix: "@_",
  });
  const parsed = parser.parse(xml);

  const entries = parsed.feed?.entry;
  if (!entries) {
    console.log("No entries found in feed");
    const feedData: FeedData = {
      buildDate: new Date().toISOString().split("T")[0],
      postCount: 0,
      posts: [],
    };
    writeFeedData(feedData);
    return;
  }

  const entryList = Array.isArray(entries) ? entries : [entries];

  const posts: Post[] = entryList.map((entry: any) => {
    const title = entry.title || "Untitled";
    const author = entry.author?.name || "Unknown";
    const published = entry.published || "";
    const date = published ? new Date(published).toISOString().split("T")[0] : "";
    const rawContent = entry.summary || entry.content || "";
    const content = sanitize(rawContent, SANITIZE_OPTIONS);
    const link = Array.isArray(entry.link)
      ? entry.link.find((l: any) => l["@_rel"] === "alternate")?.["@_href"] || ""
      : entry.link?.["@_href"] || "";

    return { title, author, date, content, url: link };
  });

  // Sort by date descending
  posts.sort((a, b) => b.date.localeCompare(a.date));

  const feedData: FeedData = {
    buildDate: new Date().toISOString().split("T")[0],
    postCount: posts.length,
    posts,
  };

  writeFeedData(feedData);
  console.log(`Wrote ${posts.length} posts to feed.json`);
}

function writeFeedData(data: FeedData): void {
  const outDir = join(import.meta.dir, "..", "src", "data");
  mkdirSync(outDir, { recursive: true });
  writeFileSync(join(outDir, "feed.json"), JSON.stringify(data, null, 2));
}

fetchFeed().catch((err) => {
  console.error("Failed to fetch feed:", err);
  process.exit(1);
});
```

- [ ] **Step 3: Test the fetch script locally**

Create a `.env` file with your token:
```
BLAGGREGATOR_TOKEN=f6d75474203543ed8fc1398a6b7188f5
```

Run:
```bash
source .env && BLAGGREGATOR_TOKEN=$BLAGGREGATOR_TOKEN bun run fetch
```

Expected: `src/data/feed.json` is created with real feed data. Inspect it to verify posts have sanitized HTML content, correct titles/authors/dates.

- [ ] **Step 4: Commit**

```bash
git add scripts/fetch-feed.ts src/types.ts
git commit -m "feat: add prebuild feed fetcher with HTML sanitization"
```

---

### Task 3: Sample Feed Data for Development

**Files:**
- Create: `src/data/feed.sample.json`

- [ ] **Step 1: Create sample feed data**

Create `src/data/feed.sample.json` with realistic test data (this gets committed so the app works without a token):

```json
{
  "buildDate": "2026-05-20",
  "postCount": 5,
  "posts": [
    {
      "title": "Building a Lisp Interpreter in Rust",
      "author": "Sarah Chen",
      "date": "2026-05-20",
      "content": "<h2>Why Lisp?</h2><p>I have always been fascinated by the elegance of Lisp. During my batch at <span class=\"link\">Recurse Center</span>, I decided to build a Lisp interpreter from scratch using Rust.</p><p>The first step was implementing the tokenizer. Lisp's syntax is remarkably simple — everything is either an atom or a list enclosed in parentheses.</p><h3>The Tokenizer</h3><pre><code>fn tokenize(input: &str) -> Vec&lt;Token&gt; {\n    // Split on whitespace and parens\n}</code></pre><p>Once I had tokens, I moved on to parsing. The recursive descent parser was surprisingly straightforward because Lisp's grammar is so minimal.</p><blockquote><p>The beauty of Lisp is that the syntax <em>is</em> the abstract syntax tree.</p></blockquote><p>Next up: implementing <strong>tail call optimization</strong> so recursive functions don't blow the stack.</p>",
      "url": "https://example.com/lisp-in-rust"
    },
    {
      "title": "Week 3 at RC: Pairing on Parsers",
      "author": "Alex Kim",
      "date": "2026-05-19",
      "content": "<p>This week I paired with three different people on parser combinators. Each session taught me something new about how to think about parsing.</p><p>The key insight: parsers are just functions that take a string and return either a result or a failure. You can compose them like Lego bricks.</p><ul><li>Monday: built a JSON parser from scratch</li><li>Wednesday: explored PEG grammars</li><li>Friday: attempted to parse Markdown (much harder than expected)</li></ul><p>The Recurse Center's emphasis on pairing has completely changed how I approach problems. Explaining my thinking out loud forces me to be more rigorous.</p>",
      "url": "https://example.com/week-3-rc"
    },
    {
      "title": "My Journey into WebAssembly",
      "author": "Jordan Park",
      "date": "2026-05-18",
      "content": "<p>WebAssembly has been on my radar for years, but I never had the chance to seriously dive in until now.</p><h2>Getting Started</h2><p>I started with the <span class=\"link\">official WebAssembly spec</span> and worked through the text format by hand. Writing WAT (WebAssembly Text Format) feels like writing assembly, but with a safety net.</p><p>The stack-based execution model took some getting used to. Every operation pushes or pops values from the stack:</p><pre><code>(module\n  (func $add (param $a i32) (param $b i32) (result i32)\n    local.get $a\n    local.get $b\n    i32.add))</code></pre><p>My goal is to compile a subset of C to WASM by the end of my batch. Ambitious? Definitely. But that is the RC way.</p>",
      "url": "https://example.com/wasm-journey"
    },
    {
      "title": "Implementing TCP from Scratch",
      "author": "Maya Rodriguez",
      "date": "2026-05-17",
      "content": "<p>I decided to implement TCP from scratch to truly understand how reliable communication works over unreliable networks.</p><p>The three-way handshake was the easy part. The real complexity lives in:</p><ol><li>Flow control with sliding windows</li><li>Congestion avoidance algorithms</li><li>Retransmission timeouts</li></ol><p>I am using raw sockets in Linux, which means I get to see every packet. It is both illuminating and terrifying how much complexity sits between your <code>fetch()</code> call and the actual bytes on the wire.</p><blockquote><p>Networking is the art of making unreliable things reliable, and then making reliable things fast.</p></blockquote>",
      "url": "https://example.com/tcp-from-scratch"
    },
    {
      "title": "Notes on Category Theory for Programmers",
      "author": "Priya Sharma",
      "date": "2026-05-16",
      "content": "<p>I have been working through Bartosz Milewski's <em>Category Theory for Programmers</em> and wanted to share some notes.</p><h2>What is a Category?</h2><p>A category is a collection of objects and arrows (morphisms) between them, with two rules:</p><ul><li><strong>Composition:</strong> if there is an arrow from A to B and from B to C, there must be an arrow from A to C</li><li><strong>Identity:</strong> every object has an arrow to itself</li></ul><p>The beautiful thing is that this abstraction shows up everywhere in programming. Types are objects. Functions are arrows. Function composition is... composition.</p><h3>Functors</h3><p>A functor is a mapping between categories that preserves structure. In Haskell, <code>fmap</code> is the functor operation. In TypeScript, <code>Array.map</code> is a functor operation on the Array type.</p>",
      "url": "https://example.com/category-theory"
    }
  ]
}
```

- [ ] **Step 2: Commit**

```bash
git add src/data/feed.sample.json
git commit -m "feat: add sample feed data for development without token"
```

---

### Task 4: Input Handling Module

**Files:**
- Create: `src/input.ts`

- [ ] **Step 1: Create the input module**

Create `src/input.ts`. This wraps both RCade input plugins into a single interface and provides the consume-delta pattern for spinners (reference: `/Users/georgemandis/Projects/recurse/2026/gorillas_bas/src/input.ts`):

```typescript
import { PLAYER_1 } from "@rcade/plugin-input-classic";
import { PLAYER_1 as SPINNER_1 } from "@rcade/plugin-input-spinners";

export interface Input {
  up: boolean;
  down: boolean;
  a: boolean;
  b: boolean;
  spinnerDelta: number;
}

// Keyboard fallback for spinner when plugin isn't connected
let keyboardSpinnerDelta = 0;

window.addEventListener("keydown", (e: KeyboardEvent) => {
  if (e.key === "c" || e.key === "C") keyboardSpinnerDelta -= 1;
  if (e.key === "v" || e.key === "V") keyboardSpinnerDelta += 1;
});

export function getInput(): Input {
  const pluginDelta = SPINNER_1.SPINNER.consume_step_delta();
  const keyDelta = keyboardSpinnerDelta;
  keyboardSpinnerDelta = 0;

  return {
    up: PLAYER_1.DPAD.up,
    down: PLAYER_1.DPAD.down,
    a: PLAYER_1.A,
    b: PLAYER_1.B,
    spinnerDelta: pluginDelta + keyDelta,
  };
}
```

- [ ] **Step 2: Commit**

```bash
git add src/input.ts
git commit -m "feat: add unified input handling for classic controls and spinner"
```

---

### Task 5: Base Styles and Theme CSS

**Files:**
- Rewrite: `src/style.css`
- Create: `src/themes/styles.css`
- Modify: `index.html`

- [ ] **Step 1: Rewrite base styles**

Rewrite `src/style.css`:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 336px;
  height: 262px;
  overflow: hidden;
}

#app {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  position: relative;
}

.header {
  flex-shrink: 0;
  padding: 6px 8px;
  text-align: center;
}

.content {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  position: relative;
  scrollbar-width: none; /* Firefox */
}

.content::-webkit-scrollbar {
  display: none; /* Chrome/Safari */
}

.footer {
  flex-shrink: 0;
  padding: 3px 8px;
  font-size: 7px;
  text-align: center;
  opacity: 0.6;
}

.article-item {
  padding: 3px 8px;
  cursor: default;
}

.article-item .title {
  font-weight: bold;
  font-size: 9px;
  line-height: 1.3;
}

.article-item .meta {
  font-size: 7px;
  line-height: 1.3;
}

.article-body {
  padding: 6px 8px;
  font-size: 9px;
  line-height: 1.4;
  overflow-y: auto;
  scrollbar-width: none;
  height: 100%;
}

.article-body::-webkit-scrollbar {
  display: none;
}

.article-body h1,
.article-body h2,
.article-body h3,
.article-body h4,
.article-body h5,
.article-body h6 {
  font-size: 10px;
  margin: 6px 0 3px;
}

.article-body p {
  margin: 4px 0;
}

.article-body ul,
.article-body ol {
  margin: 4px 0;
  padding-left: 14px;
}

.article-body pre {
  font-size: 7px;
  padding: 4px;
  margin: 4px 0;
  overflow-x: hidden;
  white-space: pre-wrap;
  word-break: break-all;
}

.article-body code {
  font-size: 8px;
}

.article-body blockquote {
  padding-left: 6px;
  margin: 4px 0;
  font-style: italic;
}

.article-body .link {
  text-decoration: underline;
}

.scroll-indicator {
  position: absolute;
  right: 1px;
  top: 0;
  bottom: 0;
  width: 3px;
}

.scroll-indicator .thumb {
  position: absolute;
  width: 100%;
  border-radius: 1px;
  min-height: 8px;
}

.empty-state {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  text-align: center;
  padding: 20px;
  font-size: 10px;
}

.reader-header {
  flex-shrink: 0;
  padding: 6px 8px;
}

.reader-header .title {
  font-size: 10px;
  font-weight: bold;
  line-height: 1.3;
}

.reader-header .meta {
  font-size: 7px;
  margin-top: 2px;
}
```

- [ ] **Step 2: Create theme styles**

Create `src/themes/styles.css`:

```css
/* === MAGAZINE THEME (default) === */

.theme-magazine {
  background: #f5f0e8;
  color: #222;
  font-family: Georgia, "Times New Roman", serif;
}

.theme-magazine .header {
  border-bottom: 1px solid #ccc;
}

.theme-magazine .header .edition-title {
  font-size: 14px;
  font-weight: bold;
  font-style: italic;
  color: #333;
}

.theme-magazine .header .edition-meta {
  font-size: 7px;
  color: #999;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.theme-magazine .article-item {
  border-left: 3px solid transparent;
}

.theme-magazine .article-item.selected {
  background: #fff;
  border-left: 3px solid #c44;
  border-top: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
  border-right: 1px solid #ddd;
  border-radius: 2px;
}

.theme-magazine .article-item .title {
  color: #333;
}

.theme-magazine .article-item .meta {
  color: #888;
  font-style: italic;
}

.theme-magazine .footer {
  color: #aaa;
}

.theme-magazine .article-body .link {
  color: #c44;
}

.theme-magazine .article-body pre {
  background: #eee8dd;
}

.theme-magazine .article-body blockquote {
  border-left: 2px solid #c44;
  color: #555;
}

.theme-magazine .scroll-indicator .thumb {
  background: rgba(0, 0, 0, 0.2);
}

.theme-magazine .reader-header {
  border-bottom: 1px solid #ccc;
}

.theme-magazine .reader-header .meta {
  color: #888;
  font-style: italic;
}

/* === NEWSPAPER THEME === */

.theme-newspaper {
  background: #1a1a2e;
  color: #eee;
  font-family: system-ui, -apple-system, sans-serif;
}

.theme-newspaper .header {
  border-top: 3px solid #888;
  border-bottom: 3px solid #888;
  padding: 4px 8px;
}

.theme-newspaper .header .edition-title {
  font-size: 13px;
  font-weight: bold;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #fff;
}

.theme-newspaper .header .edition-meta {
  font-size: 7px;
  color: #888;
}

.theme-newspaper .article-item .title {
  color: #7cb3ff;
}

.theme-newspaper .article-item.selected {
  background: rgba(124, 179, 255, 0.1);
}

.theme-newspaper .article-item.selected .title {
  color: #fff;
}

.theme-newspaper .article-item .meta {
  color: #888;
}

.theme-newspaper .footer {
  color: #555;
}

.theme-newspaper .article-body .link {
  color: #7cb3ff;
}

.theme-newspaper .article-body pre {
  background: rgba(255, 255, 255, 0.05);
}

.theme-newspaper .article-body blockquote {
  border-left: 2px solid #7cb3ff;
  color: #aaa;
}

.theme-newspaper .scroll-indicator .thumb {
  background: rgba(255, 255, 255, 0.2);
}

.theme-newspaper .reader-header {
  border-bottom: 1px solid #333;
}

.theme-newspaper .reader-header .meta {
  color: #888;
}

/* === TERMINAL THEME === */

.theme-terminal {
  background: #0a0a0a;
  color: #0f0;
  font-family: "Courier New", Courier, monospace;
}

.theme-terminal .header {
  border-bottom: 1px solid #030;
}

.theme-terminal .header .edition-title {
  font-size: 10px;
  color: #0a0;
  text-transform: lowercase;
}

.theme-terminal .header .edition-meta {
  font-size: 7px;
  color: #070;
}

.theme-terminal .article-item .title {
  color: #0a0;
  font-size: 8px;
}

.theme-terminal .article-item .title::before {
  content: "  ";
}

.theme-terminal .article-item.selected {
  background: #030;
}

.theme-terminal .article-item.selected .title {
  color: #0f0;
}

.theme-terminal .article-item.selected .title::before {
  content: "> ";
}

.theme-terminal .article-item .meta {
  color: #070;
  font-size: 7px;
}

.theme-terminal .footer {
  color: #050;
}

.theme-terminal .article-body {
  color: #0a0;
  font-size: 8px;
}

.theme-terminal .article-body .link {
  color: #0f0;
  text-decoration: underline;
}

.theme-terminal .article-body pre {
  background: #030;
  color: #0f0;
}

.theme-terminal .article-body blockquote {
  border-left: 2px solid #070;
  color: #070;
}

.theme-terminal .scroll-indicator .thumb {
  background: #070;
}

.theme-terminal .reader-header {
  border-bottom: 1px solid #030;
}

.theme-terminal .reader-header .title {
  color: #0f0;
}

.theme-terminal .reader-header .meta {
  color: #070;
}
```

- [ ] **Step 3: Update `index.html` to import theme CSS**

Replace the current `index.html` with:

```html
<!doctype html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Blaggregator (The Game)</title>
  <link rel="stylesheet" href="/src/themes/styles.css" />
</head>

<body>
  <div id="app"></div>
  <script type="module" src="/src/main.ts"></script>
</body>

</html>
```

Note: `style.css` is imported via `main.ts` (already in the existing code pattern), and `themes/styles.css` is loaded via the HTML link tag so it's available before JS hydrates.

- [ ] **Step 4: Commit**

```bash
git add src/style.css src/themes/styles.css index.html
git commit -m "feat: add base styles and three theme definitions (magazine, newspaper, terminal)"
```

---

### Task 6: Article List View

**Files:**
- Create: `src/views/article-list.ts`

- [ ] **Step 1: Create the article list view**

Create `src/views/article-list.ts`:

```typescript
import { escapeHtml, type FeedData, type ThemeName } from "../types";

const THEME_TITLES: Record<ThemeName, string> = {
  magazine: "Blaggregator",
  newspaper: "THE RECURSE REVIEW",
  terminal: "blaggregator",
};

export function renderArticleList(
  container: HTMLElement,
  feed: FeedData,
  selectedIndex: number,
  theme: ThemeName,
): void {
  const header = document.createElement("div");
  header.className = "header";
  header.innerHTML = `
    <div class="edition-title">${THEME_TITLES[theme]}</div>
    <div class="edition-meta">${feed.buildDate} &bull; ${feed.postCount} posts</div>
  `;

  const content = document.createElement("div");
  content.className = "content";

  if (feed.posts.length === 0) {
    content.innerHTML = `<div class="empty-state">No posts today. Check back tomorrow!</div>`;
  } else {
    const list = document.createElement("div");
    list.className = "article-list";

    feed.posts.forEach((post, i) => {
      const item = document.createElement("div");
      item.className = `article-item${i === selectedIndex ? " selected" : ""}`;
      item.innerHTML = `
        <div class="title">${escapeHtml(post.title)}</div>
        <div class="meta">${escapeHtml(post.author)} &bull; ${post.date}</div>
      `;
      list.appendChild(item);
    });

    content.appendChild(list);
  }

  const footer = document.createElement("div");
  footer.className = "footer";
  footer.textContent = "SPIN/DPAD scroll | A read | B theme";

  container.innerHTML = "";
  container.appendChild(header);
  container.appendChild(content);
  container.appendChild(footer);

  // Scroll selected item into view within the overflow-y: auto container
  const selectedEl = content.querySelector(".article-item.selected");
  if (selectedEl) {
    const contentRect = content.getBoundingClientRect();
    const itemRect = selectedEl.getBoundingClientRect();
    if (itemRect.bottom > contentRect.bottom || itemRect.top < contentRect.top) {
      selectedEl.scrollIntoView({ block: "nearest" });
    }
  }
}
```

- [ ] **Step 2: Commit**

```bash
git add src/views/article-list.ts
git commit -m "feat: add article list view with themed header and selection"
```

---

### Task 7: Article Reader View

**Files:**
- Create: `src/views/article-reader.ts`

- [ ] **Step 1: Create the article reader view**

Create `src/views/article-reader.ts`:

```typescript
import { escapeHtml, type Post } from "../types";

export interface ReaderState {
  scrollTop: number;
  scrollHeight: number;
  clientHeight: number;
}

export function renderArticleReader(
  container: HTMLElement,
  post: Post,
  scrollTop: number,
): ReaderState {
  // Only re-render if article changed
  if (!container.querySelector(".reader-header") || container.dataset.postUrl !== post.url) {
    container.dataset.postUrl = post.url;

    const header = document.createElement("div");
    header.className = "reader-header";
    header.innerHTML = `
      <div class="title">${escapeHtml(post.title)}</div>
      <div class="meta">${escapeHtml(post.author)} &bull; ${post.date}</div>
    `;

    const wrapper = document.createElement("div");
    wrapper.className = "content";

    const body = document.createElement("div");
    body.className = "article-body";
    body.innerHTML = post.content;
    wrapper.appendChild(body);

    const indicator = document.createElement("div");
    indicator.className = "scroll-indicator";
    indicator.innerHTML = `<div class="thumb"></div>`;
    wrapper.appendChild(indicator);

    const footer = document.createElement("div");
    footer.className = "footer";
    footer.textContent = "SPIN/DPAD scroll | B back";

    container.innerHTML = "";
    container.appendChild(header);
    container.appendChild(wrapper);
    container.appendChild(footer);
  }

  // Apply scroll position
  const body = container.querySelector<HTMLElement>(".article-body")!;
  body.scrollTop = scrollTop;

  // Update scroll indicator
  const scrollHeight = body.scrollHeight;
  const clientHeight = body.clientHeight;
  const thumb = container.querySelector<HTMLElement>(".scroll-indicator .thumb")!;

  if (scrollHeight <= clientHeight) {
    thumb.style.display = "none";
  } else {
    thumb.style.display = "block";
    const thumbHeight = Math.max(8, (clientHeight / scrollHeight) * clientHeight);
    const thumbTop = (scrollTop / (scrollHeight - clientHeight)) * (clientHeight - thumbHeight);
    thumb.style.height = `${thumbHeight}px`;
    thumb.style.top = `${thumbTop}px`;
  }

  return { scrollTop: body.scrollTop, scrollHeight, clientHeight };
}
```

- [ ] **Step 2: Commit**

```bash
git add src/views/article-reader.ts
git commit -m "feat: add article reader view with scroll indicator"
```

---

### Task 8: Main App Entry Point — Wire Everything Together

**Files:**
- Rewrite: `src/main.ts`

- [ ] **Step 1: Rewrite `src/main.ts`**

This is the core app logic — view routing, input handling, theme management:

```typescript
import "./style.css";
import { getInput } from "./input";
import { renderArticleList } from "./views/article-list";
import { renderArticleReader, type ReaderState } from "./views/article-reader";
import type { FeedData, ThemeName } from "./types";

// Load feed data — try generated data first, fall back to sample
let feed: FeedData;
try {
  feed = (await import("./data/feed.json")).default as FeedData;
} catch {
  feed = (await import("./data/feed.sample.json")).default as FeedData;
}

const THEMES: ThemeName[] = ["magazine", "newspaper", "terminal"];
const SCROLL_STEP = 20;

// State
let currentView: "list" | "reader" = "list";
let selectedIndex = 0;
let currentTheme: ThemeName = loadTheme();
let readerScrollTop = 0;

// Debounce flags for button presses (prevent repeat on hold)
let aWasPressed = false;
let bWasPressed = false;
let upWasPressed = false;
let downWasPressed = false;

const app = document.querySelector<HTMLDivElement>("#app")!;
applyTheme(currentTheme);

// Initial render
renderCurrentView();

function update() {
  const input = getInput();

  if (currentView === "list") {
    updateList(input);
  } else {
    updateReader(input);
  }

  requestAnimationFrame(update);
}

function updateList(input: ReturnType<typeof getInput>) {
  let needsRender = false;

  // D-pad uses edge detection (one move per press) for list navigation
  const dpadDelta = (input.up && !upWasPressed ? -1 : 0) + (input.down && !downWasPressed ? 1 : 0);
  upWasPressed = input.up;
  downWasPressed = input.down;

  // Spinner delta is naturally accumulated, so it works as-is
  const scrollDelta = dpadDelta + input.spinnerDelta;

  if (scrollDelta !== 0 && feed.posts.length > 0) {
    const newIndex = Math.max(0, Math.min(feed.posts.length - 1, selectedIndex + scrollDelta));
    if (newIndex !== selectedIndex) {
      selectedIndex = newIndex;
      needsRender = true;
    }
  }

  // A button: open article
  if (input.a && !aWasPressed && feed.posts.length > 0) {
    currentView = "reader";
    readerScrollTop = 0;
    app.dataset.postUrl = ""; // Force re-render
    needsRender = true;
  }
  aWasPressed = input.a;

  // B button: cycle theme
  if (input.b && !bWasPressed) {
    const idx = THEMES.indexOf(currentTheme);
    currentTheme = THEMES[(idx + 1) % THEMES.length];
    applyTheme(currentTheme);
    saveTheme(currentTheme);
    needsRender = true;
  }
  bWasPressed = input.b;

  if (needsRender) {
    renderCurrentView();
  }
}

function updateReader(input: ReturnType<typeof getInput>) {
  // Scroll content
  const scrollDelta = (input.up ? -1 : 0) + (input.down ? 1 : 0) + input.spinnerDelta;

  if (scrollDelta !== 0) {
    readerScrollTop = Math.max(0, readerScrollTop + scrollDelta * SCROLL_STEP);
    renderCurrentView();
  }

  // B button: back to list
  if (input.b && !bWasPressed) {
    currentView = "list";
    renderCurrentView();
  }
  bWasPressed = input.b;
}

function renderCurrentView() {
  if (currentView === "list") {
    renderArticleList(app, feed, selectedIndex, currentTheme);
  } else {
    const state = renderArticleReader(app, feed.posts[selectedIndex], readerScrollTop);
    // Clamp scroll position to actual content bounds
    const maxScroll = Math.max(0, state.scrollHeight - state.clientHeight);
    if (readerScrollTop > maxScroll) {
      readerScrollTop = maxScroll;
    }
  }
}

function applyTheme(theme: ThemeName) {
  app.className = `theme-${theme}`;
}

function loadTheme(): ThemeName {
  const saved = localStorage.getItem("blaggregator-theme") as ThemeName | null;
  return saved && THEMES.includes(saved) ? saved : "magazine";
}

function saveTheme(theme: ThemeName) {
  localStorage.setItem("blaggregator-theme", theme);
}

requestAnimationFrame(update);
```

- [ ] **Step 2: Verify the app runs locally**

Run:
```bash
bun run dev
```

Open the RCade emulator or `http://localhost:5173`. Expected:
- Article list renders with sample data (or real data if you ran `bun run fetch`)
- W/S keys or C/V keys scroll through articles
- F key opens an article
- G key cycles themes (Magazine -> Newspaper -> Terminal)
- In article reader, W/S or C/V scroll the content
- G key returns to the article list

- [ ] **Step 3: Commit**

```bash
git add src/main.ts
git commit -m "feat: wire up main app with view routing, input handling, and theme management"
```

---

### Task 9: Update GitHub Actions Workflow

**Files:**
- Modify: `.github/workflows/deploy.yaml`

- [ ] **Step 1: Update the deploy workflow**

Replace `.github/workflows/deploy.yaml` with:

```yaml
name: Deploy to RCade

on:
  push:
    branches:
      - main
      - master
  schedule:
    - cron: "0 6 * * *"

jobs:
  build-and-deploy:
    name: Build and Deploy to RCade
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Bun
        uses: oven-sh/setup-bun@v2
        with:
          bun-version: latest
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
      - name: Install dependencies
        run: bun install
      - name: Fetch feed
        run: bun run fetch
        env:
          BLAGGREGATOR_TOKEN: ${{ secrets.BLAGGREGATOR_TOKEN }}
      - name: Build Vite project
        run: bun run build
      - name: Deploy to RCade
        uses: fcjr/rcade/action-deploy@main
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/deploy.yaml
git commit -m "feat: add daily cron trigger and feed fetch step to deploy workflow"
```

---

### Task 10: Manual Smoke Test and Polish

- [ ] **Step 1: Run the full build pipeline locally**

```bash
source .env && BLAGGREGATOR_TOKEN=$BLAGGREGATOR_TOKEN bun run fetch && bun run build
```

Expected: `dist/` directory is created with the bundled app and inlined feed data.

- [ ] **Step 2: Serve the built output and verify**

```bash
bunx serve dist
```

Open in browser. Verify:
- All three themes render correctly
- Article list scrolls and highlights properly
- Article reader shows full content with scroll indicator
- Theme persists across page reloads (localStorage)
- Control hints show at the bottom of each view

- [ ] **Step 3: Test with sample data (no token)**

Delete `src/data/feed.json` if it exists and run `bun run dev`. Verify the app falls back to `feed.sample.json` gracefully.

- [ ] **Step 4: Test empty state**

Temporarily edit `feed.sample.json` to have `"posts": []`. Verify the "No posts today" message shows correctly in all three themes.

- [ ] **Step 5: Final commit with any polish fixes**

If any issues were found in testing, fix them and commit:

```bash
git add -A
git commit -m "fix: polish from manual smoke testing"
```
