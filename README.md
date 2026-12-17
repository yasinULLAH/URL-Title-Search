# URL Title Search

**Find any link by its title, domain, folder or URL path — fully in your browser.**

[![Live demo](https://img.shields.io/badge/live-demo-0b6b4f?logo=githubpages&logoColor=white)](https://yasinullah.github.io/URL-Title-Search/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Single file](https://img.shields.io/badge/app-single%20HTML%20file-0e8a66)](index.html)
[![Offline](https://img.shields.io/badge/offline-first-0b6b4f)](https://yasinullah.github.io/URL-Title-Search/)

**Live site:** <https://yasinullah.github.io/URL-Title-Search/>  
**Source repository:** <https://github.com/yasinULLAH/URL-Title-Search>

![URL Title Search — search results](preview.png)

URL Title Search is a fast, private, single-file web app for searching a large index of URLs and their page titles. It ships with **700,897 links** from **25 sites** across **42 folders** of the Islamic Fatwa Q&A Corpus, and it can also load your own `url_titles_manifest.json` or folder-level `url_titles.json` files.

There is no server, no account, no tracking and no upload. The index is built and searched on your device.

---

## Data snapshot

| Metric | Value |
| --- | ---: |
| Links in the manifest | **700,897** |
| Links with a title | **695,517** |
| Sites | **25** |
| Folders | **42** |
| Manifest generated | 2026-12-17T09:39:18+00:00 |
| Compressed manifest served by the site | 30.0 MB |

The live site loads `url_titles_manifest.json.gz` automatically on the first visit. The app unpacks it in the browser, builds the search index in a background worker, and saves a snapshot in IndexedDB. Later visits restore the saved index in about 2 seconds.

---

## Features

- **Instant search** across page titles and URLs, with relevance scoring and highlighted matches.
- **Search operators:** `title:`, `url:`, `site:`, `folder:`, `source:`, `file:`, exact phrases, exclusions and `OR`.
- **Query-aware filters:** site, folder, title source and loaded source file, with live counts.
- **Tabs and sorting:** All / Titles / URLs; sort by relevance, title, URL, shortest or longest title.
- **Link details page:** full URL, title, site, folder, title source, related links on the same site, copy, share, save and print.
- **Saved links and search history** stored on your device.
- **Library manager:** load, inspect, remove and rebuild sources; see storage use.
- **Statistics page:** totals, top sites, folders and title sources.
- **Export:** download all matching results as CSV (up to 50,000 rows).
- **Import options:** manifest file, folder of `url_titles.json` files, direct URL, or drag and drop.
- **Private by design:** all data stays in your browser (IndexedDB database `url-title-library`).
- **Responsive and accessible:** light, dark and system themes; keyboard navigation; reduced-motion support; print styles.

---

## Search syntax

| Goal | Example |
| --- | --- |
| All words (AND) | `prayer time` |
| Exact phrase | `"how to pray"` |
| Either word | `prayer OR salah` |
| Exclude a word | `-christmas` |
| Only in the title | `title:zakat` |
| Only in the URL | `url:answers` |
| Only one site | `site:islamqa.info` |
| Only one folder | `folder:mathabah` |
| Only one title source | `source:record` |
| Only one loaded source file | `file:manifest` |

Aliases: `domain:` and `host:` for `site:`; `in:`, `inst:` and `collection:` for `folder:`; `src:` for `source:`; `coll:` and `loaded:` for `file:`; `link:` for `url:`.

---

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Focus the search box | `/` or `Ctrl + K` |
| Show all shortcuts | `?` |
| Go to home / library / saved | `g` then `h` / `l` / `s` |
| Previous / next page | `Alt + ←` / `Alt + →` |
| Move through results | `j` / `k` |
| Close a dialog | `Esc` |
| Print the detail page | `Ctrl + P` |

---

## How it works

1. **First visit:** the app downloads the compressed manifest (30.0 MB), unpacks it, and indexes every link in a Web Worker. Progress is shown with real percentages.
2. **Saved index:** the finished index is stored in IndexedDB. On the next visit the app restores it directly, without parsing the manifest again.
3. **Search:** queries run in the worker, so typing and scrolling stay smooth even with 500,000+ links.
4. **Updates:** when a new manifest is published, the app rebuilds the index once and saves a fresh snapshot.

### Load your own data

Open the **Library** page and choose one of these:

- **Manifest file:** a `url_titles_manifest.json` (or `.json.gz`) with a `titles` map of `url -> title`.
- **Folder files:** a folder that contains `url_titles.json` files (`url -> {title, source}`).
- **From a URL:** a direct link to a manifest or folder file.
- **Drag and drop:** drop files or folders onto the Library drop zone.

Supported manifest shape:

```json
{
  "generated_at": "2026-12-16T10:05:28+00:00",
  "folder_count": 39,
  "total_urls": 542541,
  "folders": { "folder_name": { "file": "folder_name/url_titles.json" } },
  "titles": {
    "https://example.org/page": "Page title"
  }
}
```

Folder file shape:

```json
{
  "folder": "folder_name",
  "total_urls": 706,
  "titles": {
    "https://example.org/page": { "title": "Page title", "source": "page_title" }
  }
}
```

---

## Privacy and storage

- No analytics, no cookies, no external requests except the manifest download.
- Search queries, saved links and history never leave your device.
- The manifest, saved links, history, settings and index snapshot live in IndexedDB (`url-title-library`) in your browser.
- Removing a source in the Library deletes it from this browser. Clearing site data also removes the saved index.

---

## Browser support

- Chrome, Edge, Firefox and Safari (current versions).
- The live site uses the browser `DecompressionStream` API to unpack the `.json.gz` manifest. If a browser does not support it, download `url_titles_manifest.json` from the corpus repository and load it with **Library → Manifest file**.

---

## Data source and licence

- **App code** (`index.html`): **MIT** — see [`LICENSE`](LICENSE).
- **URL list, page titles and compilation:** **CC BY-NC-SA 4.0**. Fatwa texts and page titles remain © their respective institutions and are included for non-commercial education and research.
- **Free use only:** free apps, free websites, free research and free teaching — not paid apps, paywalls or anything sold.
- Full terms and copy-paste credit snippets: [`USAGE.md`](USAGE.md).
- Corpus and datasets: [Islamic Fatwa Q&A Corpus](https://github.com/yasinULLAH/Islamic-Fatwa-QA-Corpus).

Please make du'ā for the institutions and the compiler, and keep this line in your credits:

> اللهم صلِّ على محمدٍ وعلى آل محمد

---

*This repository is generated automatically from the private source repository. Do not edit files here by hand; changes are overwritten on the next sync.*
