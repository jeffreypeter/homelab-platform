# 2. Install PostgreSQL and Keycloak

This guide continues from the running local cluster in [01-local-cluster.md](01-local-cluster.md). It installs CloudNativePG, creates a PostgreSQL database for Keycloak, installs the Keycloak Operator, and starts Keycloak. These are local learning settings: one database instance, local-path storage, and plain HTTP through the loopback-only k3d port. Do not expose this configuration to a network as-is.

For the full macOS and Windows/WSL setup path, see [full-local-setup.md](full-local-setup.md).

## Architecture and data boundaries

```text
Browser -> localhost:8080 -> k3d load balancer -> Traefik -> Keycloak
                                                          |
                                                          v
                                     keycloak-db-rw Service -> PostgreSQL Pod
```

The k3s SQLite datastore continues to hold Kubernetes API objects. CloudNativePG manages a separate PostgreSQL server for Keycloak's application data. Keycloak stores realms, users, clients, and related state in that PostgreSQL database. The database is backed by a Kubernetes PersistentVolumeClaim (PVC), provisioned by the local-path provisioner on the single node.

The CloudNativePG version below is `1.31.0`, which supports Kubernetes 1.37; the running local cluster reports k3s `v1.37.4+k3s1`. Keycloak Operator resources below use Keycloak `26.8.4`. Verify the compatibility and release notes again before changing these versions.

## 1. Install CloudNativePG

From the repository root, check the cluster context and version:

```sh
kubectl config current-context
kubectl version
```

The context should be `k3d-lab`. Install the pinned CloudNativePG release:

```sh
kubectl apply --server-side \
  -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.31/releases/cnpg-1.31.0.yaml
```

`kubectl apply` submits the operator resources. `--server-side` lets the API server manage field ownership for this large operator manifest. The install includes the CRD defining the `Cluster` resource and the controller Deployment in `cnpg-system`.

Wait for the operator before creating a database. The admission webhook validates database resources; creating them before it is ready can fail:

```sh
kubectl wait --for=condition=Available deployment --all \
  -n cnpg-system --timeout=180s
kubectl get pods -n cnpg-system
```

Proceed when the operator pod is `Running` and its Deployment is available. The operator watches the Kubernetes API and reconciles CloudNativePG resources into database pods, Services, storage, and credential Secrets.

## 2. Create the Keycloak database

Create the `keycloak` namespace and apply [`../../manifests/keycloak-db.yaml`](../../manifests/keycloak-db.yaml):

```sh
kubectl apply -f manifests/keycloak-db.yaml
kubectl wait --for=condition=Ready cluster/keycloak-db \
  -n keycloak --timeout=300s
```

The manifest requests one PostgreSQL 17 instance, a database called `keycloak`, and a database role called `keycloak`. One instance keeps the local setup small; it is not a high-availability database. The operator generates credentials in `keycloak-db-app` and creates `keycloak-db-rw`, the stable read/write Service Keycloak will use.

Inspect the resulting resources:

```sh
kubectl get cluster,pods,pvc,service,secret -n keycloak
kubectl describe cluster keycloak-db -n keycloak
```

Expect the database cluster to report one ready instance, its PVC to be `Bound`, the pod to be `Running`, and the `keycloak-db-rw` Service to exist. A PVC is a request for storage; local-path fulfills it on the k3d node. That storage is lost when the cluster/node is deleted and is not a backup.

Secret values are sensitive even though Kubernetes stores them base64-encoded in the Secret object. Base64 is encoding, not encryption. Do not print the password into shared logs or commit it to Git. Keycloak reads the database username and password directly from `keycloak-db-app`.

## 3. Install the Keycloak Operator

The Keycloak Operator watches Keycloak custom resources and creates/updates the server workload and supporting Kubernetes objects. It does not create or operate the PostgreSQL database; CloudNativePG owns that part.

Install the Keycloak `26.8.4` operator into the `keycloak` namespace. This operator watches resources in the same namespace:

```sh
kubectl create namespace keycloak
kubectl apply -k 'github.com/keycloak/keycloak-k8s-resources/kubernetes?ref=26.8.4'
kubectl rollout status deployment/keycloak-operator -n keycloak --timeout=180s
```

The namespace command may report that `keycloak` already exists because the database manifest creates it; that is harmless. `kubectl apply -k` asks kubectl's built-in Kustomize support to fetch and apply the official versioned operator resources and CRDs. The Deployment must be ready before applying a Keycloak custom resource.

Check the operator and CRDs:

```sh
kubectl get pods,deployments -n keycloak
kubectl get crd keycloaks.k8s.keycloak.org
```

## 4. Create the Keycloak server

Apply [`../../manifests/keycloak.yaml`](../../manifests/keycloak.yaml):

```sh
kubectl apply -f manifests/keycloak.yaml
kubectl get keycloak -n keycloak
kubectl get pods,service,ingress -n keycloak
```

The `Keycloak` custom resource requests one Keycloak instance, points to PostgreSQL through `keycloak-db-rw`, and reads the generated username and password from Secret `keycloak-db-app`. It sets the public address to `http://auth.localhost:8080`, matching the local port mapping in `local-cluster/k3d-config.yaml`, and asks the operator to create an ingress handled by Traefik.

Wait for Keycloak's `Ready` condition. Check status and logs if it does not become ready:

```sh
kubectl describe keycloak keycloak -n keycloak
kubectl get events -n keycloak --sort-by=.lastTimestamp
kubectl logs deployment/keycloak-operator -n keycloak
```

The operator may create additional namespaced resources such as a Deployment, Service, ingress, and an initial-admin Secret. Inspect actual names with `kubectl get all,ingress,secret -n keycloak`; controller-generated suffixes can vary.

## 5. Open Keycloak and retrieve the initial admin

Add a local hosts entry only if `auth.localhost` does not resolve to loopback on your system. Then open:

```text
http://auth.localhost:8080
```

The Keycloak Operator generates the first administrator credentials in Secret `keycloak-initial-admin`. Print them only in a private terminal session:

```sh
kubectl get secret keycloak-initial-admin -n keycloak \
  -o go-template='{{.data.username | base64decode}} / {{.data.password | base64decode}}{{"\n"}}'
```

Sign in to the admin console, create a durable administrator account, and verify that it works before relying on it. Then remove the bootstrap credential Secret so its generated password is no longer stored in the Kubernetes API:

```sh
kubectl delete secret keycloak-initial-admin -n keycloak
```

This Secret is the Operator-generated initial credential; this repository does not define a Secret named `temp-admin`. Deleting the Secret does not remove the durable admin account you just created. Do not delete it until that account has been tested.

Create a `home` realm and a user in the Admin Console when you are ready to practice application sign-in. For a temporary learning user, use a unique password and remove the user when you no longer need it. You do not need to create an OIDC client for this step. Keep application users in `home`, not in the built-in `master` administration realm.

In the `home` realm's **Realm settings → Login**, turn off user registration if accounts should only be created by an administrator. Under **Realm settings → Security defenses → Brute force detection**, enable brute-force protection to limit repeated password guesses. Menu labels can shift between Keycloak releases. These settings can be explored without creating an OIDC client; configure PKCE later on a specific client when you begin integrating an application.

The local route uses plain HTTP and is bound to the Mac's loopback port by k3d. Never reuse these settings for internet-facing access. A Linux VM reachable by other machines needs HTTPS, a deliberate external hostname, restricted proxy trust, network controls, and protected backups.

## 6. Verify OIDC discovery

After the `home` realm exists, you can inspect its OpenID Connect discovery document as a preview of the next integration step:

```sh
curl http://auth.localhost:8080/realms/home/.well-known/openid-configuration
```

The JSON should include the realm issuer, authorization endpoint, token endpoint, and signing-key endpoint. The issuer must match the `iss` claim in tokens exactly. A reachable discovery URL verifies routing and realm metadata; a complete login test additionally needs a client configured with an exact redirect URI and an application that validates tokens.

## Troubleshooting

| Symptom | First check |
|---|---|
| CloudNativePG resource rejected or webhook has no endpoints | Wait for the `cnpg-system` Deployment to become available, then retry. |
| PostgreSQL pod is `Pending` | `kubectl describe pod` and `kubectl describe pvc` in `keycloak`; inspect events and storage capacity. |
| PostgreSQL pod is `ImagePullBackOff` | Inspect pod events and confirm the image can be pulled from the registry. |
| Keycloak does not become ready | Check the Keycloak resource conditions, database Service name, generated Secret keys, pod events, and Keycloak logs. |
| Browser cannot load `auth.localhost:8080` | Check Keycloak ingress, Traefik pod, Service endpoints, and the k3d `8080:80` mapping. |
| Login returns to an error page or token validation fails | Confirm hostname/scheme/port and the exact realm issuer and client redirect URI. |

## Related technology

- [Local Kubernetes concepts](../technology/local-kubernetes.md)
- [CloudNativePG, PostgreSQL, Keycloak, and OIDC](../technology/identity-and-database.md)
- [Local cluster setup](01-local-cluster.md)
