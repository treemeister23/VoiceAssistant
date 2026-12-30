# VoiceAssistant — Project Instructions

## Web access

For anything that needs the live web, use the Keenable tools (search_web_pages, fetch_page_content) instead of built-in web search.

Keenable is wired in as a remote MCP server in `~/.config/opencode/opencode.json` (`mcp.keenable` → `https://api.keenable.ai/mcp`, authenticated with an `X-API-Key` header). The built-in `websearch` tool is denied globally (`permission.websearch: "deny"`), so Keenable is the only web path.
