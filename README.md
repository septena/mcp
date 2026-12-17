<img src="logo.png" alt="Septena" width="96" height="96">

# Septena MCP server

Tasks for you and your agents.

Septena is a task app for people who work with AI agents. Your agent can read Today, the Inbox, Upcoming and your Review list, search tasks, add tasks, keep project notes current and work through a task with you. Tasks you ask for land where you put them. Tasks the agent suggests wait in your Inbox until you accept them. An agent never marks its own work done: finished work waits in Review until you accept it or send it back. You can stop an agent on one task, or pause every agent, from the app, and the server enforces it on every write.

## Server

- URL: `https://api.septena.app/mcp`
- Transport: streamable HTTP
- Auth: OAuth 2.1 with PKCE and dynamic client registration. When you connect, a browser page shows a short code. You approve it in the Septena app, or sign in with email if you have no app yet. Scripts and other clients that cannot sign in use an agent key from Settings, then Agents.

Every tool works only on your own Septena data, and every tool carries MCP annotations (read-only, destructive, idempotent, open-world).

## Connect your client

Setup steps for each client are on https://septena.app/agents.

- **Claude**: add Septena from [the connector directory](https://claude.ai/directory/septena), or add a custom connector with `https://api.septena.app/mcp`.
- **ChatGPT**: add a custom MCP server with `https://api.septena.app/mcp` (OAuth).
- **Claude Code**: `claude plugin install septena --marketplace septena/septena` (or `claude mcp add --transport http septena https://api.septena.app/mcp`), then `/mcp`.
- **Codex**: `codex mcp add septena --url https://api.septena.app/mcp`
- **Cursor**: open `cursor://anysphere.cursor-deeplink/mcp/install?name=septena&config=eyJ1cmwiOiJodHRwczovL2FwaS5zZXB0ZW5hLmFwcC9tY3AifQ%3D%3D`
- **Gemini CLI**: `gemini extensions install https://github.com/septena/mcp`, then `/mcp auth septena`.
- **VS Code**: `code --add-mcp '{"name":"septena","type":"http","url":"https://api.septena.app/mcp"}'`
- **Other MCP clients with OAuth**: add `https://api.septena.app/mcp`. See https://septena.app/agents.

## For agents

The rules for working with Septena (search before you create, claim before you work, hand finished work to Review) are in https://api.septena.app/skill.md. [SEPTENA.md](SEPTENA.md) has the short version.

## Links

- Website: https://septena.app
- Privacy: https://septena.app/privacy
- Support: https://septena.app/support
- App source (MIT): https://github.com/septena/septena

## License

MIT. See [LICENSE](LICENSE).
