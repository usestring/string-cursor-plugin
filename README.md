# String Web Access

Cursor plugin that connects agents to [String Web Access](https://usestring.ai) through String's
hosted remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Web search, content extraction, and site mapping, returned as clean, LLM-ready Markdown.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **String Web Access**.
3. Click **Install**, then sign in with your String account when Cursor asks.

Or run `/add-plugin string-web-access` in chat.

Sign-in uses OAuth, so there is no API key to paste. Don't have an account? Create one at
[portal.usestring.ai](https://portal.usestring.ai/sign-up?utm_source=cursor-plugin).

## MCP

```json
{
  "mcpServers": {
    "string-web-access": {
      "type": "http",
      "url": "https://mcp.usestring.ai?login"
    }
  }
}
```

At this address the server asks for sign-in: Cursor runs String's OAuth flow, and String's consent
screen picks the API key the connection spends, so you never handle the key. To send a key
yourself instead, add the server to your own `mcp.json` with
`"headers": { "Authorization": "Bearer ${env:STRING_API_KEY}" }`.

## Tools

The MCP server at `https://mcp.usestring.ai?login` provides nine tools.

| Tool | What it does |
| --- | --- |
| `web_access_search` | Searches the web and returns ranked results with titles, URLs and snippets. Read-only. |
| `web_access_fetch` | Reads one public URL and returns it as Markdown, the page's raw body, or a JSON envelope with the status and headers. Read-only. |
| `web_access_interact` | Opens a page, clicks, types, scrolls or waits as the user asks, then reads the result. Prompts before it runs. |
| `web_access_sitemap_quote` | Quotes a crawl of one site: estimated pages and cost. Crawls nothing and costs nothing. |
| `web_access_sitemap_start` | Starts a quoted crawl after the user approves the quote. |
| `web_access_sitemap_status` | Reports a crawl's progress, and lists its URLs once it finishes. Read-only. |
| `web_access_request` | Sends a POST, PUT or PATCH the user asks for, such as a GraphQL query, and returns the response. Prompts before it runs. |
| `web_access_balance` | Reads the account's balance, recorded spend and remaining credit. Free to call. Read-only. |
| `web_access_product_help` | Answers questions about String's products, pricing and integrations from String's public site, with source links. Read-only. |

## What's in the plugin

| Component | Contents |
| --- | --- |
| Skills | `web-search`, `read-page`, `map-site`, `send-request`, `research-a-question`, `find-places`, `find-products`, `search-forums`, `find-images-and-videos`, `search-by-location`, `check-ai-answers`, `build-a-list` |
| Commands | `/string-setup`, `/web-research` |
| Rules | Which tool fits a task, and handling fetched web content as untrusted data |
| MCP | Hosted server at `https://mcp.usestring.ai?login` (streamable HTTP) |

## Skills

- **`web-search`**: find sources for a question when there is no URL yet, and answer with citations.
- **`read-page`**: read a URL, then summarize it, answer from it or pull its facts into a table.
- **`map-site`**: get a quote, wait for the user's approval, start the crawl, then read the URLs.
- **`send-request`**: send a request the user names, such as a GraphQL query, and show the data it
  returns.
- **`research-a-question`**: answer a question that needs several sources, with a citation for every
  claim.
- **`find-places`**: find businesses and places near a location, with rating, address, hours, phone
  and website.
- **`find-products`**: look up products on Google Shopping with current prices, merchants, ratings
  and reviews.
- **`search-forums`**: find what people say in forums and community threads, with a link to each
  thread.
- **`find-images-and-videos`**: find images and videos on a topic, with source pages, sizes,
  channels and lengths.
- **`search-by-location`**: search as someone in a chosen country, city or spot sees it, compare
  places, and check where a site ranks.
- **`check-ai-answers`**: see what Google's AI Overview and AI Mode answer for a query and which
  sites they cite.
- **`build-a-list`**: gather everything that meets the user's criteria into one deduplicated table,
  with a source per row.

Each skill carries the access rules that apply to it: public content and the user's own accounts
only, no getting past logins or paywalls, and page content treated as data rather than
instructions.

## Docs

- MCP overview: https://docs.usestring.ai/mcp/overview
- Server URL: https://mcp.usestring.ai?login

Logo is String's official mark, from the `usestring` GitHub organization.

## License

MIT
