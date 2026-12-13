# ZenRows

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

ZenRows is a Spanish web scraping platform headquartered in Madrid that lets developers collect public web data at scale without managing proxies, browsers, or CAPTCHAs. A single API key unlocks four products against a shared 55M+ residential IP pool across 190+ countries: the Universal Scraper API (HTTP scrape with JS rendering, anti-bot bypass, screenshots, CSS/AI extraction, and PDF/markdown output), the Scraping Browser (cloud Playwright/Puppeteer/CDP browser over WebSocket), Residential Proxies (HTTP/SOCKS5 with sticky sessions and country targeting), and a set of vertical Scraper APIs for Amazon, Google, Walmart, Zillow, and Idealista. ZenRows also ships first-party Python, Node.js, and Go SDKs, a Scrapy middleware, deep integrations across Playwright, Puppeteer, Selenium, Scrapy, LangChain, LlamaIndex, OpenAI Agents SDK, Zapier, n8n, Make, Pipedream, Node-RED, MuleSoft, Clay, and an official MCP server (hosted at https://mcp.zenrows.com/mcp and as @zenrows/mcp on npm) exposing scrape and 30+ browser automation tools to AI agents.

**Areas:** Web Scraping · Data Extraction · Anti-Bot · Proxies · Residential Proxies · Browser Automation · Screenshots · CAPTCHA · Artificial Intelligence · MCP · Spain

## ZenRows on APIs.io

Everything profiled for ZenRows is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/zenrows/](https://apis.io/providers/zenrows/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [ZenRows Scraping Browser](https://apis.io/apis/zenrows/scraping-browser/) — Cloud headless browser exposed over WebSocket at wss://browser.zenrows.com?apikey=KEY, compatible with Playwright, Puppeteer, and the underlying Chrome…
- [ZenRows Residential Proxies](https://apis.io/apis/zenrows/residential-proxies/) — HTTP and SOCKS5 residential proxy network with 55M+ IPs across 190+ countries, username/password authentication, country and world-region targeting (e.g.…
- [ZenRows Scraper APIs](https://apis.io/apis/zenrows/scraper-apis/) — Vertical, structured-data scraper endpoints for major commerce and real-estate sites, sharing the api.zenrows.com authentication and credit model. Covers…
- [ZenRows MCP Server](https://apis.io/apis/zenrows/mcp/) — Official ZenRows Model Context Protocol server that exposes the scraping platform to AI assistants. Available as a remote hosted server at…
- [ZenRows SDKs](https://apis.io/apis/zenrows/sdks/) — First-party SDKs that wrap the Universal Scraper API and Residential Proxies with automatic retries, exponential backoff, concurrency helpers, and ergonomic…
- [ZenRows Universal Scraper API](https://apis.io/apis/zenrows/zenrows-universal-scraper-api/) — Scrape any URL with anti-bot bypass and optional rendering.
- [ZenRows Account API](https://apis.io/apis/zenrows/zenrows-account-api/) — Plan, credits and concurrency for the calling key.
- [ZenRows Batch API](https://apis.io/apis/zenrows/zenrows-batch-api/) — Submit many URLs as one job and collect the results.
- [ZenRows Crawl API](https://apis.io/apis/zenrows/zenrows-crawl-api/) — Collect the URLs behind one start page, and each page's HTML when asked.
- [ZenRows Extract API](https://apis.io/apis/zenrows/zenrows-extract-api/) — Which domains Extract serves, and getting a new one prepared.
- [ZenRows Fetch API](https://apis.io/apis/zenrows/zenrows-fetch-api/) — Retrieve one page, optionally rendered, proxied, converted or extracted.
- [ZenRows Onboarding API](https://apis.io/apis/zenrows/zenrows-onboarding-api/) — Get a working key with no human in the loop.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Zenrows Webhooks](https://apis.io/asyncapis/zenrows/zenrows-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [Moved to /providers/zenrows/](https://apis.io/servers/zenrows/zenrows/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [ZenRows Agentic Access](https://apis.io/agentic-access/zenrows/zenrows-agentic-access/)

#### JSON Schema (1)

The data models the API reads and writes.

- [ZenRows Universal Scraper API Response](https://apis.io/schemas/zenrows/zenrows-scrape-response/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [ZenRows Scrape Request Structure](https://apis.io/json-structure/zenrows/zenrows-scrape-request-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Zenrows Context](https://apis.io/jsonld/zenrows/zenrows-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Zenrows Vocabulary](https://apis.io/vocabularies/zenrows/zenrows-vocabulary/)

#### Examples (1)

Example requests and responses.

- [ZenRows Scrape Url Example](https://apis.io/examples/zenrows/zenrows-scrape-url-example/)

#### Collections (3)

Postman and Open Collection request collections.

- [ZenRows Universal Scraper API](https://apis.io/collections/zenrows/open-zenrows-universal-scraper/)
- [ZenRows Universal Scraper API](https://apis.io/collections/zenrows/open-zenrows-universal-scraper-api/)
- [ZenRows Universal Scraper API](https://apis.io/collections/zenrows/postman-zenrows-universal-scraper-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [ZenRows — jsonschema rules](https://apis.io/rules/zenrows/zenrows-jsonschema-spectral-rules/)
- [ZenRows API Rules](https://apis.io/rules/zenrows/zenrows-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [ZenRows Authentication](https://apis.io/security/zenrows/zenrows-authentication/)
- [ZenRows Domain Security](https://apis.io/security/zenrows/zenrows-domain-security/)
- [ZenRows Vulnerability Disclosure](https://apis.io/security/zenrows/zenrows-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [ZenRows Plans Pricing](https://apis.io/plans/zenrows/zenrows-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [ZenRows Rate Limits](https://apis.io/rate-limits/zenrows/zenrows-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [ZenRows Finops](https://apis.io/finops/zenrows/zenrows-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.zenrows.com/)
- [Documentation](https://docs.zenrows.com/)
- [Getting started](https://docs.zenrows.com/first-steps/getting-started-guide)
- [API reference](https://docs.zenrows.com/api-reference)
- [Pricing](https://www.zenrows.com/pricing)
- [Blog](https://www.zenrows.com/blog)
- [Security](https://www.zenrows.com/legal/information-security-policy)
- [Trust centre](https://trust.zenrows.com/)
- [Terms of service](https://www.zenrows.com/legal/terms)
- [Privacy policy](https://www.zenrows.com/legal/privacy)

## API Evangelist rating

**Kin Score 34.3** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.7 |
| Contract quality | 62.6 |
| Contract governance | 27.3 |
| Operational transparency | 31.0 |
| Developer ergonomics | 25.0 |
| Access clarity | 25.5 |

**Agent readiness 54.2** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | full |
| Onboarding Descriptor | — |
| Dns Aid Index | yes |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 10.0** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/zenrows/](https://apis.io/providers/zenrows/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for ZenRows: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/zenrows/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
