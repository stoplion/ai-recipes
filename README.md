# ai-recipes

A cookbook of **prompts** for implementing well-known software patterns with an AI coding agent.

Each recipe is a single markdown file you can hand to Claude Code (or any agent) that describes
a pattern precisely enough for it to be implemented correctly in *your* codebase — your language,
your framework, your data model. These are not code snippets or a library. They're the
prompt-level spec that gets an agent to the right implementation instead of a plausible-looking
one.

## Principles

- **Library agnostic by default.** A recipe describes the pattern — the invariants, the failure
  modes, the decisions that have to be made — not one vendor's API. The same file should work
  whether you're in TypeScript, Swift, or Go.
- **Except when it can't be.** Some patterns are only sane on top of a real library (CRDTs, for
  one). When a recipe assumes a library, **the library goes in the filename** so it's obvious
  before you open it.
- **One pattern per file.** If two variants differ in their guarantees, they're two recipes, not
  one file with a fork in it.
- **Trade-offs stated up front.** Every recipe says what it gives you and what it costs, so you
  can tell whether it's the one you want.

## Layout

Recipes are grouped into folders by problem domain. A folder is a domain; a file is one pattern
within it.

```
local-first/
  1-user-optimistic-LWW.md
  multi-user-CRDT-yjs.md
```

## Naming

Filenames describe the pattern's shape so the right one is pickable from a directory listing:

| Part | Meaning | Example |
| --- | --- | --- |
| Scope | Who/what the pattern serves | `1-user-`, `multi-user-` |
| Pattern | The technique itself | `optimistic-LWW`, `CRDT` |
| Library | Only when the recipe depends on one | `-yjs`, `-automerge` |

Lowercase and hyphenated, except acronyms, which stay uppercase (`LWW`, `CRDT`).
A recipe with no library suffix is library agnostic — that's the default and the goal.

## Using a recipe

Point your agent at the file and give it your context:

```
Implement @local-first/1-user-optimistic-LWW.md for the notes editor in src/notes/.
```

The recipe supplies the pattern; you supply the codebase. Read it yourself first — the
trade-offs section is where you decide whether it's the pattern you actually want.

## Contributing a recipe

A good recipe answers, in roughly this order:

1. **What problem it solves** and when you'd reach for it over the neighbouring recipes.
2. **The trade-offs** — guarantees given, guarantees given up.
3. **The prompt** — the implementable spec: invariants, data shape, edge cases, ordering rules.
4. **How to verify it** — what to test, and which failure modes to deliberately provoke.
5. **What it does not cover** — the boundaries, so an agent doesn't invent past them.

Write for an agent that knows general programming but not this pattern's sharp edges. The
value is in the sharp edges.
