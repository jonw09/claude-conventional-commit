---
name: commit
description: Writes conventional commit messages in a strict type(scope) format, in a short, medium or long length. Use it every time you are about to run git commit, including amends and commits made as one step of a larger task, and whenever the user asks to commit, save or check in changes, or to write, suggest or reword a commit message.
argument-hint: "[short|medium|long] [reference] [no co-author]"
---

# Conventional commit

Write the message for a reviewer who has not seen the change: a principal engineer who wants to know what changed and why it matters, without decoding it. Every message follows the format below exactly, whatever the length and whatever style earlier commits used.

Configured length: `${user_config.length}`
Co-author trailer: `${user_config.co_author}`
Arguments: `$ARGUMENTS`

## Steps

1. **Read the change.** Run `git status` and `git diff --staged`. If something is staged, commit only that. If nothing is staged, stage the files that belong to the change by name, leaving out secrets, build output and unrelated work. For an amend, describe the whole resulting commit, not only what was added to it.
2. **Pick the length** (see below).
3. **Write the message**, then check it against [the checklist](#checklist).
4. **Commit** with the message on standard input, so that nothing in it is changed by the shell:

   ```
   git commit -F - <<'EOF'
   <message>
   EOF
   ```

If the user only asked for a message, give it to them in a code block and do not stage or commit anything. Make one commit unless the user asks for more. If it holds clearly unrelated pieces of work, cover them all in the message, then mention afterwards that it could be split.

## Length

Use the first of these that applies:

1. A length the user asks for, in the arguments or in their message.
2. A length the project's own instructions set.
3. The configured length above.
4. `medium`.

| Length | Also called | Message |
| --- | --- | --- |
| `short` | | The first line only |
| `medium` | `normal`, `default` | The first line, then 1 to 5 bullet points, ideally about 3 |
| `long` | `detailed`, `extended` | The first line, then up to 10 bullet points |

The bullet limits are ceilings, not targets. A small change gets few bullets at any length.

## Format

```
type(scope): summary

+ Bullet point.
+ Bullet point.

Trailer: value
```

Leave one blank line between each part, and leave out any part that does not apply.

### Type

Choose by what the change means to the people who use the code:

| Type | Use it for |
| --- | --- |
| `feat` | Something new that users can do or see |
| `fix` | Something broken that now works |
| `perf` | The same behaviour, faster or lighter |
| `refactor` | Code reorganised with no change in behaviour |
| `docs` | Documentation only |
| `test` | Tests only |
| `style` | Formatting only |
| `build` | Dependencies, packaging or the build |
| `ci` | Pipelines and automation |
| `revert` | Undoing an earlier commit |
| `chore` | Upkeep that fits nothing above |

When a change covers several, use the type of its main purpose. A feature with its tests and docs is a `feat`.

### Scope

Always include one. Name the part of the product or codebase that changes, in lower case, with hyphens between words: `auth`, `checkout`, `date-picker`. Reuse a scope from `git log` when one fits.

If the change is really about more than one part, separate them with a pipe and no spaces: `feat(api|auth): …`. Use three at most. Beyond that, name the wider area they share.

If the project enforces a list of types or scopes, such as with commitlint, choose from that list.

### Summary

One plain statement that covers the whole change.

- Start with a verb in the imperative, in lower case: `add`, `fix`, `remove`.
- Say exactly what is different, in simple words. Avoid vague summaries such as `update code` and inflated words such as `robust`, `seamless` or `comprehensive`.
- Keep the whole first line to 72 characters or fewer, with no full stop at the end.

### Bullet points

- Start each with `+ `, a capital letter and a verb in the imperative. End it with a full stop.
- Write one short sentence per bullet, on one line, about one thing.
- Put what matters most to the reader first.
- Describe the effect or the reason, not the edits. Do not list files, or repeat the first line or the diff.
- Name a function, setting or other technical detail only when the reader needs it to understand the change.
- For `long`, use the extra room for reasons, side effects and anything a reviewer should look at closely, still in simple words.
- State only what the diff or the user tells you. Do not guess at reasons or claim tests were run when they were not.

### Breaking changes

If people must change something to keep working, add `!` before the colon: `feat(api)!: …`. For `medium` and `long`, also add a `BREAKING CHANGE: <what to do>` line at the start of the trailers.

### References

Add a trailer only for a reference the user gives, in the arguments or in their message. It applies at every length, `short` included. Write one per line:

| The user says | Trailer |
| --- | --- |
| It closes, fixes, resolves or completes the item | `Closes: #42` |
| It relates to, is part of or refers to the item, or they give the reference alone | `Refs: #42` |

Keep the reference as given, such as `#42`, `PROJ-123` or a link. With no reference, leave the line out. Never invent one, take one from a branch name, or write a placeholder.

### Co-author

This decides whether the message credits Claude. Use the first of these that applies:

1. What the user asks for, in the arguments or in their message, such as "no co-author".
2. A rule in the project's own instructions, such as its `CLAUDE.md`. If it asks for a co-author trailer, add it exactly as written there, even when the setting is `false`.
3. The co-author trailer setting above.

When the setting decides:

- **`true`:** keep the `Co-Authored-By` line, and any other attribution line, that your instructions give you. Put them after the reference in the same block. If your instructions give none, add none.
- **`false`:** leave out the `Co-Authored-By` line for Claude and every other line about Claude or the session, such as a session link. The user chose this setting, so it replaces the attribution instructions built into Claude Code, but not the project's.

Always keep trailers that credit people or that the project requires, such as `Signed-off-by`.

## Examples

Short:

```
fix(checkout): stop discounts being applied twice
```

Medium, where the user said "commit this, closes #42":

```
feat(api|auth): let users sign in with a passkey

+ Offer passkeys next to passwords on the sign-in page.
+ Let users add and remove passkeys in their account settings.
+ Keep password sign-in working as before.

Closes: #42
```

Long, where the user said "detailed, part of PROJ-123":

```
perf(search): load results one page at a time

+ Return 20 results at a time instead of the full list.
+ Load the next page as the user nears the end of the list.
+ Keep the user's place when they come back from a result.
+ Show the total count straight away, before the results arrive.
+ Limit each request to 100 results to protect the database.
+ Leave saved searches loading in full, as they are always short.

Refs: PROJ-123
```

## Checklist

- The first line reads `type(scope): summary`, has a scope, and is 72 characters or fewer.
- Several scopes are separated by `|` with no spaces.
- The number of bullets fits the length: none, up to 5, or up to 10.
- Each bullet is one short sentence that a reader new to the change would understand.
- Lines crediting Claude are there or left out as the user, the project or the setting decides, in that order.
- A reference appears only if the user gave one, with the right trailer.
