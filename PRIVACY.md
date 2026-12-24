# Privacy

Conventional Commit is a Claude Code plugin that tells Claude how to write commit messages. This page sets out everything it reads, sends, keeps and changes.

## In short

- It contains **no code**: only written instructions and two settings.
- It makes **no network requests** and collects **nothing**.
- It reads **no credentials**.

## What Claude reads when it uses the skill

To describe a change, Claude looks at your repository's status, its changes and, when it helps, recent commit messages. It does this with Claude Code's own tools, under your own permission settings, and what it reads becomes part of your conversation with Claude like anything else it reads.

## What it keeps

Your choices of message length and co-author trailer, in Claude Code's own settings on your machine.

## What it changes

When you ask for a commit, Claude stages files if none are staged, and creates the commit. The plugin never asks Claude to push.

## Turning it off

Uninstall the plugin: `claude plugin uninstall conventional-commit`.

## Questions

Open an issue at [github.com/jonw09/claude-conventional-commit/issues](https://github.com/jonw09/claude-conventional-commit/issues).
