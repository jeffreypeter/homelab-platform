# 3. Manage and upgrade PostgreSQL

This guide covers routine checks, a PostgreSQL minor-version upgrade, and a logical backup and restore for the database created in [02-postgres-and-keycloak.md](02-postgres-and-keycloak.md). The examples use the repository's CloudNativePG (CNPG) cluster named `keycloak-db` in namespace `keycloak`.

The current lab has one PostgreSQL instance and local-path storage on the k3d node. It is a learning setup, not a high-availability or disaster-recovery design. A pod restart can cause a short outage, and deleting the k3d cluster can remove the database files. Keep any backup you care about outside the cluster.

## Check database health

Start by confirming that kubectl is pointed at the intended cluster and inspect the CNPG resources:

```sh
kubectl config current-context
kubectl get cluster keycloak-db -n keycloak
kubectl get pods,pvc,service -n keycloak -o wide
kubectl describe cluster keycloak-db -n keycloak
```

The expected context for the local lab is `k3d-lab`. CNPG should report one ready instance. The database pod should be `Running`, its PVC should be `Bound`, and the `keycloak-db-rw` Service should exist. A `Bound` PVC means Kubernetes assigned storage; it does not mean the data is backed up.

Check the PostgreSQL server version and readiness from inside its pod:

```sh
kubectl exec -n keycloak keycloak-db-1 -- postgres --version
kubectl exec -n keycloak keycloak-db-1 -- pg_isready
```

`postgres --version` reports the binary version in the running image. `pg_isready` checks whether PostgreSQL accepts connections; it does not verify that Keycloak can authenticate or use its schema. Check Keycloak too:

```sh
kubectl get pods -n keycloak
kubectl logs -n keycloak keycloak-0 --since=15m
```

If the Keycloak Deployment name differs, find it with `kubectl get deployments -n keycloak`. A successful browser sign-in at `http://auth.localhost:8080` is a useful end-to-end check of routing, database connectivity, and stored identity data.

## Back up before an upgrade

A PostgreSQL PVC is the live database storage, not an independent backup. For this lab, `pg_dump` can create a portable logical backup in PostgreSQL's custom archive format. The command below streams the archive from the database pod to a local file on the machine running kubectl:

```sh
mkdir -p "$HOME/homelab-backups"
kubectl exec -n keycloak keycloak-db-1 -- \
  pg_dump -U postgres -d keycloak -Fc \
  > "$HOME/homelab-backups/keycloak-before-upgrade.dump"
```

`mkdir -p` creates the destination directory if needed and does nothing if it already exists. `-U postgres` selects the database superuser, `-d keycloak` selects the database, and `-Fc` creates a compressed custom archive that can be selectively restored with `pg_restore`. The command runs inside the PostgreSQL container and uses its local Unix socket; this image's local peer authentication expects the database role to match the container operating-system user, which is `postgres`. By contrast, `-U keycloak` over that socket can fail with `Peer authentication failed`. The shell's `>` writes stdout to a file in your home directory, outside the repository; it does not write the dump inside the pod. If the command fails, do not treat a partial file as a valid backup.

Check that the command succeeded and the file is non-empty:

```sh
test -s "$HOME/homelab-backups/keycloak-before-upgrade.dump" && \
  ls -lh "$HOME/homelab-backups/keycloak-before-upgrade.dump"
```

Treat this file as sensitive: it contains Keycloak database records, including users and configuration. Protect it with filesystem permissions and store an additional copy outside the k3d node. For production, configure CNPG-managed backups to protected external storage, retention, and monitoring, then regularly test restores. A one-off local dump is not a production backup plan.

## Upgrade PostgreSQL within major version 17

A **minor upgrade** changes the final version number within one major release, such as PostgreSQL 17.5 to a later PostgreSQL 17 release. PostgreSQL minor releases carry fixes and do not change the on-disk major-version format. CNPG's documented minor-upgrade workflow is to change the operand image reference; CNPG then rolls instances onto the new image. See [CNPG PostgreSQL upgrades](https://cloudnative-pg.io/docs/current/postgres_upgrades/).

First make and verify a backup using the previous section. Then choose an image tag that exists, is supported by the installed CNPG release, and contains the intended PostgreSQL 17 minor version. This repository currently pins `ghcr.io/cloudnative-pg/postgresql:17.5` in `manifests/keycloak-db.yaml`. Update `spec.imageName` there to the chosen tag, and update the version description in [identity-and-database.md](../technology/identity-and-database.md) so the docs match the manifest. Prefer an explicit version tag for reproducible deployments; check the image publisher's tag information rather than assuming a floating tag has a particular version.

Apply the desired state from the repository root:

```sh
kubectl apply -f manifests/keycloak-db.yaml
kubectl get cluster keycloak-db -n keycloak -w
```

In a second terminal, follow the pod and recent events while CNPG reconciles the image change:

```sh
kubectl get pods -n keycloak -w
kubectl get events -n keycloak --sort-by=.lastTimestamp
```

For the current single-instance cluster, the database pod must restart on the new image, so Keycloak may be unavailable briefly. Do not delete the PVC or database pod manually to force an upgrade; CNPG owns their lifecycle. When the cluster reports ready, verify the running version and application:

```sh
kubectl wait --for=condition=Ready cluster/keycloak-db \
  -n keycloak --timeout=300s
kubectl exec -n keycloak keycloak-db-1 -- postgres --version
kubectl exec -n keycloak keycloak-db-1 -- pg_isready
kubectl get pods,pvc,service -n keycloak
```

Then open Keycloak and confirm that an expected account can sign in. The readiness check confirms CNPG sees the database as ready; `pg_isready` confirms PostgreSQL accepts connections; the Keycloak check confirms the application can use its database.

### If the upgrade does not complete

Inspect CNPG status, pod state, and operator logs:

```sh
kubectl describe cluster keycloak-db -n keycloak
kubectl describe pod keycloak-db-1 -n keycloak
kubectl logs -n cnpg-system deployment/cnpg-controller-manager --since=15m
```

`ImagePullBackOff` usually points to an invalid tag, registry access, or image-pull problem. A `Pending` pod can indicate storage or scheduling trouble. CNPG conditions, pod events, and controller logs explain what the operator is waiting for or rejecting. If PostgreSQL is ready but Keycloak is not, inspect the Keycloak pod logs and confirm that its configured database host remains `keycloak-db-rw` and its credential Secret is present.

Do not repeatedly change the image tag while the cluster is in an unclear state. Read the conditions and logs first; preserve the backup and current PVC while diagnosing. If recovery is needed, use a tested restore plan rather than deleting the database resources.

## Major-version upgrades

A **major upgrade**, such as PostgreSQL 17 to 18, is a different operation. Major releases can change the internal data format, so changing the image tag must be paired with CNPG's supported major-upgrade procedure and prerequisites. Read the documentation for the exact installed CNPG release, including its [PostgreSQL upgrade guide](https://cloudnative-pg.io/docs/1.31/postgres_upgrades/). Test the procedure against a restored backup and plan application downtime or a controlled cutover. Do not use the minor-upgrade steps above as a major-upgrade procedure.

## Restore a logical dump

Restore a dump into a disposable database or cluster first so the source database remains untouched. A restore requires an empty target database and a role with permission to create the restored objects. For example, copy a dump into a separate test PostgreSQL pod and run `pg_restore` there; choose the target host and credentials for that test environment.

For an intentional recovery of the live `keycloak` database, stop Keycloak first to prevent writes, establish a separate recovery plan, and restore only after confirming the target and backup. A typical custom-archive restore into an already-created empty database is:

```sh
pg_restore --verbose --clean --if-exists \
  --no-owner --username=keycloak --dbname=keycloak \
  keycloak-before-upgrade.dump
```

This command is an example for a PostgreSQL client with network access to the target; it is not directly runnable from the host without arranging that access. `--clean --if-exists` drops matching objects before recreating them, so never point it at a database whose contents you intend to keep. `--no-owner` avoids requiring the original role ownership to exist. Check `pg_restore --help` and adapt permissions and ownership to the recovery target. After restore, check database readiness, Keycloak logs, and a real sign-in before considering recovery complete.

## Related guides

- [PostgreSQL and Keycloak setup](02-postgres-and-keycloak.md) — install CNPG and create the database.
- [Identity and database concepts](../technology/identity-and-database.md) — how CNPG, PostgreSQL, Keycloak, and their data stores fit together.
