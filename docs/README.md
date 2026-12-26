# Documentation

This project pairs hands-on setup guides with concept guides. Follow the setup stages in order, and read the linked technology guide to understand how each part works.

## Setup path

1. [Full local setup](setup/full-local-setup.md) — platform prerequisites and the complete local path for macOS or Windows/WSL.
2. [Local cluster](setup/01-local-cluster.md) — create and inspect the k3d/k3s cluster.
3. [PostgreSQL and Keycloak](setup/02-postgres-and-keycloak.md) — install CloudNativePG, provision Keycloak's database, and run Keycloak.
4. [Manage and upgrade PostgreSQL](setup/03-manage-postgres.md) — check health, back up, perform a minor upgrade, and troubleshoot the database.


## Technology guides

| Guide | Topics |
|---|---|
| [Technology learning guide](technology/learning-guide.md) | Recommended reading order, pairing each setup stage with its concept guide. |
| [Local Kubernetes concepts](technology/local-kubernetes.md) | Docker, k3d, k3s, SQLite cluster state, kubectl, Traefik, and system pods. |
| [Identity and database concepts](technology/identity-and-database.md) | CloudNativePG, PostgreSQL, Keycloak, OAuth 2.0, and OIDC token validation. |

## Project direction

The learning path starts with local k3d/k3s, then adds PostgreSQL and Keycloak, followed by a Linux VM and Rancher. The local cluster uses k3s's default SQLite datastore for Kubernetes state; Keycloak stores its application data separately in PostgreSQL.
