# Install Fiore Usage Saver

This guide is for people who are new to Claude Code plugins.

## Before you start

- Install and open **Claude Code**.
- Make sure your computer has an internet connection.
- Fiore Usage Saver is a **Claude Code plugin**. It does not run inside the Claude iPhone/Android app or ordinary claude.ai chat.

## 1. Add the marketplace

In Claude Code, enter:

```text
/plugin marketplace add Banjax27/fiore-usage-saver
```

Claude should confirm that it added the `fiore-usage-saver` marketplace.

## 2. Install the plugin

Enter:

```text
/plugin install fiore-usage-saver@fiore-usage-saver
```

If Claude asks for an installation scope, choose:

**Install for you (user scope)**

This makes the plugin available across your Claude Code projects on that computer. It does not install the plugin on your other computers or mobile devices.

Claude should report that `fiore-usage-saver` was installed and is now active.

## 3. Reload plugins if needed

If Claude does not show the plugin as active, enter:

```text
/reload-plugins
```

Then check the plugin list again.

## 4. Turn it on

Enter:

```text
/fiore-usage-saver:saver-on
```

Claude should confirm that Usage Saver is ON for the rest of the current session.

To turn it off:

```text
/fiore-usage-saver:saver-off
```

Claude should confirm that Usage Saver is OFF for the rest of the current session.

## Troubleshooting

### Git says “No ED25519 host key is known for github.com”

This is an SSH host-trust problem. Do not disable SSH host-key checking.

One alternative is to tell Git to use HTTPS for GitHub SSH-style clone addresses. In PowerShell on Windows, run:

```powershell
git config --global url."https://github.com/".insteadOf git@github.com:
```

Then test public repository access:

```powershell
git ls-remote https://github.com/Banjax27/fiore-usage-saver.git
```

A successful test prints a commit hash and a `refs/heads/main` line. Retry the plugin installation in Claude Code.

This Git setting is global for your Windows user and affects GitHub SSH-style URLs by rewriting them to HTTPS. It does not create or store a GitHub password or SSH private key.

### Git says “Permission denied (publickey)”

Claude/Git is attempting to use SSH authentication. For this public repository, HTTPS access is sufficient. Follow the HTTPS workaround above, then retry installation.

### The plugin installed, but a command is not listed

Run:

```text
/reload-plugins
```

Then try the full command name:

```text
/fiore-usage-saver:saver-on
```

### Does it stay on in every new session?

The commands are session-level. Run `/fiore-usage-saver:saver-on` in each new session when you want to use the saver. The plugin does not change your Claude settings or local project files.

## Important notes

- This plugin encourages efficient working habits; it cannot promise a fixed amount or percentage of usage savings.
- It does not change your plan, billing, usage limits, or model.
- It should not replace necessary research, safety checks, backups, or testing.
- Installing it on one computer does not automatically install it on another.

## Need help?

Open an issue in the [Fiore Usage Saver GitHub repository](https://github.com/Banjax27/fiore-usage-saver/issues) and include the exact error message. Remove any private information, tokens, or personal file paths before posting.
