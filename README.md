# AltDoug's plugins for Claude Code and Codex

One marketplace for the plugins by [AltDoug](https://github.com/AltDoug).

| Plugin | What it does |
| --- | --- |
| **[Found Issues](https://github.com/AltDoug/found-issues)** | Writes down the bugs that your coding agent notices but doesn't fix, brings them back in later sessions, and fixes them with a second agent that checks the work. Free and open source, for Claude Code, Codex and Antigravity. |

## Install

**Claude Code**, then start a new session:

```
/plugin marketplace add AltDoug/claude-plugins
/plugin install found-issues@altdoug-plugins
```

**Codex**, then start a new session and approve the hooks with `/hooks`:

```bash
codex plugin marketplace add AltDoug/claude-plugins
codex plugin add found-issues@altdoug-plugins
```

For Antigravity see [Found Issues](https://github.com/AltDoug/found-issues#install).

The marketplace is added as `AltDoug/claude-plugins`, the address on GitHub. Afterwards its name is
`altdoug-plugins`, for example in `/plugin marketplace update altdoug-plugins`.

## How it is made

This repository holds only the two catalogs, `.claude-plugin/marketplace.json` for Claude Code and
`.agents/plugins/marketplace.json` for Codex. Each plugin lives in its own repository and has its own
releases. Found Issues is installed from the branch `plugin` there, which every release fills,
so nothing has to change here for a new version. [Contribute](CONTRIBUTING.md)

MIT, see [LICENSE](LICENSE). Each plugin has a license of its own.
