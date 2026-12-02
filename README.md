# squarespace-scraper-mcp

MCP server for extracting Squarespace Commerce catalogs, variants, and pricing via Apify.

- Actor page & pricing: [jvon/squarespace-scraper](https://apify.com/jvon/squarespace-scraper)
- Transport: Apify Standby HTTP with async run fallback

## Prerequisites

- Node.js 18+
- `APIFY_TOKEN` from [Apify](https://apify.com?fpr=jvon) (Console -> Settings -> Integrations)

## Installation (Claude Desktop, Cursor, Claude Code)

```json
{
  "mcpServers": {
    "squarespace-scraper-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "squarespace-scraper-mcp"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

## Remote HTTP MCP Endpoint

Clients supporting remote Streamable HTTP MCP servers can connect directly without local Node execution:

- URL: `https://jvon--squarespace-scraper.apify.actor/mcp`
- Header: `Authorization: Bearer <YOUR_APIFY_TOKEN>`

## Tools

### `scrape_squarespace_catalog`

Extract Squarespace Commerce boutique catalogs, variant matrices, and pricing.

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :---: | :--- | :--- |
| `storeUrl` | `string` | Yes | - | Storefront URL or domain |
| `maxProducts` | `integer` | No | `25` | Maximum products to return |

## Multi-Platform Storefront Hub

If you need all 9 storefront catalog extractors in a single server, see [`ecom-mcp`](https://www.npmjs.com/package/ecom-mcp).

## License

MIT
