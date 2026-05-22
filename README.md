# RFBrowser Plugin Marketplace

The official plugin marketplace for [RFBrowser](https://github.com/eeyzs1/rfbrowser) — an AI-powered knowledge browser.

## What is this?

This repository hosts the **plugin index** (`index.json`) that the RFBrowser app fetches to display available community plugins in the built-in Marketplace page.

## How it works

1. Each plugin lives in its own Git repository with a `manifest.yaml` at the root
2. This repository's `index.json` lists all published plugins with metadata and repo URLs
3. RFBrowser fetches this index, shows available plugins, and installs them via `git clone` into the user's vault

## Plugin Manifest Format

Each plugin repo must contain a `manifest.yaml`:

```yaml
id: com.example.my-plugin
name: My Plugin
version: 1.0.0
author: Author Name
description: What this plugin does
permissions:
  - knowledgeRead
  - aiChat
```

### Available Permissions

| Permission | Description |
|-----------|-------------|
| `knowledgeRead` | Read notes and search the vault |
| `knowledgeWrite` | Create and modify notes |
| `browserRead` | Read current browser URL |
| `browserWrite` | Navigate and control the browser |
| `aiChat` | Access AI chat and tools |
| `uiCommand` | Register command palette commands |
| `uiPanel` | Add custom UI panels |

## Publishing a Plugin

1. Create a public GitHub repo with your plugin code and a `manifest.yaml`
2. Fork this repository
3. Add your plugin entry to `index.json`
4. Submit a Pull Request

### index.json Entry Format

```json
{
  "id": "com.example.my-plugin",
  "name": "My Plugin",
  "description": "What this plugin does",
  "author": "Your Name",
  "version": "1.0.0",
  "repo": "https://github.com/your-username/your-plugin-repo",
  "tags": ["tag1", "tag2"],
  "downloads": 0
}
```

## License

MIT