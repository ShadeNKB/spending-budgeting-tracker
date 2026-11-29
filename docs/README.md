# Documentation

| Guides                                  | For                                                       |
| --------------------------------------- | --------------------------------------------------------- |
| [User guide](USER_GUIDE.md)             | Everything the app does, screen by screen                 |
| [FAQ and troubleshooting](FAQ.md)       | Quick answers, and what each message means                |
| [Run your own SpendTrack](SELF_HOST.md) | Deploy it, and set up sync from an empty Supabase project |
| [Cross-device sync](SYNC.md)            | Pairing devices, how merging works, what is guaranteed    |

| How it works                                          | For                                                   |
| ----------------------------------------------------- | ----------------------------------------------------- |
| [Architecture](ARCHITECTURE.md)                       | The tour: layers, the document, sync, trade-offs      |
| [Tech stack](engineering/tech-stack.md)               | The reference: where things live, scripts, data model |
| [Private sync design](brain/overhaul/PRIVATE-SYNC.md) | Threat model, key derivation, formats, failure cases  |
| [The relay's SQL](../supabase/README.md)              | Migrations 001 to 006, checks, known limits           |

| Product and design                                                           | For                                                   |
| ---------------------------------------------------------------------------- | ----------------------------------------------------- |
| [Product](engineering/product.md)                                            | Who it is for, the main flows, rules that do not bend |
| [Design brief](design-brief.md) and [anti-patterns](design-anti-patterns.md) | The look, and what the design review rejects          |

| Maintaining                                                                 | For                                                                                       |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| [Workflow](engineering/workflow.md)                                         | Branches, reviews, releases, rollback                                                     |
| [Operating manual](brain/OPERATING-MANUAL.md)                               | What must not break, and how to test and deploy                                           |
| [Bugs fixed](brain/bugs-fixed.md) and [QA checklist](brain/qa-checklist.md) | Past failure patterns, and the checks they led to                                         |
| [Sync runbook](brain/sync-runbook.md)                                       | Upgrading an existing relay, gate by gate                                                 |
| [The 2026 overhaul](brain/overhaul/PLAN.md)                                 | Audit [findings](brain/overhaul/FINDINGS.md), plan and [ledger](brain/overhaul/LEDGER.md) |

Project-wide: [Contributing](../CONTRIBUTING.md) · [Roadmap](../ROADMAP.md) · [Security](../SECURITY.md) · [Changelog](../CHANGELOG.md)
