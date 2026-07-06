# aurora-lite

A minimal, public [Claude Code](https://code.claude.com) plugin with three everyday skills:

- **`/aurora-lite:capture`** — quick-add a thought/note without leaving the terminal
- **`/aurora-lite:voice`** — draft or rewrite human-facing copy in a consistent voice
- **`/aurora-lite:save-learnings`** — review the session and extract reusable takeaways

This repo is *both* a plugin and its own one-plugin marketplace (`.claude-plugin/marketplace.json`).
The plugin ships **no `version` field**, so every pushed commit is treated as a new version —
machines with auto-update on stay in sync hands-off.

## Install

```
/plugin marketplace add nameuncommon/aurora-lite
/plugin install aurora-lite@aurora-lite
/reload-plugins
```

## Stay auto-updated

Turn on auto-update once (persists): `/plugin` → **Marketplaces** tab → select
**aurora-lite** → **Enable auto-update**. Claude Code then refreshes the marketplace and
pulls the latest commit on startup.

Or declare it in `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "aurora-lite": {
      "source": { "source": "github", "repo": "nameuncommon/aurora-lite" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "aurora-lite@aurora-lite": true
  }
}
```

## Note

These skills originate from a personal Obsidian/PARA setup and reference vault paths under
`~/Developer/aurora-archive/`. They run anywhere, but the file-writing steps assume that vault
exists. Adapt the paths in each `skills/<name>/SKILL.md` to fit your own setup.
