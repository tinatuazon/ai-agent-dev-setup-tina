# VERIFICATION.md - Proof of Functionality

## MCP Server Functionality in Claude Desktop

Below are screenshots showing each MCP server working in Claude Desktop:

| MCP Server         | Screenshot                                      |
|--------------------|------------------------------------------------|
| Rolldice           | ![Rolldice MCP connection success](mcp-configs/assets/rolldice-success.jfif) |
| Bootcamp AI Agent  | ![Bootcamp AI Agent MCP connection success](mcp-configs/assets/bootcamp-ai-agent-success.jfif) |
| Calendar Booking   | ![Calendar Booking MCP connection success](mcp-configs/assets/calendar-booking-success.jfif) |
| GitHub             | ![GitHub MCP connection success](mcp-configs/assets/github-pat-success.jfif) |

---

## Example: Using GitHub MCP Server

*Due to the absence of git in this environment, direct repository interaction and commit history cannot be shown. However, below is an example of how the GitHub MCP server would be used to interact with a repository:*

```
# Example: Creating an issue via GitHub MCP
POST /mcp/github/issues
{
  "title": "Test Issue",
  "body": "This is a test issue created via MCP server."
}
```

---

## Git Commit History

*Git is not available in this environment, so commit history cannot be displayed. In a typical workflow, you would see a log similar to:*

```
git log --oneline
abc1234 Add README and reflection
bcd2345 Update MCP server documentation
cde3456 Initial commit
```

---

*Replace example commands and logs with real data if git functionality becomes available.*
