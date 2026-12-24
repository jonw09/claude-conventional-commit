# Conventional Commit: design notes

How the plugin works and how to release it. For using it, see the [README](../README.md), and for what it reads and keeps, [PRIVACY.md](../PRIVACY.md).

## How it fits together

| File | Job |
| --- | --- |
| `skills/commit/SKILL.md` | The whole skill: the steps, the format, the lengths and the examples. |
| `.claude-plugin/plugin.json` | The listing, and the two settings under `userConfig`. Claude Code puts their values into the skill where it says `${user_config.length}` and `${user_config.co_author}`. |

There is no code. For both length and co-author, what the user asks for on a commit comes first, then the project's own instructions, then the setting.

## Releasing

Releases are made by [Release Please](https://github.com/googleapis/release-please). `main` only changes through squash-merged pull requests, and each pull request's title becomes the commit message that Release Please reads, so titles follow [Conventional Commits](https://www.conventionalcommits.org): `feat(commit): …` for something new, `fix(commit): …` for a bug fix, and `docs`, `ci`, `chore`, `test`, `refactor` and so on for the rest, each with a scope. `release-please-config.json` lists every type under `changelog-sections`, so every merged pull request appears in the changelog under its type's heading.

### One-time setup

GitHub doesn't run CI on pull requests opened by a workflow's own token, and the branch rule needs CI to pass, so Release Please uses a token of yours instead.

1. Create a fine-grained token at [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new):
   - **Token name:** `Release Please (claude-conventional-commit)`
   - **Expiration:** up to a year. Note the date, as releases stop until it's renewed.
   - **Repository access:** Only select repositories → `jonw09/claude-conventional-commit`
   - **Repository permissions:** Contents, Issues and Pull requests, each **Read and write**. Metadata turns on by itself.
2. Copy the token, then add it to this repo under Settings → Secrets and variables → Actions → **New repository secret**, named `RELEASE_PLEASE_TOKEN`.

Without the secret, Release Please still runs with the workflow's own token, but CI won't run on its pull request, so the branch rule blocks the merge. Adding the secret and pushing to the release branch again (or closing and reopening the pull request) fixes that.

### Each release

1. Merge pull requests as normal. After each merge to `main`, `.github/workflows/release.yml` opens or updates a pull request titled `chore(main): release <version>`. It sets the version in `.claude-plugin/plugin.json` and adds the changes to `CHANGELOG.md`.
2. When you're ready to release, try a commit in a throwaway repo with the plugin loaded from `main` (`claude --plugin-dir <this repo>`), then merge the release pull request once CI passes.
3. Release Please tags the merge `v<version>` and publishes a GitHub release with the same notes.
4. The listing in `jonw09/claude-plugins` points at this repo, so it picks up the release with no change there. People get it by updating the marketplace they installed from (`jonw09` or `claude-conventional-commit`) with `claude plugin marketplace update`, then running `claude plugin update conventional-commit`.

How the version moves while it's below 1.0: `feat` raises the minor version (0.1.0 → 0.2.0), any other type raises the patch (0.1.0 → 0.1.1), and a breaking change (`feat(commit)!:`) also raises the minor version. To pick a version yourself, put `Release-As: 1.0.0` on its own line in a merged pull request's description.

To word a changelog entry differently from the pull request title, add this to the pull request's description before merging, with one entry per paragraph:

```
BEGIN_COMMIT_OVERRIDE
feat(commit): the wording you want

fix(commit): another entry
END_COMMIT_OVERRIDE
```
