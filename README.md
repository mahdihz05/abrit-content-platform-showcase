# Abrit Content Platform

> A confidential, private-first platform for AI-assisted content operations.

![Illustrative content operations workflow](assets/product-workflow-hero.png)

Abrit Content Platform helps teams move from an initial content brief to coordinated, publish-ready output. It brings content planning, AI-assisted drafting, media generation, workspace collaboration, and multi-channel publishing into a single product workflow.

**Current showcase release:** `v2.4.1`

This repository is a public portfolio showcase—not the product source code. The production implementation, infrastructure, client data, operational configuration, credentials, and deployment details are intentionally private.

## The problem

Content teams often work across disconnected briefs, documents, design assets, chat threads, publishing tools, and spreadsheets. That fragmentation makes it difficult to preserve brand context, coordinate approvals, understand what has been published, or measure operational work consistently.

Abrit Content Platform is designed as a single operating layer for that workflow: teams can shape content, keep it connected to a workspace, prepare it for the relevant channel, and retain the operational history around it.

## Product focus

- Create and refine platform-aware written content with AI assistance.
- Organize work across isolated workspaces, teams, and content libraries.
- Prepare assets and publish through connected communication and publishing channels.
- Maintain a clear workflow for drafts, approvals, scheduling, history, and reporting.
- Support a Persian-first, right-to-left user experience while keeping the product architecture extensible.

## v2.4.0 product evolution

The latest private product release expands the planning workflow before content production:

- A hierarchical, interactive Brainstorm graph with branch exploration and movable idea cards
- A persistent workspace-level Idea Library with duplicate awareness and curated idea sets
- Human-reviewed smart editorial planning across a four-week horizon
- Master ideas with independent channel variants, briefs, content, and publishing states
- A deliberate boundary between editorial planning and the real publish queue
- Desktop calendar and mobile agenda experiences with production-readiness warnings

The workflow keeps AI assistance explicit and reviewable: ideas can be explored and scheduled without automatically generating content or creating publishing jobs.

`v2.4.1` is the corresponding production-packaging patch release; it does not change the product scope described above.

## Product workflow

1. **Plan** — capture the brief, channel context, audience, and content objective.
2. **Create** — use structured AI-assisted writing and media workflows to prepare drafts and supporting assets.
3. **Refine** — review, edit, classify, and organize work inside the correct workspace.
4. **Publish** — prepare channel-specific output, schedule delivery, and track the publishing lifecycle.
5. **Learn** — use reporting and historical context to support the next content decision.

The platform is intentionally designed around operational continuity rather than a one-off text-generation screen.

## Technical profile

The private implementation is a full-stack web application built around:

| Area | Technologies |
| --- | --- |
| Backend | Python, Django, Django REST Framework |
| Frontend | React, TypeScript, Vite |
| Data | PostgreSQL in production, SQLite for local development |
| AI | OpenAI API integrations for text and image workflows |
| Delivery | Nginx, Gunicorn, systemd, GitHub-based versioning and CI |

## Engineering scope

The project spans the product concerns expected of a production content platform:

- Multi-tenant workspace boundaries and role-aware access patterns
- API-backed frontend experience with typed client-side workflows
- AI integration designed for content generation, image generation, and controlled cost tracking
- Channel connection and publishing abstractions for external platforms
- Persistence, migrations, administrative operations, and deployment-oriented configuration
- Testable backend modules, frontend type checks, CI, semantic versioning, and release hygiene

This public profile intentionally describes responsibilities and system qualities, rather than exposing client-specific business rules or implementation details.

## Engineering approach

The project is maintained as a versioned product with automated quality checks, focused changes, database migrations alongside model updates, and release-oriented Git workflows. Production credentials and third-party channel access are supplied only through secure runtime configuration—not source control.

```mermaid
flowchart LR
  A[Brief and context] --> B[AI-assisted creation]
  B --> C[Review and workspace workflow]
  C --> D[Scheduling and channel delivery]
  D --> E[History and operational reporting]
```

## Portfolio notes

- **Private-first by design:** the project can be demonstrated without transferring ownership of the underlying product implementation.
- **Product-minded engineering:** the work connects interface, API, operations, and deployment concerns instead of treating them as isolated deliverables.
- **Practical AI usage:** AI is used as part of an auditable content workflow, alongside human review and publishing controls.
- **Release discipline:** the engineering workflow uses semantic versioning, automated checks, focused changes, and documented deployment practices.

## Confidentiality boundary

This showcase deliberately excludes:

- Source code and internal API contracts
- Client, workspace, and user data
- Production URLs, server details, and deployment scripts
- Credentials, tokens, and environment configuration
- Screenshots or materials that could reveal private operational information

The repository is shared to demonstrate product direction and engineering scope without exposing a client-owned implementation.

## Why there is no source code here

Publishing a small fragment of application code would provide limited portfolio value while creating unnecessary ambiguity around intellectual property, security, and maintenance responsibility. The stronger public artifact is a clear product narrative, a transparent technical profile, and carefully selected non-operational visuals. Code-level discussion and demonstrations can be arranged privately where appropriate.

## AI-assisted development

The development workflow has used AI-assisted tools—including Replit, Claude, Codex, and other agents—for prototyping, implementation support, review, and documentation. These tools are collaborators in the workflow, not listed as product developers; product decisions, review, ownership, and accountability remain human-led.

## Availability

The product is not distributed as open-source software. Private demonstrations or technical discussions can be arranged on request.

---

Copyright © 2026 Abrit. All rights reserved.
