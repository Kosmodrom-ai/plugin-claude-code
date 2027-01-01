# Kosmodrom plugin for Claude Code

Connects Claude Code to [Kosmodrom](https://www.kosmodrom.ai/en/), a task tracker for product teams, through the Kosmodrom MCP server. With this plugin installed, Claude Code can search and read projects, features, tasks and bugs, update statuses and worklogs, work with team chats and agent memory, and inspect the code context of repositories connected to your Kosmodrom account.

All actions run on behalf of the signed-in user and stay within their existing permissions. Deleting data and releasing versions happen only at the user's explicit request.

## Installation

Add the marketplace and install the default OAuth plugin from GitHub (no token required):

```sh
claude plugin marketplace add Kosmodrom-ai/plugin-claude-code
claude plugin install kosmodrom@soft-artel
```

If you prefer a personal access token instead of OAuth (for example, in headless environments), install the companion token plugin from the same marketplace:

```sh
claude plugin install kosmodrom-token@soft-artel
```

## Plugins and authentication

| Plugin | Server address | Sign-in |
| --- | --- | --- |
| `kosmodrom` | `https://mcp.kosmodrom.ai` | OAuth (default, no token required) |
| `kosmodrom-token` | `https://mcp-pat.kosmodrom.ai` | Personal access token (`userConfig.kosmodrom_token`, `sensitive: true`) |

- **OAuth (`kosmodrom`):** opens the standard Kosmodrom OAuth sign-in flow. No personal token is required.
- **Personal access token (`kosmodrom-token`):** packaged as a separate plugin in the same marketplace so OAuth users never get an HTTP 401 error from an unset token. Issue a token in your Kosmodrom profile under **AI agents** and enter it in the `kosmodrom_token` plugin setting. Claude Code stores the token in secure credential storage and does not read user environment variables.

## What the agent gets

- Search and read projects, features, tasks and bugs.
- Create and update tasks, move them through workflow stages, log work and work with team chats.
- Read code context of repositories connected to Kosmodrom.

## Data & Privacy

The plugins only forward requests to the Kosmodrom MCP endpoints (`https://mcp.kosmodrom.ai` and `https://mcp-pat.kosmodrom.ai`) on behalf of the signed-in user. They do not bundle local telemetry or read user environment variables.

## Other Kosmodrom plugins

- [Grok Build (formerly Cursor)](https://github.com/Kosmodrom-ai/plugin-cursor)
- [VS Code & GitHub Copilot CLI](https://github.com/Kosmodrom-ai/plugin-vscode)
- [Kimi Code](https://github.com/Kosmodrom-ai/plugin-kimi-code)
- [Google Antigravity](https://github.com/Kosmodrom-ai/plugin-antigravity)

## License

[MIT](LICENSE)

---

## Кратко по-русски

Плагин Космодрома для Claude Code. Установка из GitHub (OAuth по умолчанию, токен не нужен):

```sh
claude plugin marketplace add Kosmodrom-ai/plugin-claude-code
claude plugin install kosmodrom@soft-artel
```

Для входа по персональному токену из профиля Космодрома (**AI Агенты**) ставится отдельный плагин из того же маркетплейса:

```sh
claude plugin install kosmodrom-token@soft-artel
```

Токен задается через настройку `kosmodrom_token` (`sensitive: true`). Разделение на два плагина нужно, чтобы при работе через OAuth не было ошибки `HTTP 401` от незаданного токена на `https://mcp-pat.kosmodrom.ai`.
