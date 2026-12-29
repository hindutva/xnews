+++
title = "+X News एक्स-वार्ताः"
sidebar = "home_sidebar"
unicode_script = "devanagari"
+++

Compiled periodic reports from curated X (`x.com`) lists under [`@dyugangaa`](https://x.com/dyugangaa/lists), [`@agnimaan`](https://x.com/agnimaan/lists), and [`@vahnimaan`](https://x.com/vahnimaan/lists).

## Site Layout (for future LLM use)

- **Site root & repo**: `https://hindutva.github.io/xnews/` (GitHub repo `hindutva/xnews`, local checkout `~/gitland/hindutva/xnews`, split `master` + `content` branches).
- **Cadence & naming (`YYYY-MM-DD.md`)**: Weekly by default (`--cadence weekly`, `--period 7d`).
  - Each week's filename `YYYY-MM-DD.md` is anchored to the **Monday** (ISO week start in local timezone) of that week (e.g. `2026-12-28.md` covers `2026-12-28` through `2027-01-03`).
  - Refreshing merges newly scraped posts by X `status_id` into every affected week's existing file (preserving earlier posts from that week) and updates its compilation metadata and `overall/` digest.
- **Per-list reports**: `content/<LIST_NAME>/YYYY-MM-DD.md` (published at `/xnews/<LIST_NAME>/YYYY-MM-DD/`).
  - `<LIST_NAME>` is the ASCII/Optitrans directory slug for the list (e.g. `vArtAH-news`, `saMskRtam`, `bhArata-raxA`, `dharma-puMsaH`).
  - Each `<LIST_NAME>/_index.md` records the full list display title, source account (`@dyugangaa` / `@agnimaan` / `@vahnimaan`), X list ID, and canonical list URL (`https://x.com/i/lists/<LIST_ID>`).
  - Each `<LIST_NAME>/YYYY-MM-DD.md` begins with a `<details open><summary>Compilation metadata</summary>...</details>` block specifying latest compilation date/timestamp, cadence/period (`weekly`, `7d` default, with week and fetch UTC bounds), source list link/account, and post count, followed by posts grouped by user (`###### Author (\`@handle\`)` `h6` heading) with each individual tweet under a `######` (`h6`) heading (`###### YYYY-MM-DD HH:MM UTC · [post](url)`), sanitized text, optional quote blockquotes, external links, and media notes.
  - Lists with 0 posts for a given week are omitted unless `--include-empty` is passed.
- **Overall digests**: `content/overall/YYYY-MM-DD.md` (published at `/xnews/overall/YYYY-MM-DD/`).
  - Begins with a `<details open><summary>Compilation metadata</summary>...</details>` block giving latest compilation date/timestamp, cadence/period, scanned accounts, total posts, and a summary table of lists for that week.
  - Groups per-list pages under `## @<account>` sections using `<div class="js_include" url="/xnews/<LIST_NAME>/YYYY-MM-DD" newLevelForH1="3" includeTitle="true" title="...">` blocks, **prefilled** inline via `md_curation` (`hugo_base_dir = "~/gitland/hindutva"`).
- **Generator & skill**: Managed by the `news` skill (`x.com` section) and `doc-curation x-news` (pure Rust CDP scraper in `doc_curation::scraping::x_lists` using `chrome-agent` at `127.0.0.1:9222`).
