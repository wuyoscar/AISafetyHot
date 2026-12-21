# Update / uninstall AI Safety HOT MCP

**AI Safety HOT has discontinued its public MCP, REST API, RSS, and Markdown export interfaces** due to server maintenance costs and difficulty resisting large-scale automated scraping. `https://aisafetyhot.com/api/mcp` no longer serves public MCP clients.

If you previously installed the MCP server or MCP-backed skills, remove them:

- **Claude Code**: `claude plugin uninstall aisafetyhot@aisafetyhot-hub` (MCP only: `claude mcp remove aisafetyhot`)
- **Codex**: `codex mcp remove aisafetyhot` and `npx skills remove aisafety-hot aisafety-brief aisafety-watch`
- **Other clients**: delete the `aisafetyhot` entry from your MCP settings.

`aisafety-paper-scout` can still read the static paper index directly from this repository (`daily-papers/`). Normal website reading remains open at https://aisafetyhot.com. For inquiries, email wuy7117@gmail.com.
