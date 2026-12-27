# Security

## Report a problem

Email walid@ayautomate.com with "security" in the subject, or open a private report under this repository's Security tab (Report a vulnerability). Please do not open a public issue for a security problem.

In scope: the hosted server at `https://marchesdumaroc.com/mcp` and everything in this repository (the plugin and the configs).

Out of scope: rate limits answering 429 (that is the design), and reports from automated scanners without a working example. Do not test with denial of service or social engineering.

## What the packaging does

- Every config here points at one URL, `https://marchesdumaroc.com/mcp`, and contains no keys. The Claude Code command and the Codex config read your personal key from `MARCHES_MCP_KEY`.
- The Claude Code plugin adds that server and a skill (a Markdown file). It runs no code on your machine.
- Every tool is read only. The server has no write path and requires OAuth or a personal API key.
