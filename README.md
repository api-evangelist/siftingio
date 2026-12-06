# SiftingIO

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

Cross-asset market data APIs covering US equities, forex, cryptocurrency, DeFi/on-chain, commodities, and SEC/EDGAR fundamentals, aggregated across venues and normalized into one JSON schema so every asset class shares the same fields, auth model and integration flow. Delivered over REST (37 operations under a public OpenAPI 3.1 contract), a WebSocket stream described by a public AsyncAPI 3.0 contract, and a documented FIX 4.4 market-data feed. Fundamentals cover filings, filing-text extraction and risk-factor diffs, XBRL financials, ratios, insiders, ownership and 13F holdings; reference data covers market status, hours and holiday calendars; derived data covers technical signals and on-chain TVL. Official Go, Python and JavaScript SDKs, an open-source (locally-run) MCP server with 36 tools, and a provider-published agent ruleset. Operated by SaltingIO LLC, a Wyoming company; explicitly not a broker, exchange or trading venue.

**Areas:** Financial market data · Stocks/equities · Foreign Exchange · Cryptocurrency · DeFi/on-chain · Commodities · SEC Filings · XBRL · Fundamentals · Fintech · Quant/trading infrastructure · Real-Time Streaming

## SiftingIO on APIs.io

Everything profiled for SiftingIO is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/siftingio/](https://apis.io/providers/siftingio/)** — or go straight to one of the APIs or properties below.

### APIs (14)

- [SiftingIO Live Stream](https://apis.io/apis/siftingio/siftingio-live-stream/) — WebSocket streaming API for live market data, described by an AsyncAPI 3.0 contract. Also offers a documented FIX API.
- [SiftingIO MCP Server](https://apis.io/apis/siftingio/siftingio-mcp-server/) — LOCALLY-RUN MCP server, not a hosted endpoint. The client launches it (`npx -y siftingio-mcp`, or the Python package) and it runs on the user's own machine,…
- [SiftingIO Commodities API](https://apis.io/apis/siftingio/siftingio-commodities-api/) — Historical OHLC bars for commodities (metals, energy, industrials).
- [SiftingIO Convert API](https://apis.io/apis/siftingio/siftingio-convert-api/) — Live currency and token conversion across forex and crypto.
- [SiftingIO Crypto API](https://apis.io/apis/siftingio/siftingio-crypto-api/) — Historical OHLCV bars for crypto symbols.
- [SiftingIO DEX API](https://apis.io/apis/siftingio/siftingio-dex-api/) — On-chain wallet portfolios and historical DEX bars.
- [SiftingIO Filers API](https://apis.io/apis/siftingio/siftingio-filers-api/) — 13F institutional holdings.
- [SiftingIO Forex API](https://apis.io/apis/siftingio/siftingio-forex-api/) — Historical OHLC bars for FX pairs.
- [SiftingIO Live API](https://apis.io/apis/siftingio/siftingio-live-api/) — Live market data read from the engine's latest snapshot.
- [SiftingIO Markets API](https://apis.io/apis/siftingio/siftingio-markets-api/) — Market catalog, status, hours, and holiday calendars.
- [SiftingIO Signals API](https://apis.io/apis/siftingio/siftingio-signals-api/) — Technical-analysis signals (live and historical) across stocks, forex, crypto, and commodities.
- [SiftingIO Stocks API](https://apis.io/apis/siftingio/siftingio-stocks-api/) — US-equity fundamentals (SEC) and historical bars.
- [SiftingIO Symbols API](https://apis.io/apis/siftingio/siftingio-symbols-api/) — Instrument catalog, search and reference metadata across asset classes.
- [SiftingIO Economic Calendar API](https://apis.io/apis/siftingio/siftingio-economic-calendar-api/) — US macro economic events.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [SiftingIO Live Stream](https://apis.io/asyncapis/siftingio/siftingio-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/ws/v1](https://apis.io/channels/siftingio/ws-v1/)

#### MCP servers (2)

Model Context Protocol servers that expose the API to agents.

- [io.sifting/mcp](https://apis.io/servers/siftingio/io-sifting-mcp/)
- [mcp](https://apis.io/servers/siftingio/mcp/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [SiftingIO Agentic Access](https://apis.io/agentic-access/siftingio/siftingio-agentic-access/)

#### JSON Schema (23)

The data models the API reads and writes.

- [BarsResponse](https://apis.io/schemas/siftingio/siftingio-bars-response/)
- [CompanyProfile](https://apis.io/schemas/siftingio/siftingio-company-profile/)
- [ConvertResult](https://apis.io/schemas/siftingio/siftingio-convert-result/)
- [EconomicCalendarResponse](https://apis.io/schemas/siftingio/siftingio-economic-calendar-response/)
- [FilingSectionDetail](https://apis.io/schemas/siftingio/siftingio-filing-section-detail/)
- [FilingSections](https://apis.io/schemas/siftingio/siftingio-filing-sections/)
- [FinancialConcept](https://apis.io/schemas/siftingio/siftingio-financial-concept/)
- [Holdings](https://apis.io/schemas/siftingio/siftingio-holdings/)
- [LastClose](https://apis.io/schemas/siftingio/siftingio-last-close/)
- [LastQuote](https://apis.io/schemas/siftingio/siftingio-last-quote/)
- [LastTrade](https://apis.io/schemas/siftingio/siftingio-last-trade/)
- [LastTVL](https://apis.io/schemas/siftingio/siftingio-last-tvl/)
- [LiveSignalResponse](https://apis.io/schemas/siftingio/siftingio-live-signal-response/)
- [MarketCalendarResponse](https://apis.io/schemas/siftingio/siftingio-market-calendar-response/)
- [MarketHoursResponse](https://apis.io/schemas/siftingio/siftingio-market-hours-response/)
- [MarketStatusResponse](https://apis.io/schemas/siftingio/siftingio-market-status-response/)
- [MarketsListResponse](https://apis.io/schemas/siftingio/siftingio-markets-list-response/)
- [MarketsStatusAllResponse](https://apis.io/schemas/siftingio/siftingio-markets-status-all-response/)
- [RiskFactorsDiff](https://apis.io/schemas/siftingio/siftingio-risk-factors-diff/)
- [ScreenerResult](https://apis.io/schemas/siftingio/siftingio-screener-result/)
- [SignalHistoryResponse](https://apis.io/schemas/siftingio/siftingio-signal-history-response/)
- [SnapshotResponse](https://apis.io/schemas/siftingio/siftingio-snapshot-response/)
- [WalletPortfolio](https://apis.io/schemas/siftingio/siftingio-wallet-portfolio/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Siftingio Context](https://apis.io/jsonld/siftingio/siftingio-context/)

#### Overlays (22)

OpenAPI overlays, including conversational phrasing for each operation.

- [SiftingIO Commodities Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-commodities-api-phrasing-overlay/)
- [SiftingIO Commodities Overlay](https://apis.io/overlays/siftingio/siftingio-commodities-overlay/)
- [SiftingIO Convert Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-convert-api-phrasing-overlay/)
- [SiftingIO Convert Overlay](https://apis.io/overlays/siftingio/siftingio-convert-overlay/)
- [SiftingIO Crypto Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-crypto-api-phrasing-overlay/)
- [SiftingIO Crypto Overlay](https://apis.io/overlays/siftingio/siftingio-crypto-overlay/)
- [SiftingIO Dex Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-dex-api-phrasing-overlay/)
- [SiftingIO Dex Overlay](https://apis.io/overlays/siftingio/siftingio-dex-overlay/)
- [SiftingIO Economic Calendar Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-economic-calendar-api-phrasing-overlay/)
- [SiftingIO Economiccalendar Overlay](https://apis.io/overlays/siftingio/siftingio-economiccalendar-overlay/)
- [SiftingIO Filers Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-filers-api-phrasing-overlay/)
- [SiftingIO Filers Overlay](https://apis.io/overlays/siftingio/siftingio-filers-overlay/)
- [SiftingIO Forex Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-forex-api-phrasing-overlay/)
- [SiftingIO Forex Overlay](https://apis.io/overlays/siftingio/siftingio-forex-overlay/)
- [SiftingIO Live Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-live-api-phrasing-overlay/)
- [SiftingIO Live Overlay](https://apis.io/overlays/siftingio/siftingio-live-overlay/)
- [SiftingIO Markets Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-markets-api-phrasing-overlay/)
- [SiftingIO Markets Overlay](https://apis.io/overlays/siftingio/siftingio-markets-overlay/)
- [SiftingIO Signals Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-signals-api-phrasing-overlay/)
- [SiftingIO Signals Overlay](https://apis.io/overlays/siftingio/siftingio-signals-overlay/)
- [SiftingIO Stocks Api Phrasing Overlay](https://apis.io/overlays/siftingio/siftingio-stocks-api-phrasing-overlay/)
- [SiftingIO Stocks Overlay](https://apis.io/overlays/siftingio/siftingio-stocks-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [SiftingIO API Rules](https://apis.io/rules/siftingio/siftingio-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [SiftingIO Authentication](https://apis.io/security/siftingio/siftingio-authentication/)
- [SiftingIO Domain Security](https://apis.io/security/siftingio/siftingio-domain-security/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [SiftingIO Plans Pricing](https://apis.io/plans/siftingio/siftingio-plans-pricing/)
- [SiftingIO Price Estimates](https://apis.io/plans/siftingio/siftingio-price-estimates/)

#### Rate limits (1)

Published request limits.

- [SiftingIO Rate Limits](https://apis.io/rate-limits/siftingio/siftingio-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [SiftingIO Finops](https://apis.io/finops/siftingio/siftingio-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://sifting.io)
- [Documentation](https://sifting.io/docs)
- [Getting started](https://sifting.io/docs/quickstart)
- [API reference](https://sifting.io/docs)
- [Pricing](https://sifting.io/pricing)
- [Sign up](https://sifting.io/register)
- [Support](https://sifting.io/contact)
- [Changelog](https://sifting.io/changelog)
- [Blog](https://sifting.io/blog)
- [Terms of service](https://sifting.io/legal/terms-of-use)
- [Privacy policy](https://sifting.io/legal/privacy-policy)
- [GitHub](https://github.com/SiftingIO)
- [Status](https://siftingio.instatus.com/)

## API Evangelist rating

**Kin Score 66.5** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 63.3 |
| Contract quality | 63.8 |
| Contract governance | 18.2 |
| Operational transparency | 64.3 |
| Developer ergonomics | 83.3 |
| Access clarity | 83.0 |

**Agent readiness 45.3** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | yes |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 23.1** — Securities & Market Data

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/siftingio/](https://apis.io/providers/siftingio/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SiftingIO: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/siftingio/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
