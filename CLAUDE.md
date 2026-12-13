# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Kindle Library: a Manifest V3 Chrome/Brave extension that scrapes the user's Kindle Personal Documents list from Amazon's content-management page and renders it as a searchable bookshelf with covers (Google Books) and ratings (Goodreads). Plain HTML/CSS/JS, no build step, no dependencies, no package.json. Remote: `github.com/MiguelSchneider/kindle-library`.

The parent folder (`../`) holds pre-extension prototype artifacts: hand-scraped `books_page*.json`, the merged `books.json`, and a standalone `index.html` with the book data inlined and state in `localStorage`. They are not part of this repo and the extension does not read them. `generate-icons.html` (untracked) is a one-off canvas tool that draws and downloads the three PNG icons.

## Developing

- **Config**: `config.js` (gitignored, copy from `config.example.js`) defines `window.KINDLE_CONFIG` and is loaded first in `library.html`. It holds the optional Google Books API key. Covers come primarily from the Goodreads match (`goodreadsCache[key].image`); Google Books is only queried when a key is set, because anonymous Books API requests have a daily quota of 0. `library.js` stops the cover queue for the session when it sees a daily-quota 429.
- **Load**: `chrome://extensions` → Developer mode → Load unpacked → this folder. After editing any file, click the reload button on the extension card. Changes to `background.js` and `manifest.json` require that reload; `library.html`/`popup.html` pick up changes on next open.
- **Debug the service worker**: click "service worker" on the extension card. `console.error` from `background.js` shows there, not in page devtools.
- **Debug the content script**: open devtools on the Amazon `/hz/mycd/digital-console/` tab. Logs are prefixed `[Kindle Ext]`. Library-page logs are prefixed `[Kindle]`.
- **Test the parser without a browser** (it only depends on `window`):
  ```bash
  node -e "
  globalThis.window = globalThis; require('./parser.js');
  const P = window.KindleParser;
  console.log(P.parseBook('El_Cuarto_Mono_J_D_Barker'));
  console.log(P.parseBook('Vermes, Timur', 'Er ist wieder da'));   // swapped case
  console.log(P.dateToISO('28 de marzo de 2026'));
  "
  ```
  Internals are exposed as `_`-prefixed members (`_parseUnderscoreTitle`, `_parseAnnasArchive`, etc.) for exactly this purpose. There is no automated test suite; the README's "test suite" section means calling these by hand.

## Architecture

Three isolated JS contexts talk only through `chrome.runtime.sendMessage` to the service worker, which owns all persistence:

```
content.js (Amazon tab)  ──SYNC_COMPLETE──▶  background.js  ◀──GET_LIBRARY / SAVE_*──  library.js (extension tab)
                                                  │  chrome.storage.local              popup.js (toolbar popup)
                                                  └──LIBRARY_UPDATED broadcast──▶ library.js, popup.js
```

- **`background.js`** is a stateless message router: every handler reads from and writes to `chrome.storage.local` and returns a response. Adding a feature that needs persistence means adding a `case` to `handleMessage` and a handler. The listener returns `true` to keep the channel open for async replies.
- **`parser.js`** is loaded in two places by `<script>`/manifest order, not by import: before `content.js` on Amazon pages (via `manifest.json` `content_scripts.js`) and before `library.js` in `library.html`. It attaches everything to `window.KindleParser`. Keep it free of `chrome.*` calls.
- **`content.js`** scrapes `innerText` of elements matching `[class*="DigitalEntitySummary-module__container"]`, taking line 0 as the raw filename and line 1 as Amazon's author field (often the account owner's name, which `parseBook` filters out via `detectAccountOwner`). Pagination is click-based with a `MutationObserver`, not URL navigation, so the content script survives across pages. Text matching is bilingual Spanish/English (`Mostrando X a Y de Z` / `Showing X to Y of Z`, `Fecha de creación` / `Date Added`, `LEÍDO` for read status). Adding a new Amazon locale means extending these regexes and `SPANISH_MONTHS`/`ENGLISH_MONTHS` in `parser.js`, plus the domain list (see below).
- **`library.js`** holds two arrays: `booksData` (raw from storage) and `books` (with `kindle-edits` overlaid and an `_idx` field). `_idx` is the storage position and is what "sort by date" uses, because Amazon returns items newest-first and parsed dates can be empty. Cover and Goodreads fetches run through separate serial queues with fixed delays (500 ms / 800 ms); covers are gated by an `IntersectionObserver` so only near-viewport cards fetch. Failed lookups are deliberately never cached so they retry on next open. Goodreads cache entries carry `v` (`GR_VERSION`); entries from an older version still show their rating but are re-fetched once to pick up the cover and description. Opening the modal lazily fetches the Goodreads book page and stores `details` (parsed from `__NEXT_DATA__` → `apolloState` by `extractGrDetails`) in the same entry; that parser is where to look if details stop appearing after a Goodreads redesign.

### Identity and merge rules

- A book's `id` is a positive 32-bit integer hash of `rawTitle` (the Kindle filename), computed in `parser.js` `generateId`. It is the only stable key across browsers and regions. Edit maps are keyed by `String(id)` since they are object keys; compare with `String()` on both sides. `handleSyncComplete` still merges by `rawTitle` directly and remaps old edit IDs to new ones for backward compatibility with an earlier ID scheme.
- On sync, the scraped record wins over the stored one, but books absent from the scrape are kept (so deleting from Kindle does not delete locally). The merged array is ordered scraped-first in Amazon's newest-first order, then leftovers; "sort by date" depends on this when a book has no parsed date.
- Date extraction in `content.js` tries a label regex first, then any date-shaped line. If neither matches it logs the entry's raw lines once per sync under `[Kindle Ext] No date found`, which is the place to look when dates come back empty after an Amazon redesign.
- On import, imported `books` and `edits` win; imported `covers` and `goodreads` only fill gaps.
- Cover and Goodreads caches are keyed by `title + '|' + author` (post-edit values), so editing a title invalidates that book's cover entry. Goodreads entries with `ratingsCount <= 100` are dropped on load.

### Storage keys

All in `chrome.storage.local`, all prefixed `kindle-`: `books`, `edits`, `covers`, `goodreads`, `sync-date`, `amazon-domain`, and the transient `auto-sync` flag that `handleTriggerSync` sets and `content.js` consumes to auto-start a sync after navigation.

### Amazon domain list is duplicated

`AMAZON_DOMAINS` in `background.js` (13 entries, drives the popup dropdown and tab lookup) and `content_scripts.matches` in `manifest.json` (16 entries, includes `.pl`, `.se`, `.sg`) must be kept in sync when adding a region. The content script only injects on domains in the manifest; the popup only offers domains in `background.js`.

## Conventions

- All user-visible strings in `content.js` and `library.js` are inserted via `textContent` or `escHtml`; keep it that way since `rawTitle` comes from untrusted page content.
- Host permissions in `manifest.json` are the minimum for Goodreads and Google Books; the README's permissions table must be updated if they change.
