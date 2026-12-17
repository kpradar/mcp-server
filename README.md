# KPRadar Official MCP Server (`Streamable HTTP`)

Official hosted Model Context Protocol (MCP `2025-06-18`) connector for **[KPRadar](https://kunpengllm.com/)** — query live B2B software buyer signals (`<= 5` replies) across Reddit, Hacker News, Bluesky, GitHub Discussions & Lobsters, discover unlocked Google Top-10 threads cited by ChatGPT Search & Perplexity, and verify public comment visibility via zero-cookie probes.

- **Remote Streamable HTTP Endpoint**: `https://mcp.kunpengllm.com/mcp`
- **Official MCP Registry ID**: `com.kunpengllm/kpradar`
- **Interactive Docs & Free API Key (10s Google/GitHub Sign-In)**: [https://kunpengllm.com/mcp-docs.html](https://kunpengllm.com/mcp-docs.html)

---

## Quick Setup (Zero Local Scrapers Required)

Unauthenticated `tools/call` requests work out of the box with a **zero-key live sandbox preview** (up to 6 preview calls/hour). To unlock full live search quotas (15 free live calls/month in the `$0` Free Sandbox, no credit card required), claim a personal Bearer key at [https://kunpengllm.com/app#mcp](https://kunpengllm.com/app#mcp).

### 1. Cursor IDE (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "kpradar": {
      "type": "http",
      "url": "[https://mcp.kunpengllm.com/mcp](https://mcp.kunpengllm.com/mcp)",
      "headers": {
        "Authorization": "Bearer YOUR_KPLLM_MCP_KEY"
      }
    }
  }
}
```

*(Tip: Omit the `headers` block if you want to test the instant zero-key sandbox preview first.)*

### 2. Claude Code CLI

```bash
claude mcp add --transport http kpradar [https://mcp.kunpengllm.com/mcp](https://mcp.kunpengllm.com/mcp) \
  --header "Authorization: Bearer YOUR_KPLLM_MCP_KEY"
```

### 3. Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "kpradar": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "[https://mcp.kunpengllm.com/mcp](https://mcp.kunpengllm.com/mcp)",
        "--header",
        "Authorization: Bearer YOUR_KPLLM_MCP_KEY"
      ]
    }
  }
}
```

---

## Exposed Read-Only Intelligence Tools (5 Tools)

1. **`search_high_intent_buyers`** — Search verified B2B software purchase, migration, and competitor-replacement threads (`<= 5` replies) across 5 developer and founder networks with ~98.4% keyword noise filtered out.
2. **`find_unlocked_geo_threads`** — Discover authoritative Google Top-10 Reddit (`<180d` unarchived) and Hacker News (`<14d` open) discussions actively cited by ChatGPT Search and Perplexity that remain unlocked for transparent engineering benchmarks.
3. **`analyze_competitor_pain_points`** — Aggregate real community pricing pushback, renewal complaints, and switching triggers for any named B2B SaaS competitor.
4. **`generate_safe_community_reply`** — Draft non-promotional, zero-link peer technical replies calibrated to community disclosure rules.
5. **`check_comment_shadowban`** — Run unauthenticated zero-cookie visibility probes from an external US-East node to verify whether a Reddit, Hacker News, or Bluesky comment is publicly visible or silently filtered.

---

## Links & Benchmarks

- **Live Buyer Stream Sandbox**: [https://kunpengllm.com/](https://kunpengllm.com/)
- **Alternatives & 2026 ChatGPT GEO Engineering Hub**: [https://kunpengllm.com/alternatives/](https://kunpengllm.com/alternatives/)
- **Free Web Comment Shadowban Checker**: [https://kunpengllm.com/shadowban-checker.html](https://kunpengllm.com/shadowban-checker.html)
- **License**: MIT (Client Connector & Configuration)
