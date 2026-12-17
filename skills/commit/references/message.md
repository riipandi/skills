# Writing the message

Format: `type(scope): subject`, with an optional body and footer. It follows
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Type

Use the types the project's instructions list. Without a list, use these:

| Type | When |
|---|---|
| `feat` | A new capability |
| `fix` | A bug corrected |
| `docs` | Documentation only |
| `refactor` | Restructure with no behavior change |
| `test` | Tests only |
| `chore` | Dependencies, config, tooling |
| `ci` | CI pipeline |

Add `perf`, `build`, `style`, or `revert` only when `git log` shows the project already uses
them. When a change fits two types, pick the one that names why the commit exists: a bug fix
that needed a refactor is `fix`.

## Scope

Optional. Take it from the project's convention and from `git log`: a crate without its
prefix, a package, a top-level area. Keep the spelling the log uses. Leave it out when the
change is global or the log shows no pattern.

## Subject

- Imperative, lowercase after the colon, no period.
- Aim for 50 characters, never more than 72.
- Say what the commit does in the words a teammate would search for. `fix bug` and `updates`
  say nothing.
- Name things by what they do, never by the plan, roadmap entry, or ticket that asked for
  them. A ticket goes in the footer.
- No em dash or en dash. Write a colon or a comma instead.

## Body

With the `simple` argument there is no body and no story, only the subject. A footer stays
only for a breaking change or an issue number the user gave.

Otherwise leave it out unless the why is not visible from the diff. The diff already shows what changed.
When you write one:

- Separate it from the subject with a blank line and wrap at 100 characters.
- Start from the problem that existed before, then why this approach, then any alternative you
  rejected that a reader would otherwise suggest.
- Plain sentences. No bullet list of changed files.

## Footer

- `Closes #123`, `Fixes #123`, or `Refs #123` when the user gave an issue.
- A breaking change gets `!` after the type or scope and a `BREAKING CHANGE: <what breaks and
  what to do>` line.
- Then the attribution trailer the environment asks for, naming the model that made the
  commit. If it asks for none, add none.

## Examples

```txt
fix(auth): stop the refresh loop when a session expires
```

```txt
fix(api): include the last item on every page

The offset used `>` where it needed `>=`, so each page dropped its final row without an error.

Fixes #201
```

```txt
refactor(core): move identifier quoting into one function
```

```txt
feat(cli)!: drop the --legacy flag

Scripts that pass it now fail instead of silently using the old layout.

BREAKING CHANGE: remove --legacy from every invocation; the default layout is the only one.
```
