# GPU Vista MCP Server

Live cloud GPU rental prices and availability for AI agents and developers —
one read-only MCP endpoint covering ~3,300 tracked offers across 35+
providers, re-read from each provider's own published pages.

**Endpoint:** `POST https://api.gpuvista.com/mcp/gpuvista` (streamable HTTP, JSON-RPC 2.0)

- Website: https://gpuvista.com
- API plans & free key: https://gpuvista.com/developers · https://gpuvista.com/developers/key
- This repository contains client configuration, examples, and registry
  metadata. The server itself is hosted by GPU Vista at the endpoint above;
  nothing needs to be installed or self-hosted to use it.

## Tools

| Tool | What it does |
|---|---|
| `list_providers` | Providers with live offers |
| `list_gpu_models` | GPU model catalogue with spec facts (memory, bandwidth, cores, architecture); filter by `gpu`, `vendor`, `use_case` |
| `list_offers` | Offers filtered by `provider`, `gpu`, `country`, `location`, `billing`, `max_price`, `min_vram`, `in_stock_only`; optional price `sort` |
| `get_offer` | One offer by `id`, with every captured field |
| `get_availability` | Current availability and stock, optionally by provider/GPU |
| `list_fields` | Every field we have captured from provider pages (optional `group`) |

Example prompts to try: *"Cheapest H100 per GPU-hour right now"*, *"H100
offers from providers based in India"*, *"Is the RTX 4090 in stock anywhere
under $0.30/hr?"*, *"Which providers sell the A100 80GB cheapest?"*

## Quickstart

No credential is required to start (`tools/list`, `initialize` and `ping`
are never counted). Counted calls are `tools/call` only.

### Claude Code

```bash
claude mcp add --transport http gpuvista https://api.gpuvista.com/mcp/gpuvista \
  --header "Authorization: Bearer YOUR_KEY"
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "gpuvista": {
      "url": "https://api.gpuvista.com/mcp/gpuvista",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`, via the mcp-remote bridge)

```json
{
  "mcpServers": {
    "gpuvista": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.gpuvista.com/mcp/gpuvista",
               "--header", "Authorization: Bearer YOUR_KEY"]
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "gpuvista": {
      "type": "http",
      "url": "https://api.gpuvista.com/mcp/gpuvista",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

More snippets live in [`examples/`](examples/).

### Try it with curl (free, no credential)

```bash
curl -s https://api.gpuvista.com/mcp/gpuvista \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Limits & keys

| Tier | Limit (counted `tools/call`) |
|---|---|
| No key (anonymous, per IP) | 10/day and 300/month |
| Free key (email verification) | 50/day and 1,500/month |
| Paid packs | 1,000–2,000/day, 10,000–50,000 total calls |

Get a free key in under a minute at https://gpuvista.com/developers/key —
then send it as `Authorization: Bearer <key>`. A burst cap of 30 MCP calls
per minute per IP applies to everyone. Plans and pricing:
https://gpuvista.com/developers

## Data notes

- Read-only. Prices are read from each provider's own published pages;
  every offer carries its own `fetched_at`. Most provider pages refresh
  every 15 minutes; heavier ones a few times a day.
- GPU Vista is a comparison index, not a marketplace: we never rent or
  resell compute. Rentals happen only on the provider's own website.
- Rankings are never sold. Provider links on the website may be affiliate
  links; that never influences ordering or prices shown.

## License

MIT for the contents of this repository (client configuration, examples and
metadata). The hosted service at `api.gpuvista.com` is operated by GPU Vista
under the terms at https://gpuvista.com/terms.
