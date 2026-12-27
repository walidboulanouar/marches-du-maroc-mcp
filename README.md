<p align="center"><img src="assets/logo/marches-du-maroc-128.png" width="96" height="96" alt="Marchés du Maroc logo"></p>

<h1 align="center">Marchés du Maroc MCP</h1>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-walidboulanouar-marches-du-maroc-mcp-a63d0241/badge.svg)](https://www.tensorblock.co/mcp/servers/github-walidboulanouar-marches-du-maroc-mcp-a63d0241)


<p align="center">Moroccan public procurement for your AI: tenders, buyers, winners and prices.</p>



An MCP server for the Moroccan public procurement market. Ask your AI which calls for tenders (appels d'offres) are open, who wins a buyer's purchase orders (bons de commande) and at what price, how a competitor performs, or which open tenders fit your company. Every record carries the link to its official notice.

Free, read only, and authenticated with OAuth or a personal API key. The data is in French; amounts are in Moroccan dirhams (MAD).

- **Endpoint:** `https://marchesdumaroc.com/mcp` (Streamable HTTP, OAuth or bearer API key)
- **Registry:** `com.marchesdumaroc/mcp` in the [official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=marchesdumaroc)
- **Website:** https://marchesdumaroc.com/mcp

This repository holds the client packaging: the Claude Code plugin, configs for other clients and listing material. The server itself is a hosted service.

**Independent site.** Marchés du Maroc is not the official portal. Data comes from the Portail marocain des marchés publics (marchespublics.gov.ma) and is refreshed every two hours from 06:00 to 22:00 Morocco time, plus a nightly pass. Only the official notice on the portal is legally binding.

## Contents

- [Install](#install)
- [Tools](#tools)
- [Example prompts](#example-prompts)
- [En français](#en-français)
- [Data and limits](#data-and-limits)
- [What is in this repository](#what-is-in-this-repository)

## Install

### Connect through your browser

Add `https://marchesdumaroc.com/mcp` as a remote MCP server in a client with OAuth support. Choose OAuth or automatic authentication, open the sign-in link, and select **Autoriser la lecture**. The browser returns you to the client. The server supports dynamic client registration and authorization code with PKCE (S256). Disconnect apps from [your MCP account page](https://marchesdumaroc.com/cle-mcp).

### Personal key for scripts

1. Sign in and [create your personal MCP key](https://marchesdumaroc.com/cle-mcp). Copy it when it appears.
2. Set the server URL to `https://marchesdumaroc.com/mcp` in a client that supports HTTP request headers.
3. Set the `Authorization` header to `Bearer YOUR_KEY`. Store the key privately. Rotating or revoking it disables the old key immediately.

In Codex, set the environment variable `MARCHES_MCP_KEY` and use the [Codex configuration](clients/codex/config.toml). For Claude Code, set the same variable before running the [setup command](clients/claude-code.sh). For clients with browser-based OAuth, use the flow above.

## Tools

All 14 tools are read only.

| Tool | What it does |
|---|---|
| `search_tenders` | Search open and past calls for tenders and purchase orders by keywords, sector, region, city, buyer, budget or closing date |
| `get_tender` | Full detail of one tender or purchase order: buyer, estimate, guarantee, lots, qualifications, contact, official link |
| `tender_documents` | List the tender file (DCE) documents (CPS, RC, price schedule, plans) with download links |
| `match_company` | Find open tenders that fit a company, from its website or a short description |
| `search_companies` | Find companies that won Moroccan public purchase orders, by name |
| `get_company` | Public procurement profile of a company: orders won, amounts, top buyers, sectors, latest awards |
| `compare_companies` | Compare 2 to 5 companies side by side |
| `search_buyers` | Find public buyers (ministries, communes, offices, universities, agencies) by name, region or city |
| `get_buyer` | Profile of a buyer: what it buys, open and past tenders, who wins its orders and at what price |
| `recent_awards` | Latest purchase-order results, optionally for one company, buyer or sector, with winner, amount and number of quotes |
| `price_benchmark` | Historical price bands (25th, median, 75th percentile) and comparable awards for a sector, city and keywords |
| `market_overview` | Size and trend of a market: tender counts, value, awards, top buyers and winners, 24 months of activity |
| `list_sectors` | The 41 procurement sectors with open and total tender counts |
| `platform_info` | Coverage and freshness of the data: counts, date ranges, refresh schedule, source |

## Example prompts

1. Quels appels d'offres de nettoyage sont ouverts à Casablanca ?
2. Notre site est disway.com : quels marchés ouverts nous correspondent, et pourquoi ?
3. Qui remporte les bons de commande de l'Institut national de recherche halieutique, et à quel prix moyen ?
4. Compare DUGA et SIMAC : montants, acheteurs, secteurs.
5. Quel est le prix médian d'un bon de commande de fournitures de bureau à Rabat ?
6. Which open tenders in Souss-Massa close in the next 10 days, and which are above 500,000 MAD?

## En français

Marchés du Maroc est un serveur MCP gratuit pour les marchés publics marocains : avis d'appel d'offres ouverts et passés, bons de commande, acheteurs publics, entreprises attributaires, prix et dossiers de consultation. Branchez-le à Claude, ChatGPT, Cursor ou à votre propre agent avec l'adresse `https://marchesdumaroc.com/mcp` : connectez votre compte avec OAuth pour autoriser la lecture.

Site indépendant, non officiel. Les données viennent du Portail marocain des marchés publics et sont rafraîchies toutes les deux heures. Seul l'avis officiel publié sur marchespublics.gov.ma fait foi. Chaque résultat renvoie le lien vers l'avis officiel.

Installation : voir la section Install ci-dessus (Claude Code : `claude mcp add --transport http marches-du-maroc https://marchesdumaroc.com/mcp`). Page de présentation : https://marchesdumaroc.com/mcp

## Data and limits

- Source: Portail marocain des marchés publics (marchespublics.gov.ma), with a few other portals where a tender is also published. Use `platform_info` for the live counts and dates.
- Open tenders, past tenders since 2017 and purchase-order awards since January 2024, with the buyers and companies behind them.
- 120 tool calls per minute.
- The server stores nothing about you. It sees only what each tool call contains.
- Amounts are in MAD. Estimates and winning prices are as published; read the official notice before bidding.

## What is in this repository

| Path | What |
|---|---|
| `.claude-plugin/marketplace.json` | The Claude Code marketplace (`marches-du-maroc`) |
| `plugins/marches-du-maroc/` | The Claude Code plugin: `.mcp.json` and the skill |
| `clients/` | Configs for Cursor, VS Code, Windsurf, Cline, Zed, Continue, Goose, Codex, Gemini CLI, LM Studio; `clients/links.json` has every install link |
| `.vscode/mcp.json`, `.mcp.json` | Workspace configs for VS Code and Claude Code |
| `gemini-extension.json`, `GEMINI.md` | The Gemini CLI extension |
| `server.json` | The entry in the official MCP registry |
| `llms-install.md` | Install steps written for AI agents (Cline reads it) |
| `listing/` | Listing copy in English and French, tags and categories, used on every directory |
| `assets/` | Logo from 16 to 512 px (and the SVG) |
| `SUBMISSIONS.md` | Where Marchés du Maroc is listed and the status of each |
| `TESTING.md` | What was run against the live server |

## Support

Open an issue, or write to walid@ayautomate.com. Security reports: [SECURITY.md](SECURITY.md).

## License

MIT for the contents of this repository ([LICENSE](LICENSE)). The Marchés du Maroc server is a hosted service by AY Automate, free to use. Procurement data belongs to its publishers; the official notice is the reference.
