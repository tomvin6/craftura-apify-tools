# MCP Integration Guide — Connect All 6 Actors to AI Agents

Replace `craftura` and `YOUR_APIFY_TOKEN` with your Apify values.

## 1. Claude Desktop / Cursor / Windsurf (Hosted Apify MCP Server)

Add this block to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "apify-data-monitors": {
      "url": "https://mcp.apify.com/?tools=craftura/gov-tenders-monitor,craftura/saas-pricing-diff-monitor,craftura/multi-ats-jobs-monitor,craftura/web-to-clean-markdown-mcp,craftura/sec-edgar-filings-delta,craftura/fda-recalls-delta",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## 2. Direct Standby MCP Endpoint (Web-to-Clean-Markdown)

Once `web-to-clean-markdown-mcp` is published with Standby mode enabled, any Streamable HTTP MCP client can connect directly to:

```text
https://craftura--web-to-clean-markdown-mcp.apify.actor/mcp
```

## 3. Local Stdio MCP Bridge

```bash
npx -y @apify/actors-mcp-server --tools craftura/gov-tenders-monitor,craftura/sec-edgar-filings-delta
```

## 4. Example Agent Prompts
- *"Check EU TED, UK Contracts Finder, and US Grants.gov for new cloud security tenders published this week."*
- *"Check if Linear or Supabase changed any pricing tiers since last Monday."*
- *"Pull the latest 8-K and Form 4 SEC EDGAR filings for Apple (CIK 0000320193) and NVIDIA (CIK 0001045810)."*
- *"List all Class I FDA drug and medical device recalls reported recently."*
