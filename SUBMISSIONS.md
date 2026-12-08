# Submissions

Where Marchés du Maroc is listed, and what each listing still needs. Every listing uses the copy in [listing/copy.md](listing/copy.md). Updated 8 Dec 2026. Free listings only.

| Place | Link | Status | Date | What's needed |
|---|---|---|---|---|
| Official MCP registry | [com.marchesdumaroc/mcp](https://registry.modelcontextprotocol.io/v0/servers?search=marchesdumaroc) | Live, 1.0.0 active | 8 Dec 2026 | Nothing. Next version: bump `server.json`, then `mcp-publisher login dns --domain marchesdumaroc.com` and `mcp-publisher publish` |
| Glama | [connector page](https://glama.ai/mcp/connectors/com.marchesdumaroc/mcp) | Not live yet (404 right after the registry publish) | 8 Dec 2026 | Wait: Glama picks servers up from the registry, which can take hours. Re-check the URL |
| Claude Code (own marketplace) | `/plugin marketplace add walidboulanouar/marches-du-maroc-mcp` | Works from this repo, `claude plugin validate --strict` passes | 8 Dec 2026 | Nothing |
| Gemini CLI extensions | `gemini extensions install https://github.com/walidboulanouar/marches-du-maroc-mcp` | Available from this repo, not run | 8 Dec 2026 | Nothing |
| PulseMCP | [pulsemcp.com](https://www.pulsemcp.com) | Reads the official registry | 8 Dec 2026 | Nothing; it picks servers up from the registry |
| punkpeye/awesome-remote-mcp-servers | [repo](https://github.com/punkpeye/awesome-remote-mcp-servers) | Not submitted | 8 Dec 2026 | Needs the Glama connector page live and linked from marchesdumaroc.com/mcp (the link is in the site code, to deploy) |
| mcpservers.org | [submit](https://mcpservers.org/submit) | Not submitted | 8 Dec 2026 | Free form, up to two weeks of review |
| Docker MCP catalog | [docker/mcp-registry](https://github.com/docker/mcp-registry) | Not submitted | 8 Dec 2026 | A PR with a remote server entry |
| Cline MCP marketplace | [cline/mcp-marketplace](https://github.com/cline/mcp-marketplace) | Not submitted | 8 Dec 2026 | A GitHub issue; `llms-install.md` is in the repo |
| mcp.so | [mcp.so](https://mcp.so) | Not submitted | 8 Dec 2026 | Free route is a GitHub issue on chatmcp/mcpso; the web form offers only a paid listing |
| Anthropic directory (Claude plugin and connector) | [claude.ai/directory/manage](https://claude.ai/directory/manage) | Not submitted | 8 Dec 2026 | Needs a signed-in paid claude.ai account. The plugin has no privacy policy URL yet (marchesdumaroc.com has no privacy page) |
| ChatGPT app | | Not submitted | 8 Dec 2026 | Verified OpenAI publisher, demo video, domain token |
| Claude Desktop extension (.mcpb) | | Skipped | 8 Dec 2026 | Needs the pinned `@anthropic-ai/mcpb` build; the connector (Settings, Connectors) works without it |
