# Nordic Financial News plugin

An MCP (Model Context Protocol) server and skill that give Claude Code, Codex and other AI agents
English access to Nordic business news and exchange filings, so you can ask what happened at a
Nordic company and get an answer that cites its sources. The coverage comes from Swedish, Danish,
Norwegian, Finnish and Icelandic reporting, much of it published only in Nordic languages.

- **Five languages.** Swedish, Danish, Norwegian, Finnish and Icelandic news, filings and press
  releases, served in English.
- **One record per development.** An earnings report or an acquisition is one event, with every
  article that reported it attached, instead of a stack of overlapping headlines.
- **Primary sources.** Exchange filings and company releases are marked as primary disclosures,
  so answers can cite the original rather than a rewrite, alongside the event's NFN page.
- **Financial Calendar.** Scheduled earnings reports, AGMs, ex-dividend dates and capital markets
  days.
- **Read-only, no API key.** You sign in once over OAuth. The tools cannot trade or change your
  account.
- **Includes a skill.** The `nordic-financial-news` skill tells the model which tool answers which
  question, so it filters by event type and market instead of falling back to web search.

```
> What has Novo Nordisk announced in the last 30 days?

Partnerships
- Sep 29: Exclusive license with Hengrui Pharma for oral GLP-1/GIP drug HRS-1596. [GlobeNewswire]
- Sep 24: Global licensing deal with Nanexa for its PharmaShell technology. [MFN]
Share buybacks
- Oct 19: Repurchased 1.225M B shares, October 12–16. [Nasdaq]
```

An abridged answer from October 2026. Each bracketed source links to the original release.

---

## Getting started

You need a [Nordic Financial News](https://nordicfinancialnews.com/) account. MCP access is
included on every plan, so a Free account is enough to try it. Free has lower limits than Plus
and Pro; see [pricing](https://nordicfinancialnews.com/pricing).

The first time your agent uses the server, your browser opens to sign in and approve access.
Review or disconnect a connection anytime under **Settings → Connected Applications**.

### Claude Code

```
/plugin marketplace add nordic-financial-news/nfn-plugin
/plugin install nordic-financial-news@nordic-financial-news
/mcp
```

`/mcp` opens the browser sign-in. The plugin installs the MCP server and the skill together.

### Codex

```
codex plugin marketplace add nordic-financial-news/nfn-plugin
codex plugin add nordic-financial-news@nordic-financial-news
```

### ChatGPT

Open [ChatGPT Plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
Enter a name, set the URL to `https://nordicfinancialnews.com/mcp`, choose OAuth for
authentication, and select **Create as a plugin**. ChatGPT then opens the sign-in. Your account
or workspace policy decides whether custom MCP servers are allowed.

### Claude Desktop

Open **Customize → Connectors**, choose **Add custom connector**, enter the URL
`https://nordicfinancialnews.com/mcp` with a name, click **Add**, then authorize.

### Other MCP clients

The server is a standard remote Model Context Protocol (MCP) endpoint at
`https://nordicfinancialnews.com/mcp` with OAuth discovery. In Cursor, VS Code or any other client,
add that URL in its MCP connector settings and complete the browser sign-in. For agents that read
`SKILL.md` files, copy `skills/nordic-financial-news/` into the agent's skills directory.

---

## Tools

- `search_events`: what happened across companies, markets, sectors or indices. Each event is one
  development (an earnings report, an acquisition, a CEO change), with the original sources attached.
- `get_company_news`: one company's recent events, grouped by type.
- `get_event`: one event in full, with its primary disclosure, coverage, story and commentary.
- `search_articles`: keyword search across the source articles, in English.
- `search_stories`: stories, the longer narratives generated for some events.
- `search_companies`: companies by name, ticker, market or sector.
- `search_calendar_events`: the Financial Calendar of scheduled earnings reports, dividends, AGMs and more.
- `get_article`, `get_story`, `get_company`, `get_calendar_event`: one record by id, or a company by ticker.
- `list_event_types`, `list_categories`, `list_countries`, `list_exchanges`, `list_stock_indices`,
  `list_sources`: reference data.
- `list_watchlists`, `list_watchlist`: your watchlists and the companies on them.

All tools are read-only. The server also exposes two resources: the ten most recent articles and stories.

## Repository layout

The plugin is the root of this repository (`marketplace.json` uses `source: "./"`), so the Claude
Code manifest, the marketplace catalog and `.mcp.json` all live here, and files added to the root
are part of the installed plugin. `plugin.json` and `mcp.json` at the root are the portable
manifest used for the OpenAI plugin directory (ChatGPT and Codex). The skill is in
`skills/nordic-financial-news/SKILL.md`.

## License

MIT. See [LICENSE](./LICENSE).
