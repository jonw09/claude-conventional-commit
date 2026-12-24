<div align="center">

![Conventional Commit icon](docs/images/icon.svg)

# Conventional Commit

Clear, consistent commit messages from Claude Code, in the length you choose.

</div>

Whenever Claude commits your changes, it writes the message in the same strict format, in plain words, for the person who has to review it:

```
feat(api|auth): let users sign in with a passkey

+ Offer passkeys next to passwords on the sign-in page.
+ Let users add and remove passkeys in their account settings.
+ Keep password sign-in working as before.

Closes: #42
```

## Lengths

| Length | Also called | What you get |
| --- | --- | --- |
| **Short** | | One line |
| **Medium** (default) | normal | One line, then up to 5 bullet points, ideally about 3 |
| **Long** | detailed | One line, then up to 10 bullet points |

The same change in each of the other two lengths:

**Short**

```
feat(api|auth): let users sign in with a passkey
```

**Long**

```
feat(api|auth): let users sign in with a passkey

+ Offer passkeys next to passwords on the sign-in page.
+ Let users add and remove passkeys in their account settings.
+ Keep password sign-in working as before.
+ Ask for a password or an existing passkey before adding a new one.
+ Stop users removing their only way to sign in.
+ Email the user whenever a passkey is added or removed.
```

## Install

You need Claude Code 2.1.271 or newer. There are two ways to install it. Pick one only: installing both gives you the skill twice.

### Option 1: through my plugin marketplace (recommended)

Adds [jonw09/claude-plugins](https://github.com/jonw09/claude-plugins), then installs Conventional Commit from it. My other plugins then show up in your plugin browser, ready to install if you want them. Nothing else is installed.

**In Claude Code** (at the prompt of a terminal session), run these one at a time:

```
/plugin marketplace add jonw09/claude-plugins
/plugin install conventional-commit@jonw09
```

**From a shell:**

```
claude plugin install conventional-commit --marketplace jonw09/claude-plugins
```

**In the desktop app:** click **+** next to the prompt box, choose **Plugins**, then **Add marketplace** and enter `jonw09/claude-plugins`, then **Add plugin**.

### Option 2: on its own

Installs Conventional Commit straight from this repo, for when it's the only plugin of mine you want.

**In Claude Code:**

```
/plugin marketplace add jonw09/claude-conventional-commit
/plugin install conventional-commit@claude-conventional-commit
```

**From a shell:**

```
claude plugin install conventional-commit --marketplace jonw09/claude-conventional-commit
```

**In the desktop app:** as above, but enter `jonw09/claude-conventional-commit` as the marketplace.

## Use

Ask Claude to commit, as you normally would:

> commit this, closes #42

Or run the skill yourself, with a length, a reference, both or neither:

| Command | What it does |
| --- | --- |
| `/conventional-commit:commit` | Commit in your usual length |
| `/conventional-commit:commit short` | Commit with one line |
| `/conventional-commit:commit detailed closes #42` | Commit with a long message that closes issue 42 |
| `/conventional-commit:commit no co-author` | Commit without crediting Claude |

Claude commits what you've staged. If nothing is staged, it stages the files that belong to the change. To see a message without committing, ask for the message only.

## Settings

There's nothing to set up: the defaults suit most people. To change one, use `/config` inside Claude Code.

| Setting | Default | What it does |
| --- | --- | --- |
| **Message length** (`length`) | `medium` | Your usual length: `short`, `medium` or `long` |
| **Co-author trailer** (`co_author`) | on | Keep the `Co-Authored-By` line that credits Claude. Off leaves it out, along with any other line Claude Code adds about itself, such as a session link |

You can also set them when you install from a shell:

```
claude plugin install conventional-commit --marketplace jonw09/claude-plugins --config length=short --config co_author=false
```

What you ask for when you commit always wins. To choose for a whole project, say so in its `CLAUDE.md`, for example `Use short commit messages with no co-author trailer.`

## The format

**First line:** `type(scope): summary`, in 72 characters or fewer.

- **Type** is one of `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `style`, `build`, `ci`, `revert` or `chore`.
- **Scope** is always there and names what changed. Several are separated by a pipe: `feat(api|auth)`.
- **Summary** says what the change does, in simple words.
- A breaking change has `!` before the colon. Medium and long messages also say what to do about it.

**Bullet points:** one short sentence each, starting with `+`, about the effect of the change rather than the code edits.

**References:** added only when you give one.

| You say | Claude adds |
| --- | --- |
| "closes #42", "fixes #42" | `Closes: #42` |
| "part of PROJ-123", or just "PROJ-123" | `Refs: PROJ-123` |
| Nothing | Nothing |

## Good to know

- **Checks on scopes.** Some commit checkers, such as commitlint with a fixed list of scopes, don't accept a pipe. If your project has such a list, Claude picks from it.
- **Trailers show at every length.** A short message still has its reference and co-author lines underneath. For a single line, turn the co-author trailer off and give no reference.
- **It's guidance, not a gate.** The skill tells Claude how to write messages. It doesn't check or block commits you make yourself.

## Privacy

Conventional Commit is a set of written instructions for Claude. It contains no code, makes no network requests and collects nothing. [PRIVACY.md](PRIVACY.md) has the details.

## Update or remove

From a shell (restart Claude Code after an update). Update the marketplace you installed from: `jonw09` for option 1, `claude-conventional-commit` for option 2.

```
claude plugin marketplace update jonw09
claude plugin update conventional-commit
claude plugin disable conventional-commit
claude plugin uninstall conventional-commit
```

## Licence

[MIT](LICENSE) © 2026 jonw09
