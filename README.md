# MarkHQ Assistant

**Production Discord operations system for structured tasks, private workspaces, onboarding, requests, documentation, reminders, and runtime health.**

MarkHQ Assistant turns Discord into a persistent operating environment instead of a loose collection of channels and commands.

> **Status:** Live production deployment  
> **Hosting:** Railway  
> **Data model:** Persistent SQLite with automated backups  
> **Source availability:** Private  
> **Public repository purpose:** Product documentation, screenshots, architecture, and production-validation proof

[View the full case study](https://markbadong.com/projects/markhq)

---

## What MarkHQ manages

- Structured task capture with workspace and project context
- Priority, due date, next action, and task-thread records
- Active, blocked, review, completed, and archived work
- Task timers and tracked sessions
- Archive-first lifecycle with reopen controls
- Private workspace requests and administrator approvals
- Guided onboarding and workspace setup
- Request-center workflows for support, bugs, access, collaboration, and ApplyLang setup
- Recurring work and reminders
- System-managed handbooks and reference posts
- Persistent SQLite records
- Automated backup and recovery safeguards
- Runtime, database, permission, endpoint, and deployment health checks
- Railway production hosting and readiness validation

---

## Product preview

### Guided onboarding
![MarkHQ guided onboarding](screenshots/guided-onboarding.webp)

### Structured task capture
![MarkHQ task capture](screenshots/task-capture.webp)

### Active task workflow
![MarkHQ active task](screenshots/active-task.webp)

### Request center
![MarkHQ request center](screenshots/request-center.webp)

### Safe workspace rename
![MarkHQ workspace rename](screenshots/workspace-rename.webp)

### Production health and deployment preflight
![MarkHQ health and preflight](screenshots/health-preflight.webp)

### Railway production deployment
![MarkHQ Railway production](screenshots/railway-production.webp)

### Workspace handbook
![MarkHQ workspace handbook](screenshots/workspace-handbook.webp)

More proof images are available in the [`screenshots`](screenshots) directory.

---

## Core operating model

### Capture quickly, manage deliberately

Tasks are saved with workspace, project, priority, due date, and next-action context. Each task receives a persistent record and direct navigation to its project pipeline.

### Archive before permanent deletion

Completed work remains recoverable and auditable. Reopen is part of the normal lifecycle; destructive actions remain separate and deliberate.

### Private workspaces require approval

Community access can remain open while private workspaces are provisioned through a visible request and administrator-approval flow.

### System guides stay separate from personal notes

Bot-managed handbooks and reference posts can refresh as the system changes without rewriting the user's own planning, meeting, decision, or historical notes.

### Operational health must be visible

Health and preflight commands surface Discord connectivity, runtime, memory, database integrity, permissions, backups, hosting mode, readiness, and public health endpoints.

---

## Architecture overview

MarkHQ combines:

- a Node.js and Discord application layer;
- slash commands, buttons, modals, channels, forum posts, and private tickets;
- persistent SQLite records;
- schedulers for recurring work and reminders;
- automated backups and recovery checks;
- a public health and readiness layer;
- continuous Railway hosting.

The complete production source and infrastructure configuration are private. This repository intentionally contains safe public proof only.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Production validation

Release and maintenance work is validated across:

- task lifecycle workflows;
- workspace and project association;
- timers and session records;
- archive and reopen behavior;
- workspace rename with preserved task history;
- onboarding and private-workspace provisioning;
- request-center permissions;
- system-managed documentation refreshes;
- persistent SQLite data;
- automated backups;
- repository safety checks;
- smoke tests;
- lint and production builds;
- Railway readiness and health endpoints.

See [`docs/PRODUCTION-VALIDATION.md`](docs/PRODUCTION-VALIDATION.md).

---

## Privacy and public/private boundary

This repository does **not** contain:

- Discord bot tokens;
- `.env` files;
- production databases;
- backup archives;
- client or member records;
- private workspace content;
- logs;
- Railway variables;
- internal recovery credentials;
- complete application source.

See [`docs/PRIVACY-AND-DATA.md`](docs/PRIVACY-AND-DATA.md).

---

## Deployment status

MarkHQ is continuously hosted on Railway and treated as a stable production baseline. Public documentation describes the validated operating model without publishing private runtime configuration.

This repository is not required to deploy or operate the production bot.

See [`docs/DEPLOYMENT-BOUNDARY.md`](docs/DEPLOYMENT-BOUNDARY.md).

---

## Creator and product ownership

Created and product-directed by **Mark Anton Badong**.

Mark's ownership includes:

- product vision;
- workspace architecture;
- task and request lifecycles;
- permission-sensitive workflows;
- onboarding structure;
- documentation rules;
- testing scenarios;
- release validation;
- Railway deployment direction;
- final product decisions.

Development used an AI-assisted workflow. Product vision, architecture decisions, workflow design, QA direction, deployment validation, documentation, and final release decisions remained under Mark's ownership.

- Portfolio: [markbadong.com](https://markbadong.com)
- Case study: [markbadong.com/projects/markhq](https://markbadong.com/projects/markhq)
- GitHub: [markanton13](https://github.com/markanton13)
- Discord: `@markanton13`

---

## Security

Do not submit tokens, credentials, private channel content, database files, backups, or production logs through public issues.

See [`SECURITY.md`](SECURITY.md).

---

## License

The application source and production system are proprietary. Public documentation and screenshots are provided for portfolio evaluation only. See [`LICENSE.md`](LICENSE.md).
