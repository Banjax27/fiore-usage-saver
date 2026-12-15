# Fiore Usage Saver

A lightweight Claude Code plugin that encourages focused work and deliberate use of context, tools, agents, and verification.

**It does not change Claude billing, subscription, model selection, or usage limits.** It cannot guarantee a fixed percentage of savings or lower bills.

## Features

- `/fiore-usage-saver:saver-on` applies usage-conscious habits for the current session.
- `/fiore-usage-saver:saver-off` stops applying those habits for the current session.
- An `efficient-work` skill provides reusable guidance.

## Install

In Claude Code, add this repository as a marketplace:

```text
/plugin marketplace add Banjax27/fiore-usage-saver
```

Then install:

```text
/plugin install fiore-usage-saver@fiore-usage-saver
```

## Use

```text
/fiore-usage-saver:saver-on
/fiore-usage-saver:saver-off
```

This plugin is for Claude Code, not the Claude mobile app or ordinary claude.ai chat. Installing it on one computer does not automatically install it on another.

## Safety and transparency

Saver guidance must never take priority over correctness, security, backups, data integrity, or necessary testing. It must not silently change models, permissions, settings, or other plugins. Actual usage depends on the task and configuration; no savings are guaranteed.

## License

MIT. See [LICENSE](LICENSE).
