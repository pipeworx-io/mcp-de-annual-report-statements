# @pipeworx/de-annual-report-statements

Audited consolidated income statement, balance sheet and cash flow statement of German listed issuers, as printed in each issuer's published annual report (PDF, English edition), with the statements' own arithmetic checked before a figure is served.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `de_annual_report_statements(issuer, fiscal_year | period_end, statements?, concepts?)` — every line of the three consolidated statements for one issuer and one pinned year: label verbatim, figure and scale as printed, column heading, PDF page and table position, the file's URL and hash, the auditor's opinion page, and per line which arithmetic identities it took part in and whether they held exactly or within rounding. A line whose arithmetic fails is returned under `candidates` and never among `rows`. Parent-company statements are never served as the group's. There is no "latest": the year is always named.
- `de_annual_report_coverage()` — which issuers and years are loaded, which reports the reader refused and why, when the source reports were last re-read, what has and has not been tested, and the concept names `concepts` accepts.

## Auth

Keyless.

## Data sources

- The annual reports published by the issuers themselves: Siemens AG, Brenntag SE, Heidelberg Materials AG, Infineon Technologies AG, Siemens Healthineers AG and Mercedes-Benz Group AG, fiscal year 2025 (English editions). Only the three primary consolidated statements are read.
- Each report's PDF is read offline on a weekly schedule, from the PDF's own text layer, by a fixed set of rules (`rule_set_version` on every answer). There is no OCR and no model in the path: the same file gives the same rows every time. A report the rules cannot read in full (no text layer, a statement not located, the consolidated/parent distinction not established, a language, scale or column shape that has not been tested) is refused with the reason; the reader never falls back to anything else.
- Tested so far: English editions; scales printed as "in millions of €", "in EUR m", "€m", "€ in millions" and "in millions of euros"; the current-year column only (prior-year columns are read for the checks and listed under `columns_not_served`). Not tested, therefore not served: German-language editions, restated columns, any other scale or currency. The same figure printed in two places in a report is not compared (`cross_place_check` is `not_run`).

## How to read an answer

- `check_result` is one of `exact`, `within_rounding`, `unchecked`. `within_rounding` means the sum of the printed terms differs from the printed total by no more than half a printed unit per figure; each such check carries the tolerance applied and the number of terms. `limits` says, once, what that cannot catch: an error smaller than the tolerance. `unchecked` means the line took part in no identity.
- `concepts` maps printed lines to names such as `revenue`, `net_income`, `total_assets`. When several printed lines fit a concept, all of them come back and none is picked (`concept_resolution.outcome` is `several_lines_none_picked`). `misses` separates `no_such_line` from `not_read`.
- The loaded dataset can be missing: until the first scheduled refresh has run the tools answer `upstream_down: not_yet_loaded`, never an empty answer. An issuer or year that is not loaded is `not_found`, and the answer never substitutes another year.

## Sourcing and cost

Storing the parsed statement rows is a stored copy of figures published in the issuers' reports. It is built under a case ruling by Bruce on 2026-12-21 (fleet #6616, "build the PDF reader") that covers this source only: annual-report PDFs of listed issuers and the parsed statement rows. The reader fetches three files a week with an honest User-Agent, nothing behind a login. Budget: about 200 KB stored in the existing datasets bucket and about 17 writes a month, under USD 0.01 a month; no new binding and no new store type.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "de-annual-report-statements": {
      "url": "https://gateway.pipeworx.io/de-annual-report-statements/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/de-annual-report-statements/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/de-annual-report-statements/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/de-annual-report-statements/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/de_annual_report_statements \
  -H 'Content-Type: application/json' \
  -d '{"issuer":"W38RGI023J3WT1HWRP32","fiscal_year":2025,"concepts":["revenue","net_income","total_assets"]}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/de_annual_report_statements`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-de-annual-report-statements` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/de-annual-report-statements/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "de-annual-report-statements": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-de-annual-report-statements"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about De Annual Report Statements data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
