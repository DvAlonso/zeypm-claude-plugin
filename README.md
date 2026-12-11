# zeypm — Claude Code plugin

Agent tooling for projects tracked in [zeypm](https://zeypm.com): the
`zeypm-tracking` skill, a non-blocking Stop reminder hook, and session-start
tracking context. Installing the plugin replaces copy-pasting these files from
the app's Resources tab — updates ship automatically when this repo moves.

## Install

**Just for yourself:**

```
/plugin marketplace add DvAlonso/zeypm-claude-plugin
/plugin install zeypm@zeypm
```

This enables the plugin across all your projects — which is safe: its
session context and reminders only activate in projects that are actually
wired to zeypm (a `zeypm` server in the project's `.mcp.json`, or an existing
vendored setup). Everywhere else it stays silent.

**For the whole team (shared repo):**

```
claude plugin marketplace add DvAlonso/zeypm-claude-plugin --scope project
claude plugin install zeypm@zeypm --scope project
```

Both commands matter: together they record the marketplace
(`extraKnownMarketplaces`) and the plugin (`enabledPlugins`) in the repo's
`.claude/settings.json` — commit that file. Teammates are then offered the
plugin on their first session (workspace trust, then a one-time install
approval in `/plugin`); nothing installs silently, by design. Each teammate
still completes their own MCP OAuth (below).

## What's inside

- **`zeypm-tracking` skill** — how agents keep the project's zeypm tracker
  and Doc Hub current. On first run it *interviews you* about how your
  project works (stage flow, where findings go, doc mirroring, roadmap) and
  stores the confirmed answers in `.claude/zeypm-conventions.md` — committed
  with your repo, editable by hand, and always winning over the skill's
  defaults. It adapts to your tracker's structure; it never imposes one
  (seeding a structure is offered only for an empty tracker with a written
  plan).
- **Stop reminder hook** — fires when a session changed code without a single
  tracker write. Mode is yours: `nudge` (default, non-blocking), `block`, or
  `off`.
- **Session-start context** — a short summary of the tracking contract plus
  your project's conventions file, injected automatically; no CLAUDE.md paste
  needed.
- **`/zeypm:connect` command** — wires the current project to its zeypm MCP
  connection: paste the connection URL, it writes `.mcp.json` for you, then
  `/mcp` completes OAuth.

## Configuration

Set at install time (`--config key=value`) or later via the `/plugin` panel:

- `stop_reminder_mode` — `nudge` (default) · `block` · `off`.
- `inject_context` — `true` (default) · `false` if you keep the tracking
  contract in your own CLAUDE.md.
- `offer_seeding` — `true` (default) · `false` to never be offered a seeded
  tracker structure, even on an empty tracker.

## Connect your project's zeypm MCP

Each connection is scoped and authorized per project, so minting it stays an
in-app step — everything after that is one command:

1. In zeypm, open your project → **MCP** tab → **Connections** and create a
   connection (capability `read_write`; `full` if the agent should seed
   lists and manage docs). Copy the connection URL.
2. Run **`/zeypm:connect`** in Claude Code and paste the URL — it writes the
   project's `.mcp.json`; then `/mcp` completes OAuth in the browser.
3. After you sign in, pick your agent or create one (named after you by
   default, like "Dan's Claude"). Everything this session writes is
   attributed to that agent, owned by you. Teammates can share the same
   connection: each signs in as their own agent. Manage yours in zeypm under
   **Settings › Agents**.

Signed in before named agents? Your session still writes as the org's shared
agent — run `/mcp`, sign out of the zeypm server and sign in again to pick
your own.

**Two Claude accounts on one machine** (say, a client's account and your
own): give each its own config directory, e.g.
`CLAUDE_CONFIG_DIR=~/.claude-acme claude`, and each sign-in gets its own
agent — "David's Zen Agent", "David's Acme Agent".

Prefer the CLI? `claude mcp add --transport http --scope project zeypm
<connection-url>` does the same thing.

## Updating

Claude Code refreshes marketplaces in the background; new versions apply on
the next session. To force it: `/plugin marketplace update zeypm`.

## About this repo

This repo is a build artifact — the canonical sources live in the zeypm
codebase and are published here by a release script. Issues and ideas are
welcome; code changes land upstream, not via PRs here. MIT licensed.
