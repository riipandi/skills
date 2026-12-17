---
name: commit
description: "Stage and commit the current work as one Conventional Commit, written in English and never pushed unless asked. Use only when the user asks to commit (\"commit\", \"commit this\", \"commit and push\", \"what should I commit this as\"). Args: `simple` keeps it to a subject line, `message-only` writes the message without committing, `push` also pushes."
argument-hint: "[simple|message-only|push|<paths>]"
license: MIT
metadata:
  version: "0.1.0"
---

# Commit

Turn the current changes into one clean commit. Invoking this skill is the request to commit.
Nothing else is: do not commit on your own, and do not push unless `push` is given.

## Arguments

```txt
simple         Subject line only: no body, no footer except a breaking change or an issue the user gave.
message-only   Write the message and list the paths it covers. Stage nothing, commit nothing.
push           Commit, then push the current branch.
<paths>        Stage only these paths.
```

Arguments combine (`simple push src/auth.rs`). Anything else the user writes is context for the
message, such as the reason for the change or an issue number.

## Rules

The project's own instructions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) win over this
file wherever they differ. Read them first when you have not.

- **English.** The message is English whatever the chat language. Chat replies follow the
  user's language.
- **Explicit paths.** Stage named paths, never `git add -A` or `git add .`. Never stage
  secrets (`.env`, keys, credentials) or generated output the project ignores.
- **No shortcuts.** Never `--no-verify`, `git reset --hard`, `git checkout .`, `git clean -fd`,
  `git stash`, or a force push, unless the user says so in this same request.
- **No push** without the `push` argument. When it is absent, do not offer, ask, or suggest it.
  The one exception: if the project's instructions define an `Owner check` section in
  replies, a push waiting for approval belongs there.

## Workflow

1. Look: `git status --short`, `git branch --show-current`, `git diff`, `git diff --staged`,
   and `git log -n 15 --format=%s` for the project's own types and scopes. With nothing to
   commit, say so and stop. Never make an empty commit.
2. Branch. If the project says work never starts on the default branch and you are on it,
   create a branch named after the commit type (`feat/…`, `fix/…`, `docs/…`) before you stage.
3. Scope the commit. Use the paths the user gave. Otherwise, if something is already staged,
   that is the scope. Otherwise take the paths this session's work touched. If the rest of
   the diff is unrelated, leave it unstaged and list it in the report. One commit per
   invocation.
4. Docs ride along. If the change alters what a doc or the changelog claims, that file is part
   of the same commit. If it is stale and you did not touch it, say so in the report.
5. Write the message, following `references/message.md`. With `simple`, write the subject line
   only.
6. With `message-only`, print the message in a code block and the paths on the lines under it.
   Stop here.
7. Otherwise stage the paths, commit, and re-run `git status`: a hook may have rewritten
   files or the hash. If a hook rejects the commit, report its exact output and stop. Do not
   bypass it and do not retry with different flags.
8. With `push`, run `git push` on the current branch, with `-u origin <branch>` when it has
   no upstream. Do not push a branch the project's instructions forbid, and never force.
   Report a failed push with its exact error.

## Report

Reply in the user's language, in two lines at most: the short hash with the subject, then
anything left unstaged or any stale doc. Nothing else, no summary of the diff.
