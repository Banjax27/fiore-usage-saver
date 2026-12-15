# Fiore Usage Saver

A lightweight Claude Code plugin that encourages focused work and deliberate use of context, tools, agents, and verification.

**It does not change Claude billing, subscription, model selection, or usage limits.** It cannot guarantee a fixed percentage of savings or lower bills.

## What it does

- `/fiore-usage-saver:saver-on` applies usage-conscious habits for the current Claude Code session.
- `/fiore-usage-saver:saver-off` stops applying those habits for the current session.
- The `efficient-work` skill provides reusable guidance.

The saver aims to keep work focused, avoid unnecessary broad scans and subagents, make the smallest complete change, and use focused checks. Correctness, safety, and necessary testing always come first.

## Install (quick start)

You need **Claude Code** and an internet connection. This plugin is for Claude Code, not the Claude mobile app or ordinary claude.ai chat.

1. Open Claude Code.
2. Add the Fiore Usage Saver marketplace:

   ```text
   /plugin marketplace add Banjax27/fiore-usage-saver
   ```

3. Install the plugin:

   ```text
   /plugin install fiore-usage-saver@fiore-usage-saver
   ```

4. If Claude asks where to install it, choose **Install for you (user scope)** to make it available across your Claude Code projects on that computer.
5. If needed, reload plugins:

   ```text
   /reload-plugins
   ```

For a step-by-step guide and troubleshooting, see [INSTALLATION.md](INSTALLATION.md).

## Use

Turn the saver on for the current session:

```text
/fiore-usage-saver:saver-on
```

Turn it off for the current session:

```text
/fiore-usage-saver:saver-off
```

The commands confirm whether the mode is on or off. The setting is session-level; it does not automatically enable itself in every new session. Installing it on one computer does not automatically install it on another.

## Safety and transparency

Saver guidance must never take priority over correctness, security, backups, data integrity, or necessary testing. It does not silently change models, permissions, settings, files, hooks, or other plugins. Actual usage depends on the task and configuration; no savings are guaranteed.

## License

MIT. See [LICENSE](LICENSE).
