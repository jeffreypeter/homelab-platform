# Homelab platform

A learning project that starts with a small local Kubernetes cluster on macOS, then grows toward a Linux VM and Rancher-managed environments.

## Start here

The full environment setup is documented separately for macOS and Windows through WSL. Start with [the full setup guide](docs/full-setup.md), which links the local cluster and PostgreSQL/Keycloak stages in order.

The local k3s cluster uses k3d in Docker and k3s's default SQLite datastore for Kubernetes state.

## Guides

| Guide | Purpose |
|---|---|
| [Full setup: macOS and Windows/WSL](docs/full-setup.md) | End-to-end setup path and platform-specific prerequisites. Keep this guide updated as stages are added. |
| [Local cluster](docs/01-local-cluster.md) | Create and inspect the k3d/k3s cluster. |
| [PostgreSQL and Keycloak](docs/02-postgres-and-keycloak.md) | Install CloudNativePG, provision Keycloak's database, and run Keycloak. |
| [Local Kubernetes concepts](docs/technology/local-kubernetes.md) | Understand k3d, k3s, SQLite, kubectl, Docker, Traefik, and system pods. |
| [Identity and database concepts](docs/technology/identity-and-database.md) | Understand CloudNativePG, PostgreSQL, Keycloak, and OIDC. |

## Planned learning path

1. Local k3d and k3s cluster.
2. Add PostgreSQL for Keycloak using CloudNativePG.
3. Add Keycloak, create a realm and user, then verify OIDC sign-in.
4. Recreate the workload on a Linux VM running k3s.
5. Explore Rancher Manager and production operations.

The full setup guide links to [PostgreSQL and Keycloak](docs/02-postgres-and-keycloak.md). Keep the full setup guide synchronized whenever a setup stage or command changes.
