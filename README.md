# Jibble MCP server guide

The Jibble MCP server connects AI assistants to [Jibble](https://www.jibble.io), so you can track time and manage your workspace by asking in plain language.

- **Server URL**: `https://mcp.jibble.io`
- **Sign-in**: Jibble OAuth in your browser. Sign in, pick an organization and approve access. There is no API key to configure.

## What you can do

- **Time tracking**: clock in and out, start and end breaks, view time entries, see who is clocked in, out or on break
- **Timesheets and reports**: timesheet summaries for ranges of up to 31 days, reports grouped by project, client or activity
- **Time off**: request leave, check balances and history, browse policies
- **Workspace**: people, groups, activities, projects, clients, locations, positions, schedules and organization settings

What you can see and change follows your role and permissions in Jibble. The tools on offer can differ between clients.

## Gemini CLI

This repository is a [Gemini CLI](https://geminicli.com) extension. Install it:

```sh
gemini extensions install https://github.com/Jibble-Group/mcp-server-guide
```

Start Gemini CLI, then sign in:

```
/mcp auth jibble
```

Update or remove it later:

```sh
gemini extensions update jibble
gemini extensions uninstall jibble
```

## Claude and ChatGPT

Jibble has official apps for Claude and ChatGPT. Install them from each product's app directory.

## Cursor

Add the server to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "jibble": {
      "url": "https://mcp.jibble.io"
    }
  }
}
```

Open **Settings → MCP**, click **Connect** next to `jibble` and finish the sign-in in the browser.

## VS Code

Run **MCP: Open User Configuration** from the Command Palette, or create `.vscode/mcp.json` in a workspace, and add:

```json
{
  "servers": {
    "jibble": {
      "type": "http",
      "url": "https://mcp.jibble.io"
    }
  }
}
```

Click **Start** above the entry and allow the sign-in when VS Code asks. The tools appear in Copilot Chat agent mode.

## Example prompts

- "Clock me in on the Website Redesign project"
- "How many hours did my team track last week?"
- "What is my remaining annual leave balance?"
- "Who is on break right now?"

## Support

Visit the [Jibble Help Center](https://www.jibble.io/help) or contact Jibble support.
