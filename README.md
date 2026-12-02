# Hackage Scraper: Haskell Packages, Downloads and Versions

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-blue?logo=apify)](https://apify.com/Turboextract/hackage-packages)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pricing](https://img.shields.io/badge/pricing-%240.0005%20per%20package-brightgreen)](#pricing)

**Export Haskell packages from Hackage with synopsis, description, latest version, last upload date, version count, downloads, download rank, license, categories, author, stability, homepage, repository, bug tracker and deprecation status.** Search by keyword, filter by category, look up names, or list the most downloaded packages. No API key.

Hackage lists 19,646 Haskell packages with download counts. git-annex, aeson and pandoc lead the downloads.

**Try it now →** [apify.com/Turboextract/hackage-packages](https://apify.com/Turboextract/hackage-packages)

---

## Why this exists

- Hackage shows one package page at a time.
- Downloads, versions and package details sit on different pages.
- There is no export for a search or a category.
- Haskell teams need package metadata in one sheet.

---

## Who this is for

- **Haskell developers** comparing libraries before they pick one
- **Package maintainers** tracking downloads and releases
- **Engineering teams** auditing licenses and deprecated packages
- **Developer tool companies** mapping the functional programming ecosystem
- **Researchers** studying open source package ecosystems

---

## What you get

```json
{
  "name": "aeson",
  "version": "2.3.3.0",
  "synopsis": "Fast JSON parsing and encoding",
  "downloads": 1380,
  "downloadRank": 2,
  "categories": ["Text", "Web", "JSON"],
  "license": "BSD-3-Clause",
  "lastUpload": "2026-11-23",
  "versionCount": 106,
  "stability": "stable",
  "repository": "https://github.com/haskell/aeson.git",
  "bugReports": "https://github.com/haskell/aeson/issues",
  "deprecated": false,
  "installCommand": "cabal install aeson",
  "url": "https://hackage.haskell.org/package/aeson"
}
```

The sample is shortened. Rows also include the description, author, homepage, docs link, deprecated version count and replacement packages.

---

## How it works

```mermaid
flowchart LR
    A[Search or names] --> B[Hackage search and top list]
    B --> C[Matching packages]
    C --> D[Versions and package file]
    D --> E[Rows]
```

---

## Quick start

1. Click **Try for free**.
2. Add **Search** words, like `parser`, or **Package names**, like `lens`.
3. Leave everything empty for the most downloaded packages.
4. Click **Start**, then export to CSV, JSON, Excel or Google Sheets.

### API

```bash
curl -X POST "https://api.apify.com/v2/acts/Turboextract~hackage-packages/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"categories": ["Web"], "maxResults": 100}'
```

### Python

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("Turboextract/hackage-packages").call(run_input={"searchQueries": ["http"]})
for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row["name"], row["version"], row["downloads"])
```

---

## Input fields

| Field | Default | What it does |
|---|---|---|
| `searchQueries` | json | Words to search packages |
| `packageNames` | – | Exact package names |
| `categories` | – | Web, Text, Network, Data and more |
| `includeDetails` | true | Description, author, categories and links |
| `includeDeprecated` | false | Also include deprecated packages |
| `minDownloads` | 0 | Skip packages with fewer downloads |
| `updatedWithinDays` | 0 | Only packages released in the last N days |
| `maxResults` | 50 | Total cap per run |

---

## Pricing

**$0.0005 per package delivered.** 1,000 packages cost $0.50.

| Option | 1,000 packages |
|---|---|
| **Hackage Scraper** | **$0.50** |
| Writing your own scripts | hours |
| Copying from hackage.haskell.org by hand | days |

---

## Common use cases

- **Library choice**: downloads, versions and release dates side by side
- **License audits**: licenses across your dependency list
- **Deprecation checks**: deprecated packages and their replacements
- **Release monitoring**: packages released in the last week
- **Datasets**: Haskell ecosystem metadata for research or AI

---

## Tips for best results

- Downloads are the counts Hackage shows on its top packages page, so use them to compare packages with each other.
- Set **Updated within days** to 7 for a weekly list of new releases.
- Turn off **Include details** for a faster list without the package file.

---

## Pairs well with

- [Hex.pm Packages](https://apify.com/Turboextract/hex-pm-packages): Elixir and Erlang packages
- [crates.io Crates](https://apify.com/Turboextract/crates-io-crates): Rust crates with downloads
- [CRAN Scraper](https://apify.com/Turboextract/cran-packages): R packages with downloads

---

## FAQ

**Do I need a key?** No. The actor uses the public Hackage API.

**Does it cover Stackage?** No. It reads Hackage, the main Haskell package archive.

**Does it include maintainer emails?** No. Rows never include email addresses.

**Which version does it show?** The newest version that is not deprecated.

**How fresh is the data?** Live. New uploads show up within minutes.

---

## SEO keywords

Hackage scraper, Haskell packages list, Hackage API export, Haskell library downloads, cabal package dataset, Haskell package search, Hackage deprecated packages, functional programming packages

---

## Support

- Actor page: https://apify.com/Turboextract/hackage-packages
- Issues and questions: open an issue in this repo
- Community Discord: https://discord.gg/8SrXSCpvgj

Built and maintained by [Turboextract](https://apify.com/Turboextract) on the Apify platform.

---

## License

The documentation and examples in this repository are MIT licensed. The actor itself runs on the Apify platform.
