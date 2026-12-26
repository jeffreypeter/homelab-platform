# Full local setup: macOS and Windows with WSL 2

This is the end-to-end entry point for building the local homelab. It links the detailed stages in order and records platform-specific setup. Update this file whenever a new stage, prerequisite, or required command is added so a beginner can follow one complete path.

The local cluster runs k3s inside Docker using k3d. It uses k3s's default SQLite datastore for Kubernetes state. CloudNativePG manages a separate PostgreSQL database for Keycloak. Keycloak is reached through Traefik at `http://auth.localhost:8080`.

## Choose your platform

### macOS

Use Terminal from your regular local user account. Homebrew and k3d are user tools; do not run `brew` with `sudo`.

Install Docker Desktop for Mac and start it. Allow Docker Desktop enough memory for the Kubernetes node, PostgreSQL, and Keycloak; 6 GiB is a practical minimum for this learning stack, and more memory will make it smoother.

Install CLI tools:

```sh
brew install k3d kubectl
```

Check Docker and tool availability:

```sh
docker version
k3d version
kubectl version --client
```

The Docker command should show both client and server information. If `brew` is not found, install Homebrew for the local account first and follow its printed PATH setup instructions.

### Windows using WSL 2

Run Kubernetes-related commands from a Linux distribution inside **WSL 2** (for example Ubuntu), not from PowerShell. Docker Desktop runs the container engine on Windows and exposes it to the WSL distribution through WSL integration.

1. Install or enable WSL 2 and an Ubuntu distribution from Windows. Restart if Windows asks.
2. Install Docker Desktop for Windows, start it, and enable **Use the WSL 2 based engine**.
3. In Docker Desktop settings, enable WSL integration for the Ubuntu distribution you will use.
4. Open the Ubuntu terminal and verify that `docker version` shows a server as well as a client.
5. Install `kubectl` and `k3d` inside Ubuntu. Follow the official installation guides for [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) and [k3d](https://k3d.io/stable/#installation). Keep the binaries in the WSL Linux environment (for example `/usr/local/bin`), not in `/mnt/c`.

After installation, in the WSL terminal run:

```sh
docker version
k3d version
kubectl version --client
```

Do not install or use a separate Linux Docker daemon inside WSL for this project when Docker Desktop WSL integration is enabled. Mixing engines can make k3d create the cluster in one Docker environment while commands inspect another.

The cluster and its kubeconfig live in the WSL user's Linux home. Use the WSL terminal for all subsequent `k3d`, `kubectl`, and `docker` commands so they use the same Docker context and kubeconfig.

## Stage 1: create the local cluster

In Terminal on macOS or the Ubuntu WSL terminal, change to the repository directory and create the cluster:

```sh
cd /path/to/homelab-platform
k3d cluster create --config local-cluster/k3d-config.yaml
```

Replace `/path/to/homelab-platform` with the real repository path in the shell you are using. In WSL, use the Linux path if the repository is cloned inside Ubuntu. Avoid using a Windows path under `/mnt/c` for the active Docker/Kubernetes project files when possible, because Linux filesystem paths behave more predictably for this workflow.

Confirm the cluster:

```sh
kubectl config current-context
kubectl get nodes
kubectl get pods -A
```

Expected context: `k3d-lab`. The one node should reach `Ready`. The config binds the Kubernetes API to loopback port `6550` and maps local port `8080` to port `80` on the k3d load balancer. k3s supplies Traefik, but no application ingress exists until Keycloak is installed.

Detailed explanation of the cluster and built-in pods: [01-local-cluster.md](01-local-cluster.md).

## Stage 2: add PostgreSQL and Keycloak

Follow [02-postgres-and-keycloak.md](02-postgres-and-keycloak.md) in order. It installs CloudNativePG, waits for the operator, creates the PostgreSQL database, installs the Keycloak Operator, creates Keycloak, and verifies local access and OIDC discovery.

Do not apply `manifests/keycloak.yaml` before the database is ready. Keycloak expects the CloudNativePG-generated `keycloak-db-app` Secret and `keycloak-db-rw` Service. The full guide includes readiness checks and troubleshooting commands.

When Keycloak is ready, open `http://auth.localhost:8080`. If that hostname does not resolve in the chosen platform, check it with:

```sh
getent hosts auth.localhost
```

It should resolve to a loopback address. The ingress is intended for this machine only. Do not expose this plain-HTTP local setup to a LAN or the public internet.

## Local data and reset behavior

- Kubernetes API objects are stored by k3s in its embedded SQLite datastore inside the k3d server node.
- Keycloak's database files are in a PostgreSQL PVC using the local-path provisioner on the node.
- Secrets are Kubernetes API objects. Base64 encoding is not encryption; restrict access and never commit secret values.
- Stopping and starting the cluster preserves its current state. Deleting the k3d cluster deletes the node and its local state, including the PostgreSQL volume. Back up Keycloak data before deleting a cluster you care about.

Stop and start without deleting data:

```sh
k3d cluster stop lab
k3d cluster start lab
```

Delete the cluster (this destroys its local data):

```sh
k3d cluster delete lab
```

## Current limitations and later stages

This is a single-node local learning environment. It does not provide control-plane high availability, replicated PostgreSQL storage, automatic off-machine backups, TLS, or production access controls. The next platform stage will move k3s and the application stack to a Linux VM, then add operational safeguards and Rancher Manager as a later learning topic.

## Update rule for future work

When adding or changing a platform prerequisite, version, install command, manifest, resource name, hostname, port, verification step, or teardown behavior, update this end-to-end guide and link the detailed stage guide. Keep the [README guide index](../../README.md#documentation) aligned as well.
