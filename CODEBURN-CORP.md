# codeburn-corp

An internal fork of [CodeBurn](https://github.com/getagentseal/codeburn), based on the `v0.9.28` tag (`92d8d081`). It's for use on work laptops. It removes the features that open network listeners, push data off the machine, or store tokens insecurely. Everything else behaves like upstream 0.9.28.

## What's removed

| Upstream feature | What it did | Why it's removed |
|---|---|---|
| `codeburn share` | Served this machine's usage to paired devices | Listens on all interfaces (`0.0.0.0`) with a self-signed cert and advertises itself over mDNS (Bonjour) on the local network |
| `codeburn devices` | Discovered and paired with sharing devices, pulled their usage | Same LAN sharing feature |
| `codeburn identity` (no action) | Printed this device's sharing identity | Sharing only. `identity list` and `identity-label` stay; they're local |
| Web dashboard sharing (`/api/share/*`, `/api/devices/*`, `/api/identity`) | Pairing and share controls in `codeburn web`, plus auto-starting a share server when "share always" was saved | Same LAN sharing feature. `/api/devices` now returns only this machine |
| `status --scope combined` device pull | Merged paired devices into the menubar payload | Sharing only. The flag still works but emits the local payload with no `combined` block |
| `codeburn sync` (all subcommands) | OAuth login and push of usage to a remote receiver, plus a launchd schedule | Sends data off the machine. It also stored its refresh token with `security add-generic-password -w <token>`, which exposes the token in the process arguments |
| `codeburn plugin add <name>` (remote) | Downloaded plugins from the sync org receiver | Authenticated with the sync OAuth token. Local-path installs still work |
| `codeburn update` | Self-update | It would install upstream `codeburn@latest` over this fork and pull app binaries from GitHub. Set `CODEBURN_CORP_ALLOW_UPDATE=1` to bypass |

Changed: the bundled Claude Code plugin (`plugins/codeburn/.mcp.json`) now runs the installed `codeburn mcp`. Upstream's runs `npx -y codeburn@<version> mcp`, which fetches upstream CodeBurn from npm.

Modules and dependencies removed:
- `src/sharing/*`
- `src/sync/*`, except `otlp.ts` (a pure payload builder still used by work units and the plugin exporter)
- the `bonjour-service`, `selfsigned` and `@types/selfsigned` dependencies

Tests that only covered the removed features are deleted. Tests that checked the sync wire payload in passing are trimmed, and the menubar combined-scope tests now assert that no `combined` block is emitted.

## Not changed, but worth knowing

- **`codeburn quota`** still reads the Claude Code OAuth token from the macOS Keychain (`security find-generic-password -s "Claude Code-credentials" -w`) and calls `api.anthropic.com/api/oauth/usage`. It also refreshes Codex and Gemini OAuth tokens if you're signed in to those tools. Avoid it, or remove it in a later change.
- **`codeburn menubar`** downloads the menubar app from GitHub releases.
- **Default runs** (`report`, `today`, `web` and so on) read the local session logs, including every Claude Code transcript under `~/.claude/projects`. The only network calls are LiteLLM prices (at most once a day) and Frankfurter exchange rates (only for a non-USD currency).
- The macOS, Windows, GNOME and VS Code apps in this repo are unchanged and aren't built by this fork.

## Build and install

```sh
npm ci --ignore-scripts
npm run build        # CLI + dashboard; `npm run build:cli` for the CLI only
npm test
npm pack             # -> codeburn-corp-<version>.tgz
npm install -g ./codeburn-corp-<version>.tgz
```

Install the packed tarball rather than `npm install -g .`, which symlinks the checkout so the installed build changes with every pull. Claude Code setup (MCP server, plugin, Guard) is in the README's "Install this fork" section.

`"private": true` in `package.json` blocks an accidental `npm publish`.

## Updating from upstream

1. Fetch the upstream tags (the clone's `upstream` remote points at `getagentseal/codeburn`).
2. Review the diff between the old and new tags. Look especially at `src/quota/`, any network or Keychain code, and new commands.
3. Rebase or merge this branch onto the new tag, then rebuild and run the tests.
