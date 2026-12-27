# Submissions

Where Marchés du Maroc is listed, and what each listing still needs. Every listing uses the copy in [listing/copy.md](listing/copy.md). Updated 8 Dec 2026. Free listings only.

| Place | Link | Status | Date | What's needed |
|---|---|---|---|---|
| Official MCP registry | [com.marchesdumaroc/mcp](https://registry.modelcontextprotocol.io/v0/servers?search=marchesdumaroc) | Live, 1.0.0 active | 8 Dec 2026 | Nothing. Next version: bump `server.json`, then `mcp-publisher login dns --domain marchesdumaroc.com` and `mcp-publisher publish` |
| Glama | [connector page](https://glama.ai/mcp/connectors/com.marchesdumaroc/mcp) | Not live yet (404 right after the registry publish) | 8 Dec 2026 | Wait: Glama picks servers up from the registry, which can take hours. Re-check the URL |
| Claude Code (own marketplace) | `/plugin marketplace add walidboulanouar/marches-du-maroc-mcp` | Works from this repo, `claude plugin validate --strict` passes | 8 Dec 2026 | Nothing |
| Gemini CLI extensions | `gemini extensions install https://github.com/walidboulanouar/marches-du-maroc-mcp` | Available from this repo, not run | 8 Dec 2026 | Nothing |
| PulseMCP | [pulsemcp.com](https://www.pulsemcp.com) | Reads the official registry | 8 Dec 2026 | Nothing; it picks servers up from the registry |
| punkpeye/awesome-remote-mcp-servers | [repo](https://github.com/punkpeye/awesome-remote-mcp-servers) | Waiting for Glama, not submitted | 8 Dec 2026 | Its CI needs the Glama connector page live and linked from marchesdumaroc.com/mcp (the connector page still returned 404 on 8 Dec 2026, checked after the registry publish). Once Glama is live and the link is deployed, open the PR like tierlistmaps PR #7349, in the closest category (Data or Other), alphabetical, with the page URL that links to Glama in the PR description |
| mcpservers.org | [submit](https://mcpservers.org/submit) | Not submitted | 8 Dec 2026 | Free form, up to two weeks of review |
| Docker MCP catalog | [PR #8449](https://github.com/docker/mcp-registry/pull/8449) | Open, `go run ./cmd/validate --name marches-du-maroc` passes | 8 Dec 2026 | Docker team review. The server now requires OAuth or a personal key, so reviewers may need test credentials. Title is `Marchés Du Maroc` because the validator wants every word capitalized |
| Cline MCP marketplace | [issue #4578](https://github.com/cline/mcp-marketplace/issues/4578) | Open | 8 Dec 2026 | Cline team review. The "tested in Cline" box is unticked: Cline is not installed on the test machine (`llms-install.md` is in the repo) |
| mcp.so | [issue #9204](https://github.com/chatmcp/mcpso/issues/9204) | Submitted through their GitHub issues (free) | 8 Dec 2026 | Their review. The web form at mcp.so offers only a paid listing, not used |
| jaw9c/awesome-remote-mcp-servers | [PR #3609](https://github.com/jaw9c/awesome-remote-mcp-servers/pull/3609) | Open | 8 Dec 2026 | Maintainer merge. The list prefers OAuth servers; ours supports OAuth |
| TensorBlock awesome-mcp-servers | [issue #8590](https://github.com/TensorBlock/awesome-mcp-servers/issues/8590) | Open | 8 Dec 2026 | Their bot drafts the docs PR, then maintainer review |
| mcpHQ/awesome-mcp-servers | [PR #1374](https://github.com/mcpHQ/awesome-mcp-servers/pull/1374) | Open, `npm run validate`, `generate` and `check-generated` pass | 8 Dec 2026 | Maintainer review (they merge on Sunday, Wednesday and Friday) |
| Albertchamberlain/Awesome-MCP | [PR #236](https://github.com/Albertchamberlain/Awesome-MCP/pull/236) | Open | 8 Dec 2026 | Maintainer review. `awesome-mcp validate` and `pytest` were not run (the package was not installed); the YAML parses |
| YuzeHao2023/Awesome-MCP-Servers | [PR #1234](https://github.com/YuzeHao2023/Awesome-MCP-Servers/pull/1234) | Open | 8 Dec 2026 | Maintainer merge |
| MCPpedia | [issue #229](https://github.com/BbekShr/MCPpedia/issues/229) | Open | 8 Dec 2026 | Maintainer review; the registry entry is what they index |
| toolsdk-ai/toolsdk-mcp-registry | [repo](https://github.com/toolsdk-ai/toolsdk-mcp-registry) | Not submitted | 8 Dec 2026 | Needs the submitting account to star their repository before the PR; starring needs Walid's yes. Entries are package JSON files, so a remote-only server may not fit |
| stacklok/toolhive-catalog | [repo](https://github.com/stacklok/toolhive-catalog) | Not submitted | 8 Dec 2026 | Asks for an open source server; the Marchés du Maroc backend is not public |
| punkpeye/awesome-mcp-servers | [repo](https://github.com/punkpeye/awesome-mcp-servers) | Not submitted | 8 Dec 2026 | Out of scope by its rules: remote-only servers go to awesome-remote-mcp-servers (above) |
| appcypher/awesome-mcp-servers | [repo](https://github.com/appcypher/awesome-mcp-servers) | Not possible | 8 Dec 2026 | The repository is archived |
| wong2/awesome-mcp-servers | [repo](https://github.com/wong2/awesome-mcp-servers) | Covered by mcpservers.org | 8 Dec 2026 | The list takes no PRs and points to mcpservers.org/submit |
| Anthropic directory (Claude plugin and connector) | [claude.ai/directory/manage](https://claude.ai/directory/manage) | Not submitted | 8 Dec 2026 | Needs a signed-in paid claude.ai account. The plugin has no privacy policy URL yet (marchesdumaroc.com has no privacy page) |
| ChatGPT app | | Not submitted | 8 Dec 2026 | Verified OpenAI publisher, demo video, domain token |
| Claude Desktop extension (.mcpb) | | Skipped | 8 Dec 2026 | Needs the pinned `@anthropic-ai/mcpb` build; the connector (Settings, Connectors) works without it |
