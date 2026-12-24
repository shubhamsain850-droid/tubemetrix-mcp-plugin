# TubeMetrix MCP Plugin

Download YouTube comments and live chat, plus transcripts, channel updates and stream earnings audits, directly inside your AI assistant.

TubeMetrix is a hosted MCP server by RedFire Corporation. It gives your AI 7 tools: video/Shorts comments with nested replies, Community Post comments, live chat replay (incl. Super Chat/Membership/Jewels messages), transcripts, stream earnings audit, channel latest videos/streams, and points balance. Also available as a REST API (https://tubemetrix.net/api) and an n8n node `n8n-nodes-tubemetrix` (https://tubemetrix.net/n8n).

## Setup
1. Sign in at https://tubemetrix.net/api and create an API key (minimum 10,000-points balance; point packs start at ₹49).
2. Add the remote MCP server:
   - URL: https://tubemetrix.net/api/mcp (streamable-http)
   - Header: Authorization: Bearer <your API key>

Cursor (.cursor/mcp.json) and Cline (MCP settings) config:
```json
{
  "mcpServers": {
    "tubemetrix": {
      "url": "https://tubemetrix.net/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Pricing
Points-based pay-as-you-go from ₹49, charged by data returned: comments 1pt/10, live chat 1pt/30, transcript 1pt/150 words, earnings audit 100pts flat, channel check 10pts flat, minimum 10pts per call, empty/error = 0. Free weekly quota on the website.

Docs: https://tubemetrix.net/mcp · Website: https://tubemetrix.net
Support: support@tubemetrix.net
