+++
title = "+X News एक्स-वार्ताः"
sidebar = "home_sidebar"
unicode_script = "devanagari"
+++

Compiled periodic reports from curated X (`x.com`) lists.

## Site Layout (for future LLM use)

- **Site root & repo**: `https://hindutva.github.io/xnews/` (GitHub repo `hindutva/xnews`, local checkout `~/gitland/hindutva/xnews`, split `master` + `content` branches).
- **Cadence & naming (`YYYY-MM-DD.md`)**: Weekly by default (`--cadence weekly`, `--period 7d`).
  - Each week's filename `YYYY-MM-DD.md` is anchored to the **Monday** (ISO week start in local timezone) of that week (e.g. `2026-12-28.md` covers `2026-12-28` through `2027-01-03`).
  - Refreshing merges newly scraped posts by X `status_id` into every affected week's existing file (preserving earlier posts from that week) and updates its compilation metadata and `overall/` digest.
- **Per-list reports**: `content/<LIST_NAME>/YYYY-MM-DD.md` (published at `/xnews/<LIST_NAME>/YYYY-MM-DD/`).
  - `<LIST_NAME>` is the ASCII/Optitrans directory slug for the list (e.g. `vArtAH-news`, `saMskRtam`, `bhArata-raxA`, `dharma-puMsaH`).
  - Each `<LIST_NAME>/_index.md` records the full list display title, X list ID, and canonical list URL (`https://x.com/i/lists/<LIST_ID>`), without listing or linking to curating accounts.
  - Each `<LIST_NAME>/YYYY-MM-DD.md` begins with a `<details open><summary>Compilation metadata</summary>...</details>` block specifying latest compilation date/timestamp, cadence/period (`weekly`, `7d` default, with week and fetch UTC bounds), source list link, and post count, followed immediately by a `<details open><summary>Summary - <MODEL_NAME></summary>...</details>` block (e.g. `Summary - Muse Ember 1.1` or `Summary - DeepSeek 4.1 Flash`) with concise factual bullet points summarizing the week's posts, followed by posts grouped by tweet author (`###### Author (\`@handle\`)` `h6` heading) with each individual tweet under a `######` (`h6`) heading (`###### YYYY-MM-DD HH:MM UTC · [post](url)`), sanitized text, optional quote blockquotes, external links, and media notes.
  - Lists with 0 posts for a given week are omitted unless `--include-empty` is passed.
- **Overall digests**: `content/overall/YYYY-MM-DD.md` (published at `/xnews/overall/YYYY-MM-DD/`).
  - Begins with a `<details open><summary>Compilation metadata</summary>...</details>` block giving latest compilation date/timestamp, cadence/period, total posts, and a summary table of lists for that week (without listing or linking to curating accounts).
  - Includes per-list pages via `<div class="js_include" url="/xnews/<LIST_NAME>/YYYY-MM-DD" newLevelForH1="2" includeTitle="true" title="...">` blocks, **prefilled** inline via `md_curation` (`hugo_base_dir = "~/gitland/hindutva"`).
- **Generator & skill**: Managed by the `news` skill (`x.com` section) and `doc-curation x-news` (pure Rust CDP scraper in `doc_curation::scraping::x_lists` using `chrome-agent` at `127.0.0.1:9222`).
