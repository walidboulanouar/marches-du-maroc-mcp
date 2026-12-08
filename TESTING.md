# Install tests

Run on 8 Dec 2026, macOS, against the live server `https://marchesdumaroc.com/mcp` (1.0.0).

## Server, JSON-RPC over Streamable HTTP (curl)

| Call | Result |
|---|---|
| `initialize` (protocol 2025-03-26) | server `marches-du-maroc` 1.0.0, tools capability, instructions returned |
| `tools/list` | 14 tools, every one annotated read only |
| `tools/call platform_info` | live counts: 4,589 open tenders, 150,720 tenders since 2017, 328,545 award records since Jan 2024, 17,727 companies, 4,325 buyers |
| `tools/call search_tenders` (`nettoyage`, `Casablanca`, limit 2) | 8 matches, 2 returned, each with an official notice URL |

## Packaging

| Check | Result |
|---|---|
| `claude plugin validate . --strict` | passes (one note: no privacy policy URL) |
| `claude plugin validate ./plugins/marches-du-maroc --strict` | passes |
| `mcp-publisher validate` on `server.json` | valid against the registry schema |

## Not run

The client configs (Cursor, VS Code, Windsurf, Cline, Zed, Continue, Goose, Codex, Gemini CLI, LM Studio) follow each client's documented format and were not run here.
