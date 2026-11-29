# Engineering notes

The maintainer's working notes: what must not break, what has gone wrong before, and what to check before a release. Newcomers should start with the [documentation index](../README.md).

## Read in this order

1. **[OPERATING-MANUAL.md](OPERATING-MANUAL.md)** — start here. The single doc that orients you.
2. **[bugs-fixed.md](bugs-fixed.md)** — recurring failure patterns. Read before touching sync, navigation, or storage.
3. **[qa-checklist.md](qa-checklist.md)** — gates to run before any PR.
4. **[backlog.md](backlog.md)** — known issues and deferred improvements.

## Where other docs live (don't duplicate here)

| Topic                             | Location                         |
| --------------------------------- | -------------------------------- |
| Product vision, UX rules          | `docs/engineering/product.md`    |
| Stack, data model, components     | `docs/engineering/tech-stack.md` |
| Branch / PR convention, workflow  | `docs/engineering/workflow.md`   |
| Concrete UI anti-patterns to grep | `docs/design-anti-patterns.md`   |
| User-facing docs                  | `docs/USER_GUIDE.md`             |
| Release history                   | `CHANGELOG.md`                   |

## Maintenance rules

- Keep every file in this folder under ~80 lines. Split, don't sprawl.
- When you fix a recurring class of bug, add one bullet to `bugs-fixed.md` with a `Why:` line — not a postmortem.
- When you finish a session that taught you something durable, update the relevant file. Stale docs are worse than no docs.
- If a file hasn't been touched in 6 months and nothing references it, delete it.
