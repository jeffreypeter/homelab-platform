# Homelab platform

A learning project that starts with a small local Kubernetes cluster on macOS or Windows/WSL, then grows toward a Linux VM and Rancher-managed environments.

## Documentation

Use the [documentation home](docs/README.md) for the setup sequence, technology guides, and current learning path.

## Project direction

The learning path is local k3d/k3s first, then PostgreSQL and Keycloak, followed by a Linux VM and Rancher. The local cluster uses k3s's default SQLite datastore for Kubernetes state; Keycloak stores its application data separately in PostgreSQL.
