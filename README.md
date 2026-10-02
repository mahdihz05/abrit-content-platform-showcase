# Abrit Content Platform

A private content-operations product for planning, AI-assisted drafting, human review, and multi-channel publishing.

This repository is a portfolio case study, not the application source or a runnable demo. The workflow and technical profile below summarize the product descriptions already published here; they are not an independent verification of the private implementation.

![Illustrative content operations workflow](assets/product-workflow-hero.png)

*Illustrative workflow image, not a production screenshot.*

## Workflow and approval boundary

Content teams need to carry a brief, brand context, assets, and approval decisions across planning and publishing. The documented workflow keeps that work within a workspace:

1. Capture the brief, audience, channel context, and objective.
2. Explore ideas in a hierarchical Brainstorm graph and curate them in a persistent workspace Idea Library with duplicate awareness.
3. Review an AI-assisted editorial plan across a four-week horizon. Organize master ideas with independent channel variants, briefs, content, and publishing states.
4. Use AI-assisted writing and image workflows to prepare drafts and assets, then review, edit, and organize them.
5. Prepare channel-specific output, schedule delivery, and track publishing history and operational reporting.

Editorial planning and the real publish queue are separate. Exploring ideas or scheduling an editorial plan does **not** automatically generate content or create publishing jobs. Human review remains part of the workflow; AI assistance is not publishing approval. Desktop calendar and mobile agenda views include production-readiness warnings.

## Architecture boundaries

The public description separates these responsibilities at a conceptual level; it does not expose internal service topology or API contracts.

| Boundary | Documented responsibility |
| --- | --- |
| Workspace and access | Isolated workspaces, teams, content libraries, and role-aware access patterns |
| Client and API | React/TypeScript interface with API-backed workflows; Persian-first, right-to-left UX |
| Planning and production | Idea exploration and editorial planning kept separate from content generation and the publish queue |
| AI integration | OpenAI text/image workflows and controlled cost tracking, alongside human review |
| Channel delivery | Connection and publishing abstractions, channel-specific output, scheduling, and publishing lifecycle tracking |
| Persistence and operations | Data storage, migrations, administration, publishing history, and reporting |

## Documented stack and automation

| Area | Technologies described in the public showcase |
| --- | --- |
| Backend | Python, Django, Django REST Framework |
| Frontend | React, TypeScript, Vite |
| Data | PostgreSQL for production; SQLite for local development |
| AI | OpenAI API for text and image workflows |
| Delivery | Nginx, Gunicorn, systemd; GitHub-based versioning and CI |

The published engineering profile describes automated quality checks, backend testing, frontend type checks, database migrations, and semantic-versioned releases. Channel integration supports publishing automation, while editorial planning remains outside the publish queue. This repository does not contain those application checks, publishing integrations, or deployment configuration.

The earlier public narrative describes the planning features as `v2.4.0` and `v2.4.1` as a production-packaging patch with no change to that scope. These are documented version references, not a claim about the current private release or a verified deployment.

## Evidence and limitations

- Public evidence consists of this README and one illustrative workflow image. It supports a product narrative, not code-level assessment.
- No application tests, builds, live publishing, or deployments are demonstrated or independently verified here. There are no public performance, reliability, or test-coverage results in this showcase.
- Source code, internal API contracts, client/workspace/user data, credentials, runtime configuration, production URLs, and deployment scripts remain private.
- AI-assisted development tools were used for prototyping, implementation support, review, and documentation. Product decisions, review, ownership, and accountability remain human-led.

The product is not distributed as open-source software. Private demonstrations or technical discussions can be arranged on request.

---

Copyright © 2026 Abrit. All rights reserved.
