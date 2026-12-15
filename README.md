# Bolster plugin for Claude

The plugin is in [`plugin/`](plugin/): submit that folder to the Claude plugin directory.
It keeps only the file types the directory accepts (Markdown, JSON and a PNG icon);
its MCP server is declared in `plugin/.claude-plugin/plugin.json`, not a `.mcp.json`.
This root holds what is not part of the Claude plugin: the marketplace listing for
`/plugin marketplace add` and OpenAI's package in `openai/`.

The directory listing reads the `directory` branch, which is `plugin/` alone at its
root (the listing's path is fixed to the repository root). Pushing changes under
`plugin/**` or `openai/**` to `main` automatically runs
`.github/workflows/release-plugin.yml` to verify versions/file types, sync `plugin/`
to `directory` (only when `plugin/` changed), and build/attach `bolster-claude.zip`
and `bolster-openai.zip` to the matching `v<version>` GitHub Release. To refresh
`directory` manually:

```bash
git subtree split --prefix=plugin -b directory && git push origin directory
```

See [`plugin/README.md`](plugin/README.md) for what the plugin does.

## Install (Claude Code)

```
/plugin marketplace add TryBolster-ai/bolster-claude-plugin
/plugin install bolster@bolster-tools
```

Claude on the web, desktop and mobile can connect to the same server as a connector:
**Settings → Connectors → Add custom connector**, with `https://mcp.bolsterbuilt.com/mcp`.

## Privacy and support

- Privacy policy: https://www.bolsterbuilt.com/privacy-policy/
- Documentation: https://www.bolsterbuilt.com/docs
- Help: https://www.bolsterbuilt.com/learn/connect-bolster-to-claude-and-chatgpt/

The directory's automated review refuses install steps, commands and web addresses
inside the plugin folder, so they live here, outside what it reviews.

## Building the upload ZIPs

The directories take a ZIP upload. Run this from the repository root; it writes
`dist/bolster-claude.zip` (the Claude plugin) and `dist/bolster-openai.zip` (OpenAI's
layout: `plugin.json` and `mcp.json` at the root, `skills/` and `assets/` beside them).
Neither carries a key: the MCP server signs each user in with OAuth. It is kept here
rather than as a script because the plugin directory accepts no script files.

```bash
rm -rf dist && mkdir -p dist/openai/assets
(cd plugin && zip -qr ../dist/bolster-claude.zip .claude-plugin skills README.md LICENSE.txt -x '.DS_Store')
cp openai/plugin.json openai/mcp.json plugin/LICENSE.txt dist/openai/
cp -R plugin/skills dist/openai/skills
cp plugin/.claude-plugin/icon.png dist/openai/assets/icon.png
cp plugin/.claude-plugin/icon.png dist/openai/assets/logo.png
(cd dist/openai && zip -qr ../bolster-openai.zip . -x '.DS_Store')
rm -rf dist/openai
```
