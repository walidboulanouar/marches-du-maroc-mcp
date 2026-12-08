<p align="center"><img src="assets/logo/marches-du-maroc-128.png" width="96" height="96" alt="Marchés du Maroc logo"></p>

<h1 align="center">Marchés du Maroc MCP</h1>

<p align="center">Moroccan public procurement for your AI: tenders, buyers, winners and prices.</p>

<p align="center">
<a href="https://cursor.com/install-mcp?name=marches-du-maroc&config=eyJ1cmwiOiJodHRwczovL21hcmNoZXNkdW1hcm9jLmNvbS9tY3AifQ%3D%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add Marchés du Maroc to Cursor" height="32"></a> <a href="https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522marches-du-maroc%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmarchesdumaroc.com%252Fmcp%2522%257D"><img src="https://img.shields.io/badge/VS_Code-Install_Marchés_du_Maroc-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white" alt="Install Marchés du Maroc in VS Code" height="32"></a> <a href="https://vscode.dev/redirect?url=vscode-insiders%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522marches-du-maroc%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmarchesdumaroc.com%252Fmcp%2522%257D"><img src="https://img.shields.io/badge/VS_Code_Insiders-Install_Marchés_du_Maroc-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white" alt="Install Marchés du Maroc in VS Code Insiders" height="32"></a>
</p>

An MCP server for the Moroccan public procurement market. Ask your AI which calls for tenders (appels d'offres) are open, who wins a buyer's purchase orders (bons de commande) and at what price, how a competitor performs, or which open tenders fit your company. Every record carries the link to its official notice.

Free, no account, no API key, read only. The data is in French; amounts are in Moroccan dirhams (MAD).

- **Endpoint:** `https://marchesdumaroc.com/mcp` (Streamable HTTP, no authentication)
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

Every client points at the same URL, `https://marchesdumaroc.com/mcp`. Pick yours.

### Claude Code (plugin: server and skill)

```
/plugin marketplace add walidboulanouar/marches-du-maroc-mcp
/plugin install marches-du-maroc@marches-du-maroc
```

From a shell: `claude plugin marketplace add walidboulanouar/marches-du-maroc-mcp` then `claude plugin install marches-du-maroc@marches-du-maroc`. The plugin adds the MCP server and the `marches-du-maroc` skill, which tells Claude when to use it and how to chain the tools.

Server only: `claude mcp add --transport http marches-du-maroc https://marchesdumaroc.com/mcp`

### Claude Desktop and claude.ai

Settings, Connectors, Add custom connector, URL `https://marchesdumaroc.com/mcp`, no authentication.

### ChatGPT

Settings, Apps and connectors, turn on developer mode, Create: name `Marchés du Maroc`, URL `https://marchesdumaroc.com/mcp`, authentication none. Your workspace policy decides whether custom servers are allowed.

### Cursor

Press **Add to Cursor** above, or add to `~/.cursor/mcp.json` ([clients/cursor/mcp.json](clients/cursor/mcp.json)):

```json
{ "mcpServers": { "marches-du-maroc": { "url": "https://marchesdumaroc.com/mcp" } } }
```

### VS Code (Copilot)

Press **Install in VS Code** above, or run:

```
code --add-mcp '{"name":"marches-du-maroc","type":"http","url":"https://marchesdumaroc.com/mcp"}'
```

Or for one workspace, `.vscode/mcp.json` ([this repo has one](.vscode/mcp.json)):

```json
{ "servers": { "marches-du-maroc": { "type": "http", "url": "https://marchesdumaroc.com/mcp" } } }
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json` ([clients/windsurf/mcp_config.json](clients/windsurf/mcp_config.json)):

```json
{ "mcpServers": { "marches-du-maroc": { "serverUrl": "https://marchesdumaroc.com/mcp" } } }
```

### Cline

MCP Servers, Configure, `cline_mcp_settings.json` ([clients/cline/cline_mcp_settings.json](clients/cline/cline_mcp_settings.json)):

```json
{ "mcpServers": { "marches-du-maroc": { "type": "streamableHttp", "url": "https://marchesdumaroc.com/mcp", "disabled": false } } }
```

### Zed

`settings.json` ([clients/zed/settings.json](clients/zed/settings.json)):

```json
{ "context_servers": { "marches-du-maroc": { "url": "https://marchesdumaroc.com/mcp" } } }
```

### Continue

Save [clients/continue/marches-du-maroc.yaml](clients/continue/marches-du-maroc.yaml) as `.continue/mcpServers/marches-du-maroc.yaml`.

### Goose

Open this link to add the extension:

```
goose://extension?url=https%3A%2F%2Fmarchesdumaroc.com%2Fmcp&type=streamable_http&id=marches-du-maroc&name=marches-du-maroc&description=Moroccan+public+procurement
```

Or see [clients/goose/config.yaml](clients/goose/config.yaml).

### Codex CLI

```
codex mcp add marches-du-maroc --url https://marchesdumaroc.com/mcp
```

Or in `~/.codex/config.toml` ([clients/codex/config.toml](clients/codex/config.toml)). Codex asks before each tool unless `default_tools_approval_mode = "approve"` is set for the server; every tool here is read only.

### Gemini CLI

As an extension (server plus context file):

```
gemini extensions install https://github.com/walidboulanouar/marches-du-maroc-mcp
```

Or the server only: `gemini mcp add --transport http marches-du-maroc https://marchesdumaroc.com/mcp` ([clients/gemini/settings.json](clients/gemini/settings.json)).

### LM Studio

Open `lmstudio://add_mcp?name=marches-du-maroc&config=eyJtYXJjaGVzLWR1LW1hcm9jIjp7InVybCI6Imh0dHBzOi8vbWFyY2hlc2R1bWFyb2MuY29tL21jcCJ9fQ%3D%3D`, or add [clients/lmstudio/mcp.json](clients/lmstudio/mcp.json) under Program, Install, Edit `mcp.json`. Use a model that is good at tool calls.

### Any other client

Point a Streamable HTTP MCP client at `https://marchesdumaroc.com/mcp`, no headers. Agents can read [llms-install.md](llms-install.md).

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

Marchés du Maroc est un serveur MCP gratuit pour les marchés publics marocains : avis d'appel d'offres ouverts et passés, bons de commande, acheteurs publics, entreprises attributaires, prix et dossiers de consultation. Branchez-le à Claude, ChatGPT, Cursor ou à votre propre agent avec l'adresse `https://marchesdumaroc.com/mcp` : pas de compte, pas de clé, lecture seule.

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
