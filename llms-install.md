# Marchés du Maroc MCP

## Install

1. Sign in and [create your personal MCP key](https://marchesdumaroc.com/cle-mcp). Copy it when it appears.
2. Set the server URL to `https://marchesdumaroc.com/mcp` in a client that supports HTTP request headers.
3. Set the `Authorization` header to `Bearer YOUR_KEY`. Store the key privately. Rotating or revoking it disables the old key immediately.

In Codex, set the environment variable `MARCHES_MCP_KEY` and use the [Codex configuration](clients/codex/config.toml). For Claude Code, set the same variable before running the [setup command](clients/claude-code.sh). Clients that only accept a URL need support for custom headers to connect.

