# Deployment Boundary

MarkHQ Assistant is hosted continuously on Railway and treated as the stable production baseline.

## Public repository

Contains product documentation, screenshots, architecture, privacy boundaries, and production-validation proof.

## Private production system

Contains the complete application source, Railway configuration, environment variables, Discord credentials, production database, backups, private logs, workspace records, and sensitive recovery procedures.

## Safe change policy

Production changes remain private until they pass repository safety, smoke, lint, build, database, backup, Discord workflow, readiness, and health checks.

The public documentation repository must never be configured as the Railway production source.
