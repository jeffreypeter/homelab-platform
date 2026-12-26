# PostgreSQL, CloudNativePG, Keycloak, and OIDC

This guide explains the identity and database layer added by [the setup guide](../setup/02-postgres-and-keycloak.md). It describes how the components relate; use that guide for the command sequence and current resource names.

## Two independent data stores

The k3s server uses embedded SQLite for Kubernetes API state. Separately, `manifests/keycloak-db.yaml` asks CloudNativePG to run PostgreSQL for Keycloak's application data. The latter stores Keycloak's realms, users, clients, and other durable identity records. Backing up Kubernetes state alone does not back up this application database.

## CloudNativePG operator and PostgreSQL

PostgreSQL is a relational database: it stores structured records in tables and supports transactions so related changes can succeed or roll back together. It is the durable application database for Keycloak in this project.

CloudNativePG is a Kubernetes operator for PostgreSQL. The operator is a controller that watches a custom resource and reconciles the database toward the requested state. The `Cluster` resource named `keycloak-db` requests one PostgreSQL 17 instance, a 2 GiB persistent volume claim, and an initial `keycloak` database owned by the `keycloak` role.

After reconciliation, CloudNativePG creates a pod, persistent storage, stable Services, and a Secret named `keycloak-db-app`. Keycloak connects to the `keycloak-db-rw` read/write Service rather than a changing pod IP. The generated Secret provides the username and password without placing either in the Keycloak manifest.

The local-path provisioner stores this volume on the only k3d node. A persistent volume can outlive a pod replacement, but it is not a replicated disk or an independent backup. Deleting the k3d cluster can delete the database files.

## Keycloak operator and server

Keycloak is an identity provider (IdP): it verifies a user's credentials and provides authentication results to applications. The Keycloak Operator watches a `Keycloak` custom resource and creates the Keycloak server workload and supporting Kubernetes resources. It does not manage the PostgreSQL database; CloudNativePG does.

In `manifests/keycloak.yaml`, `spec.db.host` selects the database Service and the two `*Secret` references point at the database credentials. `spec.hostname.hostname` configures Keycloak's externally visible base URL. That hostname becomes the OIDC issuer identity, so scheme, hostname, and port mismatches can break client validation. The local value `http://auth.localhost:8080` matches the k3d host port mapping and should not be reused for a real network deployment.

The Keycloak Operator generates an initial administrator credential Secret named `keycloak-initial-admin`. Treat the decoded password as a credential, create a durable admin account, and avoid logging or committing it. Kubernetes Secrets are access-controlled API objects, but their base64 representation is encoding rather than encryption by itself.

## Traefik request path and proxy trust

For browser access, the request enters the Mac on port 8080, crosses the k3d load balancer to Traefik, then follows the Keycloak ingress to the Keycloak Service and pod. Keycloak separately connects to the database Service over the cluster network.

The Keycloak resource enables `xforwarded` headers because Traefik terminates this local HTTP connection and supplies the public request details Keycloak needs. Forwarded headers are only trustworthy when the proxy overwrites them and untrusted workloads cannot reach Keycloak directly while spoofing them. This local lab is loopback-bound; production needs TLS, network restrictions, and explicit proxy trust controls.

## OAuth 2.0 and OpenID Connect

OAuth 2.0 is a framework for delegated authorization. OpenID Connect (OIDC) adds a standard sign-in and identity layer on top of OAuth 2.0. A Keycloak **realm** is an identity boundary containing users, clients, roles, and settings. The `home` realm is for applications; the built-in `master` realm is for Keycloak administration.

An OIDC client typically uses Authorization Code flow with PKCE (Proof Key for Code Exchange). The browser is redirected to Keycloak for sign-in, then the application receives a one-time authorization code at a registered redirect URI and exchanges it for tokens. An ID token communicates authenticated identity; an access token is intended for access to a protected API. Applications must validate signatures, issuer (`iss`), expiry, and audience (`aud`) and enforce their own authorization rules.

The realm discovery document at `/realms/home/.well-known/openid-configuration` advertises the issuer and protocol endpoints. The issuer in that metadata must match the `iss` claim exactly. Use a maintained OIDC library to perform the flow and validation rather than implementing token cryptography by hand.
