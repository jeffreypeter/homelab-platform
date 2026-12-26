# Local Kubernetes concepts

This guide explains the tools in the first project stage and how they fit together. The command sequence is in [the local cluster guide](../setup/01-local-cluster.md).

## Kubernetes and k3s

**Kubernetes** is a system for running and coordinating containerized workloads. You submit objects describing the desired state—such as how many copies of an application should run—and Kubernetes controllers repeatedly reconcile the running cluster toward that state.

**k3s** is a lightweight Kubernetes distribution. It includes the Kubernetes control plane and useful default components such as Traefik, a cluster DNS service, and a local-path storage provisioner. k3s is the Kubernetes implementation used in this project; it is not a different API for application manifests.

In this initial setup there is one k3s server node. A **node** is a machine that runs Kubernetes components and workloads. The server node runs the control plane, which includes the API server and controllers, as well as the datastore for cluster state.

## k3d and Docker

**Docker** provides the container runtime and networking used by this local environment. **k3d** is a tool that creates k3s clusters using Docker containers as their nodes. This makes the Linux-based k3s node practical on a macOS workstation without installing k3s directly on macOS.

The `local-cluster/k3d-config.yaml` file describes the cluster name, k3s image, API port binding, and host-to-load-balancer port mapping. The API binding uses loopback (`127.0.0.1`) to keep local cluster administration on this machine. The `8080:80` mapping is for future HTTP ingress traffic; port 8080 on the host reaches port 80 on the cluster load balancer.

## Cluster state and SQLite

Kubernetes needs a datastore for its own API objects. k3s defaults to an embedded SQLite database for a single-server cluster. **Embedded** means the datastore is managed as part of the k3s server node rather than as a separate database service.

This SQLite database contains Kubernetes state: for example, the declaration that a Deployment should have two pods, or a Secret object. It is distinct from the data stored by an application such as Keycloak. Deleting the k3d cluster deletes the node and its local datastore, so this first stage is disposable.

SQLite is a good fit for one local server node. It is not the datastore used for a multi-server k3s high-availability control plane; that path uses embedded etcd or a supported external datastore. A later Linux stage can introduce those choices when there is a concrete need to learn them.

## kubectl and the API

**kubectl** is a client for the Kubernetes API. The `k3d cluster create` command configures a kubeconfig context named `k3d-lab`, which tells kubectl which API endpoint and credentials to use. `kubectl get nodes` reads node status from that API; `kubectl get pods -A` lists pods across namespaces. A successful `kubectl apply` means the API accepted a desired-state object, not necessarily that every resulting container is ready.

## Traefik and future browser traffic

**Traefik** is the ingress controller packaged by default with k3s. An ingress controller watches routing objects and sends incoming HTTP requests to the matching Kubernetes Service. A Service provides a stable in-cluster address for a changing set of pods.

At this stage, the host port mapping is present, but no application route has been installed. In a later stage, we will add an application and an ingress rule, then follow a request from the browser through the k3d load balancer and Traefik to the application Service and pod.

## What the initial system pods do

The cluster's initial pods are created by k3s and its packaged components. `coredns` provides in-cluster DNS; the local-path provisioner fulfills persistent-volume requests with node-local storage; and `metrics-server` exposes current resource metrics to the Kubernetes metrics API. Traefik handles ingress routing, while k3s ServiceLB publishes Traefik's service port through the cluster node. These components complement one another: for example, Traefik routes to a Service, the Service selects application pods, and CoreDNS lets pods resolve the Service name.

k3s installs some components through Helm jobs. The `helm-install-*` pods are temporary setup jobs: successful jobs show `Completed`, while the installed controllers (such as Traefik) continue running in Deployment pods. `kubectl get deployments,daemonsets,jobs -n kube-system` helps distinguish long-running controllers from the jobs that installed them. See [the local cluster guide's pod reference](../setup/01-local-cluster.md#the-pods-in-this-cluster) for the current observed components and troubleshooting commands.

The local-path provisioner's volumes are local to the node. They are useful for practice but do not provide replication or independent backup. Deleting the k3d node can delete the data stored there, so a persistent volume should not be mistaken for a backup or high-availability storage system.

## Local versus production use

Loopback-only ports and disposable single-node storage keep this first setup local and easy to reset. They do not provide high availability, external backups, encrypted ingress, or durable application data. The Linux VM stage will introduce those operational concerns progressively. Rancher Manager is a cluster-management application that runs on Kubernetes; it can be added after the basic cluster lifecycle is familiar.
