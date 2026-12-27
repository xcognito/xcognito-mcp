# xcognito Energy Evidence Radar — Public Read-Only MCP

Public, authless, read-only **Model Context Protocol (`MCP 2025-03-26`)** remote server for upstream, subsea, midstream, and downstream energy technology adoption intelligence (`2009–2026`) grounded in verbatim primary `https://` citations.

- **Remote Endpoint (Streamable HTTP):** `https://mcp.xcognito.ai/mcp`
- **Authentication:** None (public read-only v1)
- **Server Card (SEP-1649):** `https://mcp.xcognito.ai/.well-known/mcp/server-card.json`
- **Registry Manifest:** `https://mcp.xcognito.ai/server.json`
- **Health Check:** `https://mcp.xcognito.ai/health`
- **Docs / Privacy / Terms:** [xcognito.ai/mcp/](https://xcognito.ai/mcp/) · [Privacy](https://xcognito.ai/privacy/) · [Terms](https://xcognito.ai/terms/)
- **Contact & Invitation-Only Design Pilots:** `contact@xcognito.ai`

> This repository hosts the public distribution metadata, schema manifest, and client configuration snippets for the hosted remote server at `https://mcp.xcognito.ai/mcp`.

## Tools (8, all `readOnlyHint: true`)

1. `search` — Discovery search across energy technologies, operators, and verified adoption cells
2. `fetch` — Detail fetch (`tech:<code>`, `operator:<key>`, `cell:<key>:<code>`)
3. `list_energy_technologies` — Filter 48 standardized ISA-95 / SPE / ISO 14224 concepts
4. `get_technology_hype_profile` — Adoption profile, lead/lag, quantified outcome benchmarks, and autonomy maturity
5. `compare_operators_on_tech` — Side-by-side operator maturity comparison with primary `https://` citations
6. `build_readiness_scorecard` — Up to 3 technologies × 5 operators readiness matrix
7. `get_impact_synthesis_brief` — Weekly/monthly/quarterly mover and cohort synthesis brief
8. `list_technology_providers` — Aggregate energy technology provider leaderboard (OFS, industrial AI/cloud, OEMs, EPC primes)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http xcognito https://mcp.xcognito.ai/mcp
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "xcognito": {
      "url": "https://mcp.xcognito.ai/mcp"
    }
  }
}
```

### OpenAI Codex CLI
```bash
codex mcp add xcognito --url https://mcp.xcognito.ai/mcp
```

### Antigravity CLI
```bash
agy mcp add xcognito https://mcp.xcognito.ai/mcp
```

Additional client configs (Claude Desktop, Gemini CLI, OpenAI Responses API, `treg.to`) are in [`configs/`](./configs/).
