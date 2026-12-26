# PostgreSQL, CloudNativePG, Keycloak, and OIDC

This guide explains the identity and database layer added by [the setup guide](../setup/02-postgres-and-keycloak.md). It describes how the components relate; use that guide for the command sequence and current resource names. The project-specific configuration is in [`manifests/keycloak-db.yaml`](../../manifests/keycloak-db.yaml) and [`manifests/keycloak.yaml`](../../manifests/keycloak.yaml).

## Two independent data stores

The k3s server uses embedded SQLite for Kubernetes API state. Separately, `manifests/keycloak-db.yaml` asks CloudNativePG to run PostgreSQL for Keycloak's application data. The latter stores Keycloak's realms, users, clients, and other durable identity records. Backing up Kubernetes state alone does not back up this application database.

## CloudNativePG operator and PostgreSQL

PostgreSQL is a relational database: it stores structured records in tables and supports transactions so related changes can succeed or roll back together. It is the durable application database for Keycloak in this project.

CloudNativePG is a Kubernetes operator for PostgreSQL. The operator is a controller that watches a custom resource and reconciles the database toward the requested state. The `Cluster` resource named `keycloak-db` requests one PostgreSQL 17 instance, a 2 GiB persistent volume claim, and an initial `keycloak` database owned by the `keycloak` role.

After reconciliation, CloudNativePG creates a pod, persistent storage, stable Services, and a Secret named `keycloak-db-app`. Keycloak connects to the `keycloak-db-rw` read/write Service rather than a changing pod IP. The generated Secret provides the username and password without placing either in the Keycloak manifest.

The local-path provisioner stores this volume on the only k3d node. A persistent volume can outlive a pod replacement, but it is not a replicated disk or an independent backup. Deleting the k3d cluster can delete the database files. The operational guide explains how to make a logical dump, verify its existence, and plan a restore: [Manage and upgrade PostgreSQL](../setup/03-manage-postgres.md).

### Reading `manifests/keycloak-db.yaml`

The file contains two Kubernetes objects separated by `---`. The first is a `Namespace` named `keycloak`, which creates the scope used by the database and Keycloak resources. The second is a CloudNativePG `Cluster` custom resource named `keycloak-db` in that namespace; `apiVersion: postgresql.cnpg.io/v1` identifies the CRD installed by the CloudNativePG operator. A custom resource is an API object introduced by an operator, and the operator interprets its `spec` and creates ordinary Kubernetes resources.

In the database `spec`, `instances: 1` asks CloudNativePG to keep one PostgreSQL instance. `imageName` selects the PostgreSQL 17.12 image built on Debian 13 (Trixie). `storage.size: 2Gi` requests a 2 GiB persistent volume claim for the database files; it is a capacity request, not a backup or a promise of replicated storage. `bootstrap.initdb.database` and `.owner` tell the operator to create the initial `keycloak` database and assign ownership to the `keycloak` database role when it initializes an empty data directory. Bootstrap runs at initial creation; changing these fields later does not recreate or migrate an existing database. CloudNativePG creates the app credential Secret and the `keycloak-db-rw` Service from this resource. Check reconciliation with `kubectl describe cluster keycloak-db -n keycloak` and inspect generated objects with `kubectl get pods,pvc,service,secret -n keycloak`.

### Database image upgrades and recovery

For a PostgreSQL minor release within major version 17, the image reference in the `Cluster` resource is the desired operand version. Updating `spec.imageName` and applying the manifest asks CloudNativePG to reconcile the cluster onto the new image. The operator manages pod replacement and storage attachment; do not manually replace the database pod or PVC. A single-instance cluster can be unavailable while its pod changes. A major version transition has different data-format and migration requirements, so follow the upgrade instructions for the installed CNPG release rather than only changing the tag.

Before an upgrade that matters, create a database backup and test recovery. A PVC is not a backup: it remains attached to this cluster's local storage. A logical `pg_dump` archive is portable, but its file must be stored and protected outside the cluster. Production recovery also requires a backup destination, retention, monitoring, and periodic restore tests. See [the PostgreSQL operations guide](../setup/03-manage-postgres.md) for this repository's commands and boundaries.

## Keycloak operator and server

Keycloak is an identity provider (IdP): it verifies a user's credentials and provides authentication results to applications. The Keycloak Operator watches a `Keycloak` custom resource and creates the Keycloak server workload and supporting Kubernetes resources. It does not manage the PostgreSQL database; CloudNativePG does.

In `manifests/keycloak.yaml`, `spec.db.host` selects the database Service and the two `*Secret` references point at the database credentials. `spec.hostname.hostname` configures Keycloak's externally visible base URL. That hostname becomes the OIDC issuer identity, so scheme, hostname, and port mismatches can break client validation. The local value `http://auth.localhost:8080` matches the k3d host port mapping and should not be reused for a real network deployment.

### Reading `manifests/keycloak.yaml`

This file defines one `Keycloak` custom resource in namespace `keycloak`; its `k8s.keycloak.org/v2beta1` API version is supplied by the installed Keycloak Operator CRD. `spec.instances: 1` requests one server pod, suitable for this single-node lab but without high availability. The `spec.db` block selects PostgreSQL, its stable `keycloak-db-rw` read/write Service, and database name `keycloak`. `usernameSecret` and `passwordSecret` each name the `keycloak-db-app` Secret plus the key to read, keeping credential values out of this manifest. The Secret must exist before the Keycloak resource can become ready.

`spec.http.httpEnabled: true` enables Keycloak's HTTP listener for the local-only route. `spec.hostname.hostname` is the public URL Keycloak uses when building redirects and issuer metadata. `spec.proxy.headers: xforwarded` tells Keycloak to use the forwarded host, scheme, and client address headers supplied by Traefik; this is safe only when those headers come from a trusted proxy. `spec.ingress.className: traefik` asks the operator to create ingress configuration for the Traefik controller. Together, these fields make the browser-visible URL `http://auth.localhost:8080` even though Keycloak itself runs behind a Kubernetes Service. Verify the operator's interpretation with `kubectl describe keycloak keycloak -n keycloak`, then inspect its generated Service and ingress with `kubectl get service,ingress -n keycloak`.

The Keycloak Operator generates an initial administrator credential Secret named `keycloak-initial-admin`. Treat the decoded password as a credential, create and verify a durable admin account, then delete the bootstrap Secret as described in the [Keycloak setup guide](../setup/02-postgres-and-keycloak.md). Kubernetes Secrets are access-controlled API objects, but their base64 representation is encoding rather than encryption by itself.

Create the `home` realm and temporary learning users through the Keycloak Admin Console for now. Realm-level brute-force protection and self-registration settings can be explored independently of an OIDC client. PKCE is configured per OIDC client, so it belongs to the later application-integration step. See the [Keycloak setup guide](../setup/02-postgres-and-keycloak.md) for the current manual setup flow.

## Traefik request path and proxy trust

For browser access, the request enters the Mac on port 8080, crosses the k3d load balancer to Traefik, then follows the Keycloak ingress to the Keycloak Service and pod. Keycloak separately connects to the database Service over the cluster network.

The Keycloak resource enables `xforwarded` headers because Traefik terminates this local HTTP connection and supplies the public request details Keycloak needs. Forwarded headers are only trustworthy when the proxy overwrites them and untrusted workloads cannot reach Keycloak directly while spoofing them. This local lab is loopback-bound; production needs TLS, network restrictions, and explicit proxy trust controls.

## OAuth 2.0 and OpenID Connect

OAuth 2.0 is a framework for delegated authorization. OpenID Connect (OIDC) adds a standard sign-in and identity layer on top of OAuth 2.0. A Keycloak **realm** is an identity boundary containing users, clients, roles, and settings. The `home` realm is for applications; the built-in `master` realm is for Keycloak administration.

An OIDC client typically uses Authorization Code flow with PKCE (Proof Key for Code Exchange). The browser is redirected to Keycloak for sign-in, then the application receives a one-time authorization code at a registered redirect URI and exchanges it for tokens. An ID token communicates authenticated identity; an access token is intended for access to a protected API. Applications must validate signatures, issuer (`iss`), expiry, and audience (`aud`) and enforce their own authorization rules.

The realm discovery document at `/realms/home/.well-known/openid-configuration` advertises the issuer and protocol endpoints. The issuer in that metadata must match the `iss` claim exactly. Use a maintained OIDC library to perform the flow and validation rather than implementing token cryptography by hand.
