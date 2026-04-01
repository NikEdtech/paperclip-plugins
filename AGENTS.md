# AGENTS.md — Plugin Repository Instructions

## What This Repo Is

A monorepo for custom Paperclip plugins. Each plugin lives in `packages/<plugin-name>/`.

## Key Rules

1. **Plugins are bridges, not executors.** They translate events between Paperclip and external systems.
2. **No business logic.** Don't generate content, run analytics, or make business decisions in a plugin.
3. **No hardcoded values.** Use Paperclip Secrets for credentials, config for IDs and URLs.
4. **General-purpose.** Every plugin should be usable by anyone running Paperclip, not just this project.
5. **Use `@paperclipai/plugin-sdk`.** Follow the official SDK patterns for manifest, jobs, routes.

## Plugin Types

| Type | Purpose | Example |
|------|---------|---------|
| **Event bridge** | React to Paperclip events, notify external system | Telegram notifications |
| **Inbound bridge** | Receive external events, create Paperclip entities | Webhook → Issue |
| **Monitor** | Periodically check something, create alerts | Credential expiry check |
| **UI extension** | Add UI panels to Paperclip frontend | Dashboard widget |

## Related

- Main project: https://github.com/NikEdtech/openclaw
- Paperclip Plugin SDK: `@paperclipai/plugin-sdk` on npm
- Community plugins: https://github.com/gsxdsm/awesome-paperclip
