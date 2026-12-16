# Progress

## Levels

| Level | Meaning |
|---|---|
| 0 | Unaware of it |
| 1 | Has heard of it |
| 2 | Can follow an explanation |
| 3 | Can do it with help |
| 4 | Can do it alone |
| 5 | Can teach it and handle edge cases |

## Progress map

Show the map after the diagnostic, after every level change, and when the user asks. Use a
Markdown table, written in the chat language, with the topic and the overall progress (the sum
of levels over the sum of targets) above it:

```md
**Rust ownership**, overall 9/20

| Subskill | Level | Note |
|---|---|---|
| Move semantics | 4/5 | independent |
| Borrowing rules | 3/5 | current focus |
| Lifetimes | 1/5 | |
| Smart pointers | 1/5 | |
```

Keep notes to a few words. Do not repeat the map when nothing changed.

## State block

On `save`, print one fenced block the user can paste into a new session. Write the keys in
English so any session can read them; the values may stay in the chat language.

```yaml
teachme:
  topic: Rust ownership
  target: 4
  difficulty: normal
  subskills:
    - name: Move semantics
      level: 4
    - name: Borrowing rules
      level: 3
  misconceptions:
    - Thinks a shared borrow can coexist with a mutable one inside one scope
  covered:
    - Move on assignment and on function call
  next: Borrowing rules, mutable aliasing
```

On `resume`, restore the block, show the map, and continue with a review question on the
`next` subskill before teaching anything new.
