# Marchés du Maroc MCP

## Install

### Connect through your browser

Add `https://marchesdumaroc.com/mcp` as a remote MCP server in a client with OAuth support. Choose OAuth or automatic authentication, open the sign-in link, and select **Autoriser la lecture**. The browser returns you to the client. The server supports dynamic client registration and authorization code with PKCE (S256). Disconnect apps from [your MCP account page](https://marchesdumaroc.com/cle-mcp).

### Personal key for scripts

1. Sign in and [create your personal MCP key](https://marchesdumaroc.com/cle-mcp). Copy it when it appears.
2. Set the server URL to `https://marchesdumaroc.com/mcp` in a client that supports HTTP request headers.
3. Set the `Authorization` header to `Bearer YOUR_KEY`. Store the key privately. Rotating or revoking it disables the old key immediately.

In Codex, set the environment variable `MARCHES_MCP_KEY` and use the [Codex configuration](clients/codex/config.toml). For Claude Code, set the same variable before running the [setup command](clients/claude-code.sh). For clients with browser-based OAuth, use the flow above.
