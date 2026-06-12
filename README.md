# Nordic Financial News — Claude Code plugin

This plugin connects Claude Code to the [Nordic Financial News](https://nordicfinancialnews.com/) MCP server over OAuth. No API key to paste — you approve access once in your browser.

## Install

```
/plugin marketplace add nordic-financial-news/nfn-plugin
/plugin install nordic-financial-news@nordic-financial-news
```

Then connect:

```
/mcp
```

Running `/mcp` opens your browser to sign in and pick an account. Claude Code registers itself and
stores the token securely. Once approved, the tools below are available. Review or disconnect the
connection anytime under **Settings → Connected Applications**.

## Tools

- `search_articles` — full-text search across translated articles (filter by country, category,
  ticker, content type, and date)
- `search_stories` — search clustered stories
- `search_companies` — search companies by name or ticker
- `search_calendar_events` — search the Nordic financial calendar (earnings, dividends, AGMs, and more)
- `get_article`, `get_story`, `get_company`, `get_calendar_event` — fetch one record by id (or ticker, for companies)
- `list_categories`, `list_countries`, `list_exchanges`, `list_stock_indices`, `list_sources` — reference data
- `list_watchlist`, `list_watchlists` — companies you follow

The server also exposes two resources: the ten most recent articles and stories.

## Other clients

The server is a standard remote MCP endpoint at `https://nordicfinancialnews.com/mcp` with OAuth
discovery. The same connection works in other MCP clients — point them at that URL and complete the
browser sign-in.

In **Claude Desktop**, open **Customize → Connectors**, choose **Add custom connector**, enter the
URL with a name, click **Add**, then authorize. **Cursor, Codex, and VS Code** follow the same
pattern through their own MCP connector settings.

## Repository layout

The plugin is the root of this repository (`marketplace.json` uses `source: "./"`), so the
manifest, the marketplace catalog, and `.mcp.json` all live here. Files added to the repository
root are part of the installed plugin.

## About Nordic Financial News
Nordic business news, stories, and company data — in English, over MCP. [Nordic Financial News](https://nordicfinancialnews.com/) aggregates non-English business coverage from Sweden, Denmark, Finland, Norway, and Iceland,
translates it, extracts the companies named, and clusters related articles into stories.

## License

MIT — see [LICENSE](./LICENSE).
