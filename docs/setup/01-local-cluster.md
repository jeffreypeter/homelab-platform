# 1. Local Kubernetes cluster

This first stage creates one local k3s cluster inside Docker. It gives us a working Kubernetes API to learn against before adding application services.

For the full macOS and Windows/WSL walkthrough, start at [full-local-setup.md](full-local-setup.md).

## What runs

- **Docker** runs the containers that make up the local environment.
- **k3d** creates and manages a Kubernetes cluster by running **k3s** nodes in Docker containers.
- **k3s** is a lightweight, certified Kubernetes distribution. In this one-server cluster it uses its default embedded **SQLite** datastore for Kubernetes API state.
- **kubectl** is the command-line client used to ask the Kubernetes API to create resources and inspect their status.
- **Traefik** is installed by k3s by default. In a later stage, it will route browser requests to applications in the cluster.

The SQLite datastore is part of the k3s server node. It stores Kubernetes objects such as namespaces, deployments, and Secrets. It does not store the files inside application databases or persistent volumes. If the k3d cluster is deleted, its Kubernetes state is deleted too.

## Requirements

Install and start Docker Desktop. Then install k3d and kubectl. On macOS with Homebrew:

```sh
brew install k3d kubectl
```

Check that Docker is running and the tools are available:

```sh
docker version
k3d version
kubectl version --client
```

## Create the cluster

From the repository root:

```sh
k3d cluster create --config local-cluster/k3d-config.yaml
```

This creates a cluster named `lab` from the configuration. Its Kubernetes API is exposed only on `127.0.0.1:6550`, so it is reachable from this Mac and not directly from the network. Port `8080` on the Mac forwards to port `80` on the k3d load balancer; later, Traefik can use that route for local web applications.

The cluster uses k3s's default SQLite datastore. There is no separate PostgreSQL server for Kubernetes state, and no datastore password or k3s token needs to be prepared for this initial local stage.

## Check the result

```sh
kubectl config current-context
kubectl get nodes
kubectl get pods -A
```

The current context should be `k3d-lab`. The single node should become `Ready`; system pods may take a short time to start. `-A` asks kubectl to show pods in all namespaces, including system components.

## The pods in this cluster

At the first startup, the cluster had one `Ready` node, `k3d-lab-server-0`. The following system pods were present in the `kube-system` namespace. Pod suffixes are generated and can change after a restart or upgrade; use the workload name, not the full pod name, when looking them up.

| Pod or workload | What it does | What to expect |
|---|---|---|
| `coredns` | Answers DNS lookups made by workloads inside Kubernetes. Services get stable DNS names, so apps can find each other without hard-coding pod IPs. | Usually stays `Running`. |
| `local-path-provisioner` | Creates node-local persistent volumes when a workload requests storage. | `Running` means the provisioner is available; it does not mean an app has requested a volume. Data remains tied to this local cluster/node and is not a backup. |
| `metrics-server` | Collects resource usage from nodes and pods for Kubernetes metrics APIs. | Enables commands such as `kubectl top nodes` after it has started. |
| `traefik` | The ingress controller bundled by k3s. It watches routing resources and sends HTTP requests to the matching Kubernetes Service. | `Running` means the controller is up; no application route exists until we create one. |
| `svclb-traefik-*` | A k3s ServiceLB pod that makes Traefik's Service reachable through the k3d node/load-balancer port mapping. | The pod can show more than one ready container because ServiceLB creates a container for each exposed service port. |
| `helm-install-traefik-crd-*`, `helm-install-gateway-api-crd-*` | One-time Helm jobs that install custom resource definitions (CRDs) needed by Traefik and Kubernetes Gateway API integration. | `Completed` is the expected successful state; these are setup jobs, not long-running services. |
| `helm-install-traefik-*` | One-time k3s Helm job that installs Traefik. | It should reach `Completed`; a restart count during first boot can happen while the API and dependencies are becoming ready. Check job events/logs if it remains failing. |

There is no Keycloak or PostgreSQL application pod yet. The system pods above are the cluster's foundation, not workloads we installed for the homelab application.

To see current pods and their owning Kubernetes workload:

```sh
kubectl get pods -n kube-system
kubectl get deployments,daemonsets,jobs -n kube-system
kubectl describe pod POD_NAME -n kube-system
kubectl logs POD_NAME -n kube-system
```

Pods are replaceable runtime instances. A Deployment or DaemonSet describes how Kubernetes should recreate them. `describe` includes recent events, which often explain image pull, scheduling, or readiness problems. A completed setup Job is different: its pod can finish successfully and remain visible until Kubernetes cleans it up.

To stop the cluster while retaining its state:

```sh
k3d cluster stop lab
k3d cluster start lab
```

To delete it and all cluster-local state:

```sh
k3d cluster delete lab
```

Deleting the cluster removes its SQLite datastore and workloads. This is appropriate while learning, but it means any application data stored only in this cluster is lost. Later guides will add persistent database storage and backup procedures before we rely on that data.

## Next

Once this cluster is working and its basic objects make sense, the next stage will add a simple application and explain Kubernetes deployments, services, and persistent storage.

For the underlying concepts, see [the technology guide](../technology/local-kubernetes.md).
