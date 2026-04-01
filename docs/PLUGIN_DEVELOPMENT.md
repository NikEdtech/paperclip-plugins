# Plugin Development Guide

## Prerequisites

- Node.js 20+
- npm 10+
- `@paperclipai/plugin-sdk` (latest from npm)

## Creating a New Plugin

### 1. Scaffold

```bash
mkdir packages/<plugin-name>
cd packages/<plugin-name>
npm init -y
npm install @paperclipai/plugin-sdk typescript
```

### 2. Plugin Structure

```
packages/<plugin-name>/
├── package.json
├── tsconfig.json
├── src/
│   ├── manifest.ts      # Plugin metadata, config schema, jobs
│   └── worker.ts        # Job execution logic
└── dist/                # Built output
```

### 3. Manifest

```typescript
import { defineManifest } from "@paperclipai/plugin-sdk";

export default defineManifest({
  name: "My Plugin",
  description: "What this plugin does",
  version: "0.1.0",
  author: "NikEdtech",

  config: [
    {
      key: "someApiKeyRef",
      label: "API Key (secret reference)",
      type: "string",
      isSecret: true,
    },
  ],

  jobs: [
    {
      key: "my-check",
      name: "My Periodic Check",
      description: "Checks something periodically",
      schedule: { default: "0 9 * * *" },
    },
  ],
});
```

### 4. Worker

```typescript
import { defineWorker } from "@paperclipai/plugin-sdk";

export default defineWorker({
  jobs: {
    "my-check": async ({ config, api, activity }) => {
      // Use config for settings, api to interact with Paperclip, activity to log
      activity.log({ level: "info", message: "Running check..." });

      // Example: create an issue if something needs attention
      await api.issues.create({
        title: "Something needs attention",
        description: "Details here",
        priority: "high",
      });
    },
  },
});
```

### 5. Build

Add to `tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "dist",
    "declaration": true,
    "strict": true
  },
  "include": ["src"]
}
```

Add build script to `package.json`:
```json
{
  "scripts": {
    "build": "tsc"
  }
}
```

### 6. Deploy

```bash
# From the openclaw repo root:
make deploy-plugin PLUGIN=<plugin-name>
```

This builds the plugin, copies it to the Paperclip container on VPS, and outputs instructions for API installation.

## Design Checklist

Before shipping a plugin, verify:

- [ ] No hardcoded credentials or project-specific values
- [ ] All secrets use `isSecret: true` config fields
- [ ] Plugin works independently of OpenClaw
- [ ] Job schedules have sensible defaults
- [ ] Error handling doesn't crash the plugin on transient failures
- [ ] Activity log messages are useful for debugging
- [ ] README documents what the plugin does and how to configure it

## Testing

Currently manual:
1. Build the plugin
2. Deploy to VPS
3. Install via Paperclip API
4. Trigger jobs manually or wait for schedule
5. Check Paperclip activity log for errors

## Resources

- [Paperclip Plugin SDK](https://www.npmjs.com/package/@paperclipai/plugin-sdk)
- [awesome-paperclip](https://github.com/gsxdsm/awesome-paperclip) — community plugins for reference
- [paperclip-plugin-telegram](https://github.com/mvanhorn/paperclip-plugin-telegram) — well-structured example
