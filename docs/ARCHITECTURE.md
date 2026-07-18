# Architecture Overview

MarkHQ Assistant is a production Discord operations system designed around persistent records, visible permissions, recoverable work, and documentation-first operation.

## Main layers

- **Discord interface:** slash commands, buttons, modals, channels, forum-style project pipelines, private request tickets, and system-managed reference posts.
- **Application service:** task lifecycles, workspaces, timers, onboarding, requests, recurring work, reminders, documentation, and diagnostics.
- **Persistent data:** SQLite records maintained across restarts and deployments.
- **Reliability:** automated backups, recovery checks, public health endpoints, and readiness validation.
- **Hosting:** continuous Railway deployment with persistent storage and startup logs.

## Operating rules

1. Private workspaces require explicit approval.
2. Archive is preferred over destructive deletion.
3. Personal notes remain separate from system-managed guides.
4. Configuration changes preserve existing records.
5. Runtime and deployment health remain visible.
6. Production changes require safety, smoke, lint, build, and live-workflow validation.

## Public/private boundary

The complete source, deployment configuration, credentials, database, backups, logs, and private workspace data are intentionally excluded from the public repository.
