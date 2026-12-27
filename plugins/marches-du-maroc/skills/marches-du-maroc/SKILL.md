---
name: marches-du-maroc
description: Search Moroccan public procurement on Marchés du Maroc over MCP: open and past appels d'offres, bons de commande, buyers, winning companies and price benchmarks. Use when someone asks about tenders in Morocco, who wins public orders, a competitor's public contracts, or what to charge in a public bid.
---

# Marchés du Maroc

Marchés du Maroc (https://marchesdumaroc.com) is an independent index of Moroccan public procurement: calls for tenders (appels d'offres), purchase orders (bons de commande), buyers, winning companies and prices. Data comes from the Portail marocain des marchés publics. It is in French; amounts are in MAD. Free and read only. Connect with OAuth (most clients do it for you) or a free personal key from marchesdumaroc.com.

## Server

This plugin connects the `marches-du-maroc` MCP server (`https://marchesdumaroc.com/mcp`, free account with OAuth or a personal key from https://marchesdumaroc.com/cle-mcp). Use it when the person asks about Moroccan tenders, public buyers, who wins public orders, competitors in public procurement, or what to charge in a public bid.

## How to chain the tools

1. Opportunities: `search_tenders` (French keywords work best; filters `sector`, `region`, `city`, `buyer_id`, `min_budget_mad`, `max_budget_mad`, `closing_within_days`; default is open tenders). For "which tenders fit this company", use `match_company` with a `website` or a `description`.
2. One tender: `get_tender` with the id from the results, then `tender_documents` for the CPS, RC and price schedule with download links.
3. Buyers: `search_buyers` then `get_buyer` (what it buys, who wins, at what price).
4. Competitors: `search_companies` then `get_company`; `compare_companies` takes 2 to 5 ids.
5. Pricing: `price_benchmark` (needs a `sector` key from `list_sectors`; optional `city` and `query`) gives the 25th, median and 75th percentile and comparable awards. `recent_awards` lists latest results.
6. Market size and trend: `market_overview` by sector, region or city.
7. `platform_info` gives live counts and the refresh schedule.

## Rules

- Quote the record's `official_url` (or `page`) so the person can open the official notice. Only the official notice is legally binding; tell the person to check deadlines and requirements there before bidding.
- Ids come from search results. Do not invent them.
- Answer in the person's language; the records are in French.

## Good prompts to suggest

- Quels appels d'offres de nettoyage sont ouverts à Casablanca ?
- Notre site est disway.com : quels marchés ouverts nous correspondent ?
- Compare DUGA et SIMAC : montants, acheteurs, secteurs.
- Quel est le prix médian d'un bon de commande de fournitures de bureau à Rabat ?

Limit: 120 tool calls per minute. Full tool list: https://marchesdumaroc.com/mcp
