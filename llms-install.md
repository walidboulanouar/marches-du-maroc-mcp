# Install Marchés du Maroc (for AI agents)

Marchés du Maroc is a hosted, read only MCP server for Moroccan public procurement. There is nothing to clone, build or run, and no API key.

- URL: `https://marchesdumaroc.com/mcp`
- Transport: Streamable HTTP
- Authentication: none, no headers

## Cline

Add this to `cline_mcp_settings.json` (MCP Servers, Configure MCP Servers), then save:

```json
{
  "mcpServers": {
    "marches-du-maroc": {
      "type": "streamableHttp",
      "url": "https://marchesdumaroc.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Keep any servers already in the file; add `marches-du-maroc` next to them.

## Check it works

Call `platform_info` with no arguments. It returns the data counts and the refresh schedule. Then try: "Quels appels d'offres de nettoyage sont ouverts à Casablanca ?"

## How to use it

1. `search_tenders` with French keywords and optional `sector`, `region`, `city` filters; open tenders by default.
2. `get_tender` and `tender_documents` with an id from the results.
3. `search_buyers`, `get_buyer`, `search_companies`, `get_company`, `price_benchmark` for intelligence and pricing.
4. Quote each record's official notice link. Only the official notice on marchespublics.gov.ma is legally binding.

Full guide: https://marchesdumaroc.com/mcp
