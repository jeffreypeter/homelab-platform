# Homelab platform

A learning project that starts with a small local Kubernetes cluster on macOS, then grows toward a Linux VM and Rancher-managed environments.

## Start here

This first stage creates a local k3s cluster in Docker with k3d. k3s uses its default SQLite datastore for Kubernetes cluster state. No application, Keycloak, or database is installed yet.

1. Read [the local cluster guide](docs/01-local-cluster.md).
2. Follow its setup and verification steps.

## Planned learning path

1. Local k3d and k3s cluster.
2. Add application workloads and persistent storage.
3. Add PostgreSQL for Keycloak, then Keycloak and OIDC sign-in.
4. Recreate the workload on a Linux VM running k3s.
5. Explore Rancher Manager and production operations.

Each stage will add its own command guide and technology explanations before moving to the next layer.
