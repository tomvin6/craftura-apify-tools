# Zapier No-Code Integration Recipes (All 22 Apify Actors)

Use Zapier's **Schedule by Zapier** + **Webhooks by Zapier (POST)** to connect any of the 22 Actors to Slack, HubSpot, Notion, Gmail, or Google Sheets in under 3 minutes.

## Universal Zapier POST Endpoint
```
POST https://api.apify.com/v2/acts/craftura~<ACTOR_SLUG>/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json
```

## Ready-to-Paste Payloads
1. **CISA KEV Critical CVEs (`cisa-kev-vulns-delta`):** `{"onlyNewItems": true, "ransomwareOnly": true, "watchlistKey": "zapier-sec"}`
2. **ClinicalTrials.gov Phase 3 (`clinical-trials-delta`):** `{"condition": "oncology", "phases": ["PHASE3"], "onlyNewItems": true}`
3. **DeFiLlama TVL Shock (`defillama-tvl-alerts-delta`):** `{"minTvlUsd": 100000000, "minAbsChange1dPct": 5.0, "alertsOnly": true}`
4. **US Federal Register Rules (`federal-register-rules-delta`):** `{"term": "artificial intelligence", "documentTypes": ["RULE", "PRORULE"], "onlyNewItems": true}`
5. **Cloud Status Outages (`cloud-status-incidents-delta`):** `{"providers": ["github", "cloudflare", "openai"], "minImpact": "major", "unresolvedOnly": true, "onlyNewItems": true}`
6. **Hacker News Brand Mentions (`hackernews-mentions-delta`):** `{"keywords": ["your-brand"], "minPoints": 5, "onlyNewItems": true}`
7. **Wikipedia Attention Spikes (`wikipedia-pageviews-trends`):** `{"articles": ["Nvidia", "OpenAI", "Anthropic"], "spikeMultiplier": 1.5}`
