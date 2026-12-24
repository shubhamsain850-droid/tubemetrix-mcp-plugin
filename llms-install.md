# TubeMetrix MCP — install instructions for Cline
This is a hosted remote MCP server. Nothing to clone, build or run.
1. Ask the user for their TubeMetrix API key (created at https://tubemetrix.net/api; 10,000-points minimum balance).
2. Add to Cline MCP settings:
```json
{
  "mcpServers": {
    "tubemetrix": {
      "url": "https://tubemetrix.net/api/mcp",
      "headers": { "Authorization": "Bearer USER_API_KEY" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
3. Verify by calling get_credit_balance (free).
