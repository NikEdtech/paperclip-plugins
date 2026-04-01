# paperclip-plugins

Custom Paperclip plugins. General-purpose, open-source, and reusable.

## Architecture

These plugins are **bridges** (Layer 2) in a three-layer system:
- **Layer 1 — Paperclip:** Orchestrator (goals, issues, routines, approvals)
- **Layer 2 — Plugins:** Communication bridges (this repo)
- **Layer 3 — OpenClaw:** Executor (agent runtime, code, API calls)

**Key rule:** Plugins must never contain execution logic. They bridge events between Paperclip and external systems.

## Plugins

| Plugin | Status | Purpose |
|--------|--------|---------|
| credential-monitor | Planned | Monitor API key expiry, balance alerts → create issues |

## Community Plugins We Use

These are installed from npm, not maintained here:

| Plugin | npm | Purpose |
|--------|-----|---------|
| paperclip-plugin-telegram | `paperclip-plugin-telegram` | Telegram notifications, voice transcription, approvals, commands |

## Development

See [docs/PLUGIN_DEVELOPMENT.md](docs/PLUGIN_DEVELOPMENT.md) for development guide.

### Quick start

```bash
cd packages/<plugin-name>
npm install
npm run build
```

### Deploy to VPS

```bash
# From the openclaw repo:
make deploy-plugin PLUGIN=<plugin-name>
```

## Structure

```
paperclip-plugins/
├── packages/             # One directory per plugin
│   └── credential-monitor/
├── docs/
│   └── PLUGIN_DEVELOPMENT.md
├── scripts/
└── README.md
```

## License

MIT
