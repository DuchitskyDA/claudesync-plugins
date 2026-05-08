# claudesync-plugins

Plugin and preset catalog for [claudesync](https://github.com/DuchitskyDA/claudesync).

The desktop app fetches `index.json` from this repo on start (cached 24h locally) and shows the plugins/presets in its UI. Edit `index.json` and PR — users see the update on next launch.

## Schema

See `index.json`. Each plugin entry:
- `id` — full identifier used in Claude Code's `enabledPlugins` (e.g. `frontend-design@claude-code-plugins`)
- `marketplace` (optional) — for non-built-in marketplaces, app adds them to `extraKnownMarketplaces`
- `requiresEnv` (optional) — env vars the plugin needs; app prompts the user with instructions

Presets are named groups: one click → all listed plugins activated together.

## Adding a plugin

1. Find its `marketplace.json` entry on GitHub.
2. Compute `id` as `<plugin-name>@<marketplace-name>`. For built-in marketplace `claude-plugins-official`, no `marketplace` field needed.
3. Append entry to `index.json` `plugins` array.
4. Optionally add to existing presets or create a new one.
5. PR.

## License

MIT
