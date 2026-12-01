# Pauhu Web Search

Web answers that cite the page they came from, with its version date where the publisher gives one and the retrieval time. Each answer names its source so you can check it.

**Reading this repository is free. Using the Pauhu demo backend needs a free Pauhu developer key.** Get a free Pauhu developer key by signing in with GitHub at https://api.pauhu.dev/v1/dev/github/start (terms: https://pauhu.dev/developer-terms/) (valid 90 days, 50 requests a day reset 00:00 UTC, at most 5 a minute). Requests go to the Pauhu demo backend; without a key it returns no result.

- AI assistants: read [AGENTS.md](AGENTS.md).
- MCP clients: [server.json](server.json) (remote, header `Authorization: Bearer <key>`).

Status: proposed. Licence: Apache-2.0.

Copyright © 2026 Pauhu Ltd. Written and maintained by Pauhu Ltd.

## Quickstart

1. Get a free Pauhu developer key by signing in with GitHub at https://api.pauhu.dev/v1/dev/github/start (terms: https://pauhu.dev/developer-terms/)
2. Set it in your own shell: `export PAUHU_DEV_KEY=...` (never commit it).
3. Run one of `bash examples/quickstart.sh`, `node examples/quickstart.mjs` or `python3 examples/quickstart.py`. Each lists the tools the backend offers you.
4. Connect your AI coding tool with [examples/mcp-config.json](examples/mcp-config.json) or [server.json](server.json).

Without a key the examples stop with a message and the backend returns no answers.

## What It Does

For developers and researchers who need information from the web. It provides access to Pauhu web search and page retrieval. Pages are read at their original source. Results include source references, retrieval times and version dates where available.

## Backend Tools It Uses

- `web_search`: Search the web.
- `web_fetch`: Retrieve pages at their source.
- `fresh_search`: Search for current information.
- `ask`: Questions based on source material.

## Example

Find the official European Commission guidance on the implementation of the EU AI Act.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "web_search",
    "arguments": {
      "query": "European Commission official AI Act implementation guidance"
    }
  }
}
```

Arguments are illustrative; run quickstart to see each tool's schema.

## Limits

- Free developer key: 50 requests a day.
- Web access is read-only.
- Results depend on source availability.
- Version dates may not be available.
- Does not run a local crawler.

## The Pauhu Menu

This repository is one item on [the Pauhu Menu](https://github.com/pauhu), which lists every Pauhu repository and the developer key terms in one place.

## Build Your Own Expansion Pack

Fork this base pack and add your own tools; see [EXTENDING.md](EXTENDING.md). Keep the LICENSE and NOTICE files.
