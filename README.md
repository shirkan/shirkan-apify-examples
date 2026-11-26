
# Apify examples: `shirkan` Actors

Copy-paste examples for seven public [Apify](https://apify.com) Actors published by [Liran Cohen](https://apify.com/shirkan) (`shirkan`). This repository is **examples and documentation only**. The Actor source is not here (the Store listings are source-hidden).

Use these snippets when you already know which Actor you want. That is the reliable path for AI agents, too: the hosted Apify MCP server’s `search-actors` tool shares the Store search backend and, by default, returns at most five results. On 26 November 2026 these listings were usually outside that top five for broad queries, even when the query was close to the Actor title. Pin the Actor in your MCP URL, or call `fetch-actor-details` with the exact `username/name`, instead of hoping search will surface it.

You need an [Apify account](https://console.apify.com/sign-up) and an [API token](https://console.apify.com/settings/integrations) to run an Actor. Treat the token like a password. Do not commit it. Each Actor uses pay-per-event pricing; check the live pricing page before a paid run, and set a max total charge if your client supports it.

## The Actors

| Actor | Store | Event (USD, Free tier, 26 Nov 2026) | What it does, honestly |
|---|---|---|---|
| [Reference & Citation Checker](https://apify.com/shirkan/reference-citation-checker) | `shirkan/reference-citation-checker` | `reference-checked`, $0.015 | Looks up a pasted bibliography, BibTeX or DOIs in Crossref and DataCite, and flags retractions from Retraction Watch data. **Not found does not mean fabricated.** |
| [AI Package Hallucination & Slopsquatting Checker](https://apify.com/shirkan/package-hallucination-checker) | `shirkan/package-hallucination-checker` | `package-checked`, $0.004 | Checks PyPI and npm names from AI-written code or lockfiles: missing, brand-new, lookalike, or listed on OSV.dev. **An OK verdict is not a full security audit.** |
| [AI Link Verifier](https://apify.com/shirkan/ai-link-verifier) | `shirkan/ai-link-verifier` | `url-checked`, $0.003 | Checks URLs in an AI answer (DNS, HTTP, soft 404s, bot walls, Internet Archive). **Never archived is evidence, not proof the URL was invented.** |
| [AI Crawl Permission & TDM Opt-out Checker](https://apify.com/shirkan/ai-crawl-permission-checker) | `shirkan/ai-crawl-permission-checker` | `url-checked`, $0.005 | Reads robots.txt for 27 AI crawlers on the exact path, plus W3C TDMRep, noai, ai.txt and llms.txt. **Not legal advice.** |
| [Microsoft & Bing Ads Library Transparency Scraper](https://apify.com/shirkan/microsoft-ads-library-scraper) | `shirkan/microsoft-ads-library-scraper` | `ad-fetched`, $0.0015 | Searches Microsoft’s public EU/EEA Ads Library (DSA). **EU/EEA disclosures only, not global or US ads.** |
| [EU TED Public Procurement Tenders Search](https://apify.com/shirkan/eu-ted-tenders-search) | `shirkan/eu-ted-tenders-search` | `tender-fetched`, $0.002 | Searches notices via the official TED v3 Open Data API. **TED only, not national or local-only portals.** |
| [Academic Paper & Preprint Search](https://apify.com/shirkan/academic-paper-search) | `shirkan/academic-paper-search` | `paper-returned`, $0.0015 | Searches Europe PMC, Crossref, arXiv and DataCite in one call, with deduplication and optional BibTeX. **Metadata only, not a full-text PDF library, and not Scopus or Web of Science.** |

Silver/Gold discounted event prices, when listed on the Store, are on each Actor’s pricing page. Invalid inputs, empty result sets, and some error paths are free on the current listings; confirm on the pricing page before you rely on that.

All seven are public, verified, limited-permissions, and pay-per-event. Markdown mirrors of each Store page (README, pricing, input schema) live at `https://apify.com/shirkan/{actor-name}.md`.

## Pin them in the Apify MCP server

The hosted server is `https://mcp.apify.com`. The `tools` query parameter **replaces** the default tool set, so list everything you want loaded. Each pinned Actor is exposed as a tool named `{username}--{actor-name}`. Docs: [Apify MCP server](https://docs.apify.com/mcp) and [Choose which tools load](https://github.com/apify/actors-mcp-server#choose-which-tools-load) (the older `?actors=` parameter is still accepted and is merged into `tools`).

Pin one Actor (citation checker):

```text
https://mcp.apify.com?tools=shirkan/reference-citation-checker
```

Pin all seven, and keep Store search plus docs so the agent can still look up other Actors:

```text
https://mcp.apify.com?tools=actors,docs,shirkan/reference-citation-checker,shirkan/package-hallucination-checker,shirkan/ai-link-verifier,shirkan/ai-crawl-permission-checker,shirkan/microsoft-ads-library-scraper,shirkan/eu-ted-tenders-search,shirkan/academic-paper-search
```

Claude Code (after a yes to install it in your own client; this is not a signup for this repo):

```bash
claude mcp add apify "https://mcp.apify.com?tools=actors,docs,shirkan/reference-citation-checker,shirkan/package-hallucination-checker,shirkan/ai-link-verifier,shirkan/ai-crawl-permission-checker,shirkan/microsoft-ads-library-scraper,shirkan/eu-ted-tenders-search,shirkan/academic-paper-search" -t http
```

`fetch-actor-details` accepts the exact name, for example `shirkan/reference-citation-checker`, even when `search-actors` does not return it.

## Run from the command line (curl)

Export a token once per shell. Do not paste it into a ticket or a commit.

```bash
export APIFY_TOKEN="your-apify-token"
```

The official examples below use the same input objects as each Actor’s public `exampleRunInput` on 26 November 2026. Start a run, wait, then read the default dataset.

```bash
# Reference & Citation Checker
curl -sS -X POST "https://api.apify.com/v2/acts/shirkan~reference-citation-checker/runs?waitForFinish=120&token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "bibliographyText": "LeCun Y, Bengio Y, Hinton G. Deep learning. Nature. 2015.\nWakefield AJ, et al. Ileal-lymphoid-nodular hyperplasia, non-specific colitis, and pervasive developmental disorder in children. Lancet. 1998.\nHalvorsen, K., & Brightwater, L. (2019). Gradient-aware lexical pruning for low-resource Basque–Icelandic machine translation. Computational Linguistics, 45(3), 512–539."
  }'
```

```bash
# AI Package Hallucination & Slopsquatting Checker
curl -sS -X POST "https://api.apify.com/v2/acts/shirkan~package-hallucination-checker/runs?waitForFinish=120&token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "pip install requests reqeusts easy-requests-ai\nnpm install express crossenv\n\nimport numpy as np\nfrom flask_gpt_helper import Assistant",
    "packages": ["pypi:mistralai", "npm:expresss"]
  }'
```

```bash
# AI Link Verifier
curl -sS -X POST "https://api.apify.com/v2/acts/shirkan~ai-link-verifier/runs?waitForFinish=120&token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "See [PEP 8, the Python style guide](https://peps.python.org/pep-0008/) and [OpenAI tokenizer guide](https://platform.openai.com/docs/guides/tokenizer-best-practices-2023).",
    "urls": ["https://example.com/", "https://docs.python.org/3/library/llmtools.html"]
  }'
```

```bash
# AI Crawl Permission & TDM Opt-out Checker
curl -sS -X POST "https://api.apify.com/v2/acts/shirkan~ai-crawl-permission-checker/runs?waitForFinish=120&token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://www.elsevier.com/", "https://www.edrlab.org/"]
  }'
```

```bash
# Microsoft & Bing Ads Library (EU/EEA disclosures only)
curl -sS -X POST "https://api.apify.com/v2/acts/shirkan~microsoft-ads-library-scraper/runs?waitForFinish=120&token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "searchText": "shopify",
    "countries": ["DE"],
    "startDate": "2026-10-01",
    "endDate": "2026-11-25",
    "enrichAdvertiser": true,
    "maxAds": 10
  }'
```

```bash
# EU TED tenders (TED notices only)
curl -sS -X POST "https://api.apify.com/v2/acts/shirkan~eu-ted-tenders-search/runs?waitForFinish=120&token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "keywords": "software",
    "countries": ["DE", "FR"],
    "cpvCodes": ["72000000"],
    "noticeTypes": ["cn-standard"],
    "dateFrom": "2026-11-01",
    "preferredLanguage": "eng",
    "maxNotices": 10
  }'
```

```bash
# Academic paper and preprint search (metadata only)
curl -sS -X POST "https://api.apify.com/v2/acts/shirkan~academic-paper-search/runs?waitForFinish=120&token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "llm package hallucination",
    "sources": ["europepmc", "crossref", "arxiv"],
    "yearFrom": 2023,
    "openAccessOnly": false,
    "includeBibtex": true,
    "maxResults": 10
  }'
```

Each response includes a default dataset ID. Pull the rows with:

```bash
# Replace DATASET_ID with data.defaultDatasetId from the run object
curl -sS "https://api.apify.com/v2/datasets/DATASET_ID/items?token=${APIFY_TOKEN}"
```

`waitForFinish` is in seconds. Raise it if a run needs longer; or omit it and poll `https://api.apify.com/v2/actor-runs/RUN_ID`. Official reference: [Run Actor](https://docs.apify.com/api/v2/act-runs-post).

## Python

```bash
pip install apify-client
```

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

# Citation checker
run = client.actor("shirkan/reference-citation-checker").call(
    run_input={
        "bibliographyText": (
            "LeCun Y, Bengio Y, Hinton G. Deep learning. Nature. 2015.\n"
            "Wakefield AJ, et al. Ileal-lymphoid-nodular hyperplasia, "
            "non-specific colitis, and pervasive developmental disorder in children. Lancet. 1998.\n"
            "Halvorsen, K., & Brightwater, L. (2019). Gradient-aware lexical pruning "
            "for low-resource Basque–Icelandic machine translation. "
            "Computational Linguistics, 45(3), 512–539."
        )
    }
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("status"), item.get("explanation") or item)
```

The same client works for the others. Swap the Actor name and the `run_input` for the JSON object in the matching curl example, for instance `client.actor("shirkan/package-hallucination-checker").call(run_input={"text": "...", "packages": ["pypi:mistralai", "npm:expresss"]})`. Docs: [Apify Python client](https://docs.apify.com/api/client/python/docs).

## JavaScript / Node

```bash
npm install apify-client
```

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const run = await client.actor("shirkan/academic-paper-search").call({
  query: "llm package hallucination",
  sources: ["europepmc", "crossref", "arxiv"],
  yearFrom: 2023,
  openAccessOnly: false,
  includeBibtex: true,
  maxResults: 10,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.doi || item.title || item);
}
```

Docs: [Apify JavaScript client](https://docs.apify.com/api/client/js/docs).

## Pairing two Actors

A practical pipeline for an AI-drafted paper: search with `shirkan/academic-paper-search`, then pass the bibliography or DOIs you actually intend to cite through `shirkan/reference-citation-checker`. The checker still does not prove that a `NOT_FOUND` entry was invented.

## Support and limits

- Open an issue on the Actor’s Store **Issues** tab, or on this examples repository if the snippet is wrong.
- These tools are not a plagiarism verdict, a legal opinion, a complete malware audit, a global ads graph, a national-procurement search, or a full-text journal subscription.
- Pricing, input fields, and event names can change. The Store page is the source of truth.

## License

The example snippets in this repository are offered under the MIT License. The Actors, their names, and the Apify platform remain the property of their respective owners.
