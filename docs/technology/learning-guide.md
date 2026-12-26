# Technology learning guide

Use this page as the concept reading map. Follow the setup guides to build each stage, and read the linked technology guide to understand why the components work together.

## Stage 1: local Kubernetes

- **Build it:** [Local cluster setup](../setup/01-local-cluster.md)
- **Understand it:** [Local Kubernetes concepts](local-kubernetes.md)
- **Topics:** Docker as the container engine, k3d as the local cluster runner, k3s as the Kubernetes distribution, SQLite for Kubernetes API state, kubectl for API access, and Traefik for ingress routing.

## Stage 2: database and identity

- **Build it:** [PostgreSQL and Keycloak setup](../setup/02-postgres-and-keycloak.md)
- **Understand it:** [Identity and database concepts](identity-and-database.md)
- **Topics:** CloudNativePG operator reconciliation, PostgreSQL persistence and credentials, Keycloak realms and clients, OAuth 2.0, OpenID Connect discovery, and access-token validation.
- **Operate it:** [Manage and upgrade PostgreSQL](../setup/03-manage-postgres.md) covers health checks, logical backups, minor upgrades, and restore considerations.

## End-to-end setup

For prerequisites and the whole local path in one place, use [Full local setup](../setup/full-local-setup.md). The README's [documentation index](../../README.md#documentation) lists all current guides.

As the project adds stages, add each setup guide and its concept guide here so the learning path stays easy to follow.
