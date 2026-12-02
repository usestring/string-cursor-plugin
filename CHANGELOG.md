# Changelog

All notable changes to this plugin will be documented here.

## 2.3.0

- Eight task skills that combine the tools to finish a job: `research-a-question`, `find-places`, `find-products`, `search-forums`, `find-images-and-videos`, `search-by-location`, `check-ai-answers` and `build-a-list`. They read a page with `web_access_fetch` only after you confirm that CAPTCHA solving is off for the key the connection uses. The four existing skills are unchanged.

## 2.2.1

- The `read-page` and `send-request` skills no longer tell the agent to send `solveCaptcha: false`, which the tools refuse before any request is made. Their access rules say instead that the connection's String key decides whether a challenge page is attempted, and that a key made at sign-in starts with solving off.

## 2.2.0

- The plugin no longer asks for an API key. The MCP server at `https://mcp.usestring.ai?login` signs you in with your String account through Cursor's OAuth support, and String's consent screen picks the key the connection spends. The `STRING_API_KEY` variable and the `Authorization` header are gone, so an install without a key no longer fails.
- `/string-setup` points at sign-in instead of a key.

## 2.1.0

- The MCP server now points at `https://mcp.usestring.ai?login`, String's main address with sign-in, which provides eight tools: the six from 2.0.0 plus `web_access_balance` and `web_access_product_help`. The API key still goes in the `Authorization` header.

## 2.0.0

- The MCP server now points at `https://mcp.usestring.ai/v3/mcp`, which provides six tools: `web_access_search`, a read-only `web_access_fetch`, `web_access_request`, and site mapping split into `web_access_sitemap_quote`, `web_access_sitemap_start` and `web_access_sitemap_status`.
- Four skills, one per user goal, replace the per-tool skills: `web-search`, `read-page`, `map-site` and `send-request`. `string-product-help`, `string-report`, the browser-actions reference and the `string-web-access` skill are gone, because `/v3` has no product-help, report or browser tool.
- `/string-setup` checks fetch and search only, and `/web-research` follows the new skills.
- The rule now maps each kind of task to its tool and keeps the untrusted-content guidance.

## 1.0.12

- The fetch, search, request and web-access skills no longer describe how pages are fetched.

## 1.0.11

- Search guidance now covers `searchType` on `web_access_search` (Google's images, videos, shopping, books, places and forums tabs, and what each answers in) and the Google filters `safeSearch`, `includeOmittedResults`, `autocorrect`, `restrictCountry` and `verbatim`.

## 1.0.10

- Search guidance now says `format: "raw"` returns the Google results page as HTML, one page per call: it supports `page` only, and `searchCount` is rejected with raw.

## 1.0.9

- Search guidance now describes `format: "raw"` as a single HTML page containing all the results, returned as `html`, `htmlBytes` and `htmlTruncated`.

## 1.0.8

- Search guidance now covers the optional Google-only `page`, `dateRange` and `sortBy` fields of `web_access_search`.
- Search guidance now covers `format` on `web_access_search`: `"structured"` (JSON, the default and recommended) or `"raw"` (HTML).

## 1.0.7

- The manifest description and README intro now say what comes back (clean, LLM-ready Markdown) and no longer describe how pages are fetched.
- Search guidance now describes `displayText` and `source` on each result, and notes that `displayUrl` is empty when Google shows no URL line.

## 1.0.4

- Added `web_access_product_help` guidance for answering product, pricing, and integration questions from current String public site pages.
- Added `web_access_report` guidance for sending one redacted, credit-free diagnostic after a String tool fails.

## 1.0.2

- Aligned the manifest description with the canonical String Web Access listing copy: a capability clause first, the blocking claim attached to it, Cursor named, and a "best for" close. No tool count, so the line survives the next tool change.
- Unified the manifest keywords with the shared keyword set, keeping every existing entry.

## 1.0.1

- Corrected the browser-actions constraint: `web_access_fetch` has no `method` or `body`, so actions only exclude `headers` and `format: "raw"`.
- Declared `STRING_API_KEY` in the manifest variables schema and matched the published plugin conventions (shipped earlier without a version bump).

## 1.0.0 — initial release

- Added the `string-web-access` MCP server pointing at `https://mcp.usestring.ai/v1/mcp`.
- Auth uses a String API key from `https://portal.usestring.ai`, entered on install and sent as a bearer token.
- Skills for fetch, request, search and sitemap, plus an escalation and troubleshooting skill.
- Commands `/string-setup` and `/web-research`, and a rule that treats fetched pages as untrusted content.
- Logo: String's official mark, from the `usestring` GitHub organization.
