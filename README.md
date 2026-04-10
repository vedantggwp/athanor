# Athanor

> The alchemist's furnace — a curated Claude Code plugin marketplace.

An **athanor** is the eternal furnace in which an alchemist performs the *Magnum Opus* — the slow transformation of base matter into something refined. This repository is its digital analogue: a catalog where tools are forged, kept burning, and offered to anyone who needs them.

---

## What's inside

A [Claude Code](https://code.claude.com/docs/en/plugins) plugin marketplace — a `.claude-plugin/marketplace.json` catalog pointing at plugins you can install with one command.

Currently serving:

| Plugin | What it does |
|--------|--------------|
| [**grimoire**](https://github.com/vedantggwp/grimoire) | Knowledge-base builder. Turns a topic into a structured wiki with sources, articles, study frontend, and MCP server. |

More plugins will join the athanor over time.

## Install

In Claude Code:

```
/plugin marketplace add vedantggwp/athanor
/plugin install grimoire@athanor
```

Once installed, skills become available under the plugin namespace:

```
/grimoire:init
/grimoire:scout
/grimoire:ingest
/grimoire:compile
/grimoire:present
/grimoire:serve
```

## Update

```
/plugin marketplace update athanor
```

## Philosophy

Each plugin in the athanor is:

- **Local-first.** Your data never leaves your machine unless you explicitly send it somewhere.
- **Plain-text native.** Markdown is the contract. No hidden state, no opaque workflows.
- **Composable.** Small skills that do one job well, built to hand off cleanly to each other.
- **Editable between steps.** Every output is a file you can inspect and change before the next step reads it.

## License

MIT — see [LICENSE](./LICENSE).
