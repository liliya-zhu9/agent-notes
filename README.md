# agent-notes

Working notes on AI agent workflows, browser automation, and MCP tooling.

This repository is a personal notebook. It records what worked, what failed and why while
running AI agents against real websites and real accounts. None of it is production code.

## Contents

- [Running an agent in a browser](#running-an-agent-in-a-browser)
- [MCP server configuration](#mcp-server-configuration)
- [Operator checklist](#operator-checklist)

## Running an agent in a browser

Notes from driving a browser from an agent loop.

- **Start from the site's own navigation.** Deep links fail more often than going to the
  home page and clicking through, especially on sites with session-bound URLs.
- **Keep one session per site.** Logins, carts and multi-step forms assume a stable cookie
  jar; opening a second session mid-flow is the most common way to lose state.
- **"Accepted" is not "attached".** An upload or a form fill can be accepted by the page and
  still rejected by the server. Verify on the page that the change actually landed.
- **Do not poll quickly.** A reload every few seconds looks like a macro, gets flagged and
  can cost the account. One check now, another a minute later, is usually enough.
- **Read the record, not the toast.** A success banner and a saved record are different
  facts. The confirmation number is the outcome.
## MCP server configuration

A short starting configuration:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/notes"]
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

Keep the list short. Every server added is another tool surface the model has to choose
from, and a long list measurably degrades tool selection.

## Operator checklist

Before handing an agent a task that touches an external account:

1. Does the task need to write anything? If not, run it read-only.
2. Is there a step that cannot be undone, such as a payment, a deletion, or a message sent
   in someone's name? Stop there and confirm first.
3. Can the result be verified from a record rather than from a success message?
4. What is the fallback if the page changes shape tomorrow?

## License

Free to read, copy and adapt.


