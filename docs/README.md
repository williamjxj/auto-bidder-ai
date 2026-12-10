# Documentation Index

Agentic Proposal Engine documentation.

**Last Updated**: December 2026

---

## Structure

### Project Overview & Media
- [README (English)](../README.md) — Product overview, screenshots, and all explainer video cuts
- [README (中文)](../README.zh.md) — 中文产品概览、界面截图与中文解说视频

### Architecture & Setup
- [diagrams/architecture-diagram.md](diagrams/architecture-diagram.md) — System overview
- [diagrams/workflow-diagram.md](diagrams/workflow-diagram.md) — Projects + proposal workflow
- [diagrams/auth-flow-diagram.md](diagrams/auth-flow-diagram.md) — Authentication sequence
- [diagrams/quickstart-flow-diagram.md](diagrams/quickstart-flow-diagram.md) — Setup flow
- [database-schema-reference.md](database-schema-reference.md) — PostgreSQL schema
- [setup.md](setup.md) — Quick start, auth, ChromaDB, and Railway deployment

### Platform Features
- [projects.md](projects.md) — Projects loading/discovery, ETL, multi-source, HF integration
- [proposals.md](proposals.md) — Proposal workflow & generation
- [knowledge-base.md](knowledge-base.md) — Knowledge base management
- [dashboard.md](dashboard.md) — Dashboard features
- [analytics.md](analytics.md) — Analytics
- [configuration.md](configuration.md) — Keywords, strategies, and settings
- [email-system.md](email-system.md) — Email config
- [chatbot.md](chatbot.md) — AI assistant chat widget

### Operations & Reference
- [makefile-commands.md](makefile-commands.md) — Full Makefile command reference
- [resources.md](resources.md) — Runtime requirements, dependencies, and environment setup
- [user-guides.md](user-guides.md) — End-user guide
- [diagrams/](diagrams/) — Workflow, auth, and architecture diagrams
- [autonomous-automation-strategy.md](autonomous-automation-strategy.md) — Autonomous bidding roadmap

### Dashboard Page Coverage

| UI Page | Primary Doc |
|---|---|
| `/dashboard` | [dashboard.md](dashboard.md) |
| `/projects` | [projects.md](projects.md) |
| `/proposals` and `/proposals/new` | [proposals.md](proposals.md) |
| `/knowledge-base` | [knowledge-base.md](knowledge-base.md) |
| `/analytics` | [analytics.md](analytics.md) |
| `/keywords` | [configuration.md](configuration.md) |
| `/strategies` | [configuration.md](configuration.md) |
| `/settings` | [configuration.md](configuration.md) |

---

## Quick Navigation

**New developers:** [setup.md](setup.md) → [architecture-diagram.md](diagrams/architecture-diagram.md) → [database-schema-reference.md](database-schema-reference.md)

**Deployment:** [setup.md](setup.md#railway-deployment)
