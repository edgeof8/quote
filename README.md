# quote

**Select any text. One click. Clean Markdown blockquote with full citation in your clipboard.**

Source URL, author, site, and date — extracted automatically. Ready for Obsidian, Notion, or anywhere you take notes.

---

## The Problem

You're doing research. You find a passage worth keeping. So you:

1. Copy the text
2. Open your notes
3. Type `>` to start a blockquote
4. Paste
5. Go back to the page
6. Copy the URL
7. Go back to your notes
8. Type the attribution line
9. Copy the author's name
10. ...

There are ten steps between "I want this quote" and "the quote is in my notes." That's ten too many.

---

## Install (10 seconds)

**Easiest:** Go to [edgeof8.github.io/quote](https://edgeof8.github.io/quote) and drag the button to your bookmarks bar.

**Manual:**

1. Show your bookmarks bar (`Ctrl+Shift+B` / `Cmd+Shift+B`)
2. Right-click the bar → **Add bookmark**
3. Name it `quote`
4. Paste the code below into the **URL** field and save

```
javascript:(function(){var s=document.createElement('script');s.src='https://edgeof8.github.io/quote/quote.js?v='+Date.now();document.body.appendChild(s);})();
```

---

## How to Use

1. **Select text** on any page — highlight the passage you want
2. **Click `quote`** in your bookmarks bar
3. **Paste** into your notes — the formatted blockquote is already in your clipboard

---

## Output Format

```markdown
---
source: "https://www.nature.com/articles/d41586-023-01628-2"
site: "nature.com"
author: "Marcia McNutt"
clipped: 2026-05-05
---

> The most important thing science can do right now is be honest
> about what it knows and doesn't know — and earn back the public's
> trust one transparent result at a time.
>
> — Marcia McNutt, [The trust crisis in science](https://www.nature.com/articles/d41586-023-01628-2)
```

---

## What Gets Extracted

| Field | Source |
|---|---|
| Author | `<meta name="author">`, `<meta property="article:author">`, `<meta property="og:author">` |
| Site name | `<meta property="og:site_name">` or hostname (with `www.` stripped) |
| Title | `document.title` |
| URL | `window.location.href` |
| Date | Today's ISO date (when the clip was taken) |

Author and site name are omitted from the YAML if the page doesn't provide them.

---

## Notes

- **Works on any page** — no DOM assumptions beyond standard meta tags.
- **No selection, no problem** — if you click without selecting text, an error toast tells you.
- **Privacy** — runs entirely in your browser. Selected text and page data never leave your machine.
- **Multi-line selections** — each line of selected text gets its own `>` prefix, preserving paragraph breaks.
- **Obsidian-ready** — YAML frontmatter is valid Obsidian metadata, linkable and queryable with Dataview.

---

## Part of Edge Toolkit

`quote` is one of 14 tools in [Edge Toolkit](https://edgeof8.github.io) — zero-install bookmarklets for researchers, writers, and power users.

---

## License

MIT © edgeof8
