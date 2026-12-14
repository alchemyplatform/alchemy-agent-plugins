# Alchemy plugin for Claude Code

A [Claude Code](https://code.claude.com/) plugin that connects Claude to
[Alchemy](https://www.alchemy.com/) — query blockchain data across 100+ chains and
manage your Alchemy apps directly from your agent, backed by the hosted
[Alchemy MCP server](https://mcp.alchemy.com/mcp).

This repository is a **plugin marketplace**. It contains the Claude Code plugin `alchemy`, a Cursor plugin at `plugins/alchemy-cursor`, an Antigravity plugin at `plugins/alchemy-antigravity`, a Grok Build plugin at `plugins/alchemy-grok`, and a Gemini CLI extension (`gemini-extension.json` at the root).

## Install

```bash
# In Claude Code:
/plugin marketplace add alchemyplatform/alchemy-agent-plugins
/plugin install alchemy@alchemy
```

On first use you'll be prompted to authenticate with Alchemy via OAuth. After
connecting, run `/alchemy:setup` to pick which Alchemy app to use.

### Upgrading from 0.1.x

Version 0.2.0 no longer bundles the `alchemy-cli` and `agentic-gateway` skills.
If you used them, install them from
[`alchemyplatform/skills`](https://github.com/alchemyplatform/skills) with
`npx skills add alchemyplatform/skills`.

## What you get

- **170+ MCP tools** from the hosted Alchemy MCP server (`mcp.alchemy.com`):
  EVM JSON-RPC, Token/NFT/Prices/Portfolio APIs, transaction simulation & tracing,
  and Solana (RPC + Digital Asset Standard).
- **Slash commands** for common workflows:
  `/alchemy:setup`, `/alchemy:balance`, `/alchemy:nfts`, `/alchemy:token`,
  `/alchemy:tx`, `/alchemy:portfolio`, `/alchemy:gas`, `/alchemy:solana`,
  `/alchemy:create-app`.
- **Skills** for using Alchemy in live agent work and in application code
  (`alchemy-mcp`, `alchemy-api`).

The plugin does not send transactions, swap, bridge, make payments, or sign with a
wallet, so the skills that cover those flows are not bundled.

## Cursor

`plugins/alchemy-cursor` is an MCP-only plugin for the Cursor Marketplace. It
points at the same hosted server and does not bundle skills or slash commands.
Submit that directory from this repository at
https://cursor.com/marketplace/publish.

## Gemini CLI

`gemini-extension.json` makes this repository an MCP-only Gemini CLI extension.
It points at the same hosted server and does not bundle skills or commands.
Gemini CLI reads the manifest only from the repository root, so it cannot live
under `plugins/`.

```bash
gemini extensions install https://github.com/alchemyplatform/alchemy-agent-plugins
```

Then run `/mcp auth alchemy` in Gemini CLI to sign in to Alchemy in your browser.

The [Gemini CLI extension gallery](https://geminicli.com/extensions/browse/)
crawls public repositories that have the `gemini-cli-extension` topic once a day.
The topics of this repository are set in Terraform (`OMGWINNING/terraform-github`).

## Antigravity

`plugins/alchemy-antigravity` is an MCP-only plugin for Antigravity, which
replaced Gemini CLI for free and consumer users. It points at the same hosted
server and does not bundle skills or commands.

```bash
agy plugin install https://github.com/alchemyplatform/alchemy-agent-plugins/tree/main/plugins/alchemy-antigravity
```

Then open `/plugin`, expand `alchemy` under Installed, and choose Sign in.

The Antigravity Marketplace is curated. Check the plugin with
`agy plugin validate --strict plugins/alchemy-antigravity` (0 errors, 0 warnings),
then submit it through the Antigravity Marketplace partner intake form.

## Grok Build

`plugins/alchemy-grok` is an MCP-only plugin for Grok Build. It points at the
same hosted server and does not bundle skills or commands.

The [xAI plugin marketplace](https://github.com/xai-org/plugin-marketplace) lists
it with a remote source: an entry in its `.grok-plugin/marketplace.json` with
this repository's URL, a pinned commit SHA and `"path": "plugins/alchemy-grok"`.
To ship a change to the plugin, open a PR there that bumps the `sha`.

## Repository layout

```
.claude-plugin/marketplace.json    # Claude Code marketplace entry
.cursor-plugin/marketplace.json    # Cursor marketplace entry
gemini-extension.json              # Gemini CLI extension (MCP only)
plugins/alchemy/                    # Claude Code plugin
  .claude-plugin/plugin.json        # plugin manifest
  .claude-plugin/icon.png           # plugin icon
  .mcp.json                         # remote MCP server (mcp.alchemy.com)
  commands/                         # slash commands
  skills/                           # vendored, Claude-specific Alchemy skills (generated)
plugins/alchemy-cursor/             # Cursor plugin (MCP only)
plugins/alchemy-antigravity/        # Antigravity plugin (MCP only)
plugins/alchemy-grok/               # Grok Build plugin (MCP only)
scripts/sync-skills.sh              # regenerate skills/ from the pinned alchemyplatform/skills commit
scripts/claude_overrides.py         # Claude-specific rewrite, scan and reference check
scripts/skills-source.lock          # pinned alchemyplatform/skills commit SHA
```

## Maintaining skills

The `skills/` directory is generated from
[`alchemyplatform/skills`](https://github.com/alchemyplatform/skills) (the plugin
format requires components to live inside the plugin). Do not edit it by hand.
Only `alchemy-api` and `alchemy-mcp` are vendored; `alchemy-cli` and
`agentic-gateway` are intentionally excluded.

`scripts/skills-source.lock` holds the full SHA of the pinned source commit.
Regenerate the skills from it with:

```bash
./scripts/sync-skills.sh
```

To move to the latest `main` of the skills repo, run
`./scripts/sync-skills.sh --update`. It resolves `main`, writes the new SHA to
`scripts/skills-source.lock` only after the result passes validation, and prints it.

The script clones the source, checks out the pinned SHA, copies the two skills into
a staging directory, and runs `scripts/claude_overrides.py` (Python 3 standard
library only) on that copy. The overrides are a declarative list of operations
(remove a file, section, or list item; replace text; set a frontmatter
field such as `description`), each with an exact expected match count. If upstream changes and a
count no longer matches, the script exits 1 naming the file and anchor, and you
update the override. After the operations it also:

- scans every vendored file and `plugins/alchemy/commands/` for forbidden content
  (payments, signing and broadcast methods, environment credentials such as
  `ALCHEMY_API_KEY`, the CLI skill) and
  fails on any hit that is not covered by an exact `(file, snippet, count)` allow
  entry;
- checks that every Markdown link, backtick `.md` path, and YAML `related:` entry
  resolves to a file in the vendored tree, and that every `` `name` skill ``
  handoff names a bundled skill;
- rejects any symlink (file or directory) in the skills or commands tree;
- counts the lines that match the review patterns (for example `wallet` or
  `transfer`) for a human to read; pass `--verbose` to
  `scripts/claude_overrides.py` to list every hit.

Only after all of that passes is `plugins/alchemy/skills` replaced: the current
directory is renamed to a sibling backup, the staging directory is renamed into
place, and, with `--update`, the new lock is published by renaming a temp file.
Only then is the backup deleted. If anything fails before that point, both the
previous skills directory and the previous lock content are restored. This is not
an atomic swap. The pinned SHA lives only in `scripts/skills-source.lock`: the
Claude directory refuses extensionless files, so the published skills tree
carries no marker or SHA file.
The same pinned SHA always produces byte-identical output, and running
`claude_overrides.py` on the published `plugins/alchemy/skills` tree is refused.

## Support & legal

- Documentation: https://docs.alchemy.com/docs/alchemy-mcp-server
- Support: support@alchemy.com
- Privacy Policy: https://www.alchemy.com/policies/privacy-policy
- Terms: https://www.alchemy.com/policies/terms
