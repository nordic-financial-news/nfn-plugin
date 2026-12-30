---
name: nordic-financial-news
description: Answer questions about Nordic companies and markets with the Nordic Financial News (NFN) MCP tools: English-translated business news, exchange filings, press releases and the Financial Calendar from Sweden, Norway, Denmark, Finland and Iceland. Use this whenever the user asks what happened at a Nordic company (earnings, acquisitions, CEO changes, dividends, insider trades, rights issues, bond defaults, layoffs), wants deals or results across a Nordic market, sector or index (OMXS30, OBX, OMXC25, OMXH25), asks for upcoming earnings dates, AGMs or ex-dividend dates, mentions a Nordic ticker (VOLV-B, EQNR, NOVO-B, NDA-SE), asks about their NFN watchlists, or wants the Nordic press view of a global company. Use these tools for Nordic business news even when the user doesn't name NFN: much of this coverage is published only in Nordic languages.
---

# Nordic Financial News

NFN turns Nordic-language business news and exchange disclosures into English records. Its core unit is the **event**: one real-world development (an acquisition, an earnings report, a CEO appointment) with every article that reported it attached. Answer from events first; drop to articles only when the user wants coverage, quotes or a specific piece.

All tools are read-only. NFN cannot trade, change watchlists or give investment advice.

## Pick the tool

| The user wants | Call |
|---|---|
| What happened across companies, a market, sector or index | `search_events` |
| One company's recent history | `get_company_news` |
| Scheduled dates: earnings, AGMs, dividends, capital markets days | `search_calendar_events` |
| One event in depth: sources, primary filing, commentary | `get_event` with `depth: "full"` |
| A thematic question no filter expresses ("defense contract wins") | `search_events` with `mode: "semantic"` and `q` |
| A company's profile, registry data, listings | `get_company` |
| Specific articles, or stories (longer narratives generated for some events) | `search_articles`, `search_stories` |
| The user's own lists | `list_watchlists`, then pass `watchlist` to any search |

`search_events` and `get_company_news` rows already carry the summary, a source to cite and the event's NFN page. Don't call `get_event` once per row to answer a list question. It multiplies calls without adding what the user asked for.

## Recipes

### 1. Deals or results across a market, in a window

"Which Swedish listed companies announced acquisitions in the last 30 days?" is one call:

```
search_events(event_type: "acquisition-announced,acquisition-completed", market: "SE", window: "30d", limit: 50)
```

- `window` matches when the event was last active. For "announced in", "broke in" or a fixed calendar range, use `first_reported_after` / `first_reported_before` instead. A bare date (`2026-07-01`) means 00:00 UTC; `_after` is inclusive, `_before` exclusive.
- Serial acquirers often disclose a deal only when it closes, and those events are `acquisition-completed`. Keep both types for "announced acquisitions", and drop completions of deals first announced before the window.
- Add `significance: "notable"` when the user wants only material events. The default includes routine filings.
- Keep paging with `cursor` until `has_more` is false before saying "these are all of them".
- `companies[].is_primary` marks the main subject, not the buyer. Read acquirer and target from the summary.

### 2. One company's recent news

"What has happened with Volvo Cars this month?"

1. If you only have a name, resolve it: `search_companies(q: "Volvo Car")`. Many Nordic names map to several entities: "Volvo" is AB Volvo (VOLV-B, trucks) and Volvo Car (VOLCAR-B, cars). Pick the one the user means, or ask. Never merge two companies' news into one answer. An exact ISIN also works in `q`, and `isin` resolves up to 25 at once.
2. `get_company_news(company: "VOLCAR-B", window: "30d")`. It returns events grouped by type with counts, which is usually the whole answer.

Commentary is excluded by default. Pass `significance: "notable,routine,commentary"` if the user wants analyst views and market chatter too.

"What has X announced" asks for the company's own disclosures. The window also holds analyst rating changes and press reports about the company; keep those apart from what the company itself said, and `source.is_primary_disclosure` tells you which is which.

### 3. Upcoming dates: the Financial Calendar

"Which Nordic companies report earnings in the next two weeks?"

```
search_calendar_events(event_type: "earnings_report", scheduled_after: "<today>", scheduled_before: "<today + 14d>", limit: 100)
```

- Report each date from `local_time` (the issuer's timezone), not UTC.
- A dividend's event date is its ex-date, else its record date, else its payment date. For "what pays in January?", add `dividend_by: "payment"` with both `scheduled_after` and `scheduled_before` as bare dates; use `"ex"` for ex-dividend dates. Rows stay in event-date order, so read every page before sorting. Dividends without that date are left out.
- Amounts are in `dividend.amounts`, per share class. Say so when a dividend is `proposed`, or when `amount_basis` is `maximum` or `preliminary`. `calculated_ex_date` is NFN's calculation, not a date the company stated.
- For dividends still to be voted on, search `event_type: "dividend,agm"` without `dividend_by`. An AGM's `proposed_dividend` can repeat a dividend event, so never add the two.
- Narrow with `market`, `index` (`"OMXS30"`), `ticker` or `watchlist`.
- Once its date has passed, an entry's `coverage_event` names the news event that reported it. "How did the Q3 report go" is then a `get_event` on that id, not a fresh search.

### 4. One event in full

"Show the sources and any commentary on Equinor's latest notable event."

1. `search_events(ticker: "EQNR", significance: "notable", limit: 1)`
2. `get_event(id: <id>, depth: "full")` returns the event's `url`, the primary disclosure, member articles, the story, and commentary reacting to it. Cite the event's `url` and the primary disclosure's `article_url`, and link each member `article_url` when the user asks for the sources.

### 5. The user's watchlists

`list_watchlists` returns the user's lists with ids and company counts. Pass a list's `id` as `watchlist` to `search_events` or `search_calendar_events` to cover every company on it in one call, rather than looping over its members. If the call fails for lack of the `read:watchlist` scope, tell the user their key doesn't grant watchlist access.

## Vocabularies that look alike

**Event types** (`search_events`, `get_company_news`) are hyphenated slugs: `acquisition-announced`, `acquisition-completed`, `takeover-bid`, `merger`, `divestiture`, `earnings-report`, `profit-warning`, `guidance-raised`, `guidance-lowered`, `ceo-appointment`, `ceo-departure`, `dividend-declared`, `dividend-increased`, `dividend-cut`, `share-buyback`, `rights-issue`, `private-placement`, `ipo-completed`, `insider-buy`, `insider-sell`, `layoffs`, `contract-won`, `bankruptcy-filed`, `rate-decision`. An unknown slug errors. Call `list_event_types` for the full taxonomy when none of these fit.

Each type belongs to a category (`ma`, `credit`, `bankruptcy`, `earnings`, `executive_changes`, `analyst_ratings` and more, listed by `list_event_types`). Pass `event_category` for a family-level question such as "any M&A" (`event_category: "ma"`). It is ORed with `event_type`, so the two combine. Categories are broad: `earnings` holds every results report and `executive_changes` every board change, so a precise question still needs slugs.

One question often spans sibling types, so pass them together:

- Warnings: `event_type: "profit-warning,guidance-lowered,earnings-miss"`. Preliminary figures sometimes land as `trading-update`, so for completeness also scan notable `trading-update` rows and keep those the summary shows as negative.
- CEO change: `event_type: "ceo-appointment,ceo-departure,founder-transition"`. For senior leadership in general, add `cfo-appointment,cfo-departure,executive-appointment,executive-departure`; the last two cover roles below CEO and CFO.
- Distress: `event_category: "bankruptcy"` with `event_type: "debt-payment-deferral,debt-amendment"`.
- Raising equity: `event_type: "rights-issue,private-placement,secondary-offering"`.

**Calendar types** (`search_calendar_events` only) are underscored: `earnings_report`, `earnings_call`, `agm`, `egm`, `dividend`, `capital_markets_day`, `trading_update`, `ma_offer_deadline`, `ma_completion`, `listing`, `delisting`. Don't pass one vocabulary to the other tool. A shared spelling such as `delisting` means different things on each.

**Geography** has three filters that answer different questions:

- `market`: where the company is listed. "Swedish listed companies" is `market: "SE"`, which covers Nasdaq Stockholm, First North, Spotlight and NGM, and includes foreign-domiciled issuers.
- `domicile`: where it is incorporated. This reaches unlisted companies.
- `country`: on news tools, the country of the reporting source, not the company. Prefer `market` or `domicile` for questions about companies.

**Cap segment**: `market_segment` filters on the primary listing's segment: `large_cap`, `mid_cap`, `small_cap`, `first_north_premier` or `first_north_growth`. Segments span every Nasdaq Nordic market, so pair one with `market` or `exchange`: "Swedish large caps" is `market: "SE", market_segment: "large_cap"`. Only Nasdaq listings carry a segment, so Oslo, NGM and Spotlight companies never match. For First North as a whole, use its exchange code instead (`FNSE` for Sweden).

Codes are ISO2 (`SE`, `NO`, `DK`, `FI`, `IS`). Exchanges are MIC codes (`XSTO`, `XCSE`, `XOSL`, `XHEL`, `XICE`; First North is `FNSE`, `FNDK`, `FNFI`, `FNIS`). Tickers are short form (`VOLV-B`), though `VOLV-B.ST` and former tickers resolve too.

## Reporting results

- **Cite** each event with its `url`, the event's NFN page, which shows the event and the sources the reader's plan includes; signed-out readers see a preview. When `source.is_primary_disclosure` is true, also link `source.article_url`: the original filing opens without an NFN account, so the citation survives being shared. Cite an article's own `article_url` when a claim comes from that article, such as a quote, a reporter's detail or a `search_articles` result. When those articles belong to an event, such as analyst reactions to an earnings report, link that event's `url` as well.
- **Completeness**: a filtered list is complete only when `has_more` is false. Ranked `q` results and `mode: "semantic"` return one page and are never exhaustive, so say "notable examples", not "all".
- **`plan_limited: true`** means the user's plan capped the results. Say so; don't present an empty or short list as "no news".
- **Global companies**: NFN tracks some non-Nordic companies because the Nordic press covers them, typically as a rival, customer, partner or acquirer of a Nordic company. For them, NFN answers "what are Nordic outlets reporting" and "how is it involved with Nordic companies". Present the results that way, and say NFN isn't a source for the company's news in general. When `search_companies` finds no match and no Nordic angle exists, say it's outside coverage rather than stretching weak matches.
- **Advice**: summarize what was reported, with sources. Don't recommend buying or selling, and don't attempt trades or account changes.
