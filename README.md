# SEC EDGAR Form D Private Startup Funding Filings — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://www.sec.gov/cgi-bin/browse-edgar?action=getcurrent&type=D&output=atom` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/sec-edgar-form-d-startup-funding
- **Apify Actor ID:** `furkan_orbeyi/sec-edgar-form-d-startup-funding`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-sec-edgar-form-d-startup-funding": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/sec-edgar-form-d-startup-funding"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "D - GoodFin Venture CXXIII (0002165115) (Filer)",
  "link": "https://www.sec.gov/Archives/edgar/data/2165115/000216511526000001/0002165115-26-000001-index.htm",
  "updated": "2026-12-02T13:39:14-05:00",
  "summary": "<b>Filed:</b> 2026-12-02 <b>AccNo:</b> 0002165115-26-000001 <b>Size:</b> 7 KB <br>Item 3C: Investment Company Act Section 3(c) <br>Item 3C.1: Section 3(c)(1)",
  "_sourceUrl": "https://www.sec.gov/cgi-bin/browse-edgar?action=getcurrent&type=D&output=atom",
  "_extractedAt": "2026-12-02T18:39:45.386Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~sec-edgar-form-d-startup-funding/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
