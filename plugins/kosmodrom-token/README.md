# Kosmodrom (Personal Access Token) plugin for Claude Code

Connects Claude Code to [Kosmodrom](https://www.kosmodrom.ai/en/) using a personal access token (`https://mcp-pat.kosmodrom.ai`) instead of OAuth. This companion plugin is intended for headless or token-based workflows; for interactive OAuth sign-in, install `kosmodrom@soft-artel` from the same marketplace.

## Installation

```sh
claude plugin marketplace add Kosmodrom-ai/plugin-claude-code
claude plugin install kosmodrom-token@soft-artel
```

## Configuration

Issue a personal access token in your Kosmodrom profile under **AI agents** and set the `kosmodrom_token` option when prompted (or via `/plugin configure kosmodrom-token@soft-artel`). Claude Code stores the token in secure credential storage and does not read user environment variables.

## Data & Privacy

This plugin only forwards requests to `https://mcp-pat.kosmodrom.ai` on behalf of the token owner. It does not bundle local telemetry or read user environment variables.

## License

[MIT](../../LICENSE)

---

## Кратко по-русски

Плагин Космодрома для Claude Code с входом по персональному токену (`https://mcp-pat.kosmodrom.ai`). Для входа через OAuth ставьте основной плагин `kosmodrom@soft-artel` из того же маркетплейса. Токен выпускается в профиле Космодрома (**AI Агенты**) и сохраняется через настройку `kosmodrom_token` (`sensitive: true`).
