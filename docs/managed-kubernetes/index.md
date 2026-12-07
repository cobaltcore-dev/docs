---
title: Managed Kubernetes
order: 1
outline: deep
---

# Managed Kubernetes

CobaltCore runs its workloads on Kubernetes clusters that are themselves managed by
[Gardener](https://gardener.cloud/), an open-source "Kubernetes-as-a-Service" project.
Instead of hand-building clusters, you describe the cluster you want and Gardener provisions it,
upgrades it, and keeps it healthy - on top of the bare metal that the
[Bare Metal](/bare-metal/) layer hands over.

Think of it as three nested roles:

```mermaid
graph TD
  garden["Garden cluster<br/>(runs the Gardener API)"]
  seed["Seed cluster<br/>(hosts shoot control planes)"]
  shoot["Shoot cluster<br/>(your workload cluster: compute, storage, ...)"]

  garden -- "schedules shoots onto seeds" --> seed
  seed -- "runs etcd + API server for" --> shoot
```

- **Garden cluster** - runs the Gardener API server. You talk to it to create and configure clusters.
- **Seed cluster** - hosts the control planes (etcd, API server, controllers) of the clusters it manages, so those clusters don't each need their own dedicated control-plane machines.
- **Shoot cluster** - the actual workload cluster. In CobaltCore, shoots are things like the compute clusters that run hypervisors, or storage clusters.

## Core concepts

| Concept | What it is |
|---|---|
| **Shoot** | A workload Kubernetes cluster. You configure a `Shoot` resource (worker pools, networking, maintenance windows) and Gardener builds and maintains the cluster to match. |
| **Seed** | A cluster registered to host other clusters' control planes. |
| **Garden cluster** | Where the Gardener API runs and all shoots and seeds are managed. |
| **CloudProfile** | The menu of available machine types, OS images, and regions a shoot can pick from. |
| **Gardenlet** | The agent running on each seed that reconciles the shoots it hosts. |

## Gardener components

These run in the `garden` namespace of the garden cluster:

| Component | Role |
|---|---|
| **gardener-apiserver** | Serves the Gardener API (`Shoot`, `Seed`, `CloudProfile`, `Project`). |
| **gardener-controller-manager** | Manages projects, quotas, secrets, and seed certificates. |
| **gardener-scheduler** | Picks which seed each new shoot lands on. |
| **gardener-admission-controller** | Validates and mutates Gardener API resources. |
| **gardenlet** | Runs on each seed and reconciles shoot control planes. |

## Turning bare metal into Kubernetes

Gardener doesn't know how to talk to bare metal on its own. A set of provider operators bridge Gardener
to the [Bare Metal](/bare-metal/) layer, so a `Shoot` worker pool becomes real servers:

| Operator | Role |
|---|---|
| [gardener-extension-provider-ironcore-metal](https://github.com/ironcore-dev/gardener-extension-provider-ironcore-metal) | Teaches Gardener about the bare-metal provider; wires the CCM and MCM into each shoot's control plane. |
| [cloud-provider-metal](https://github.com/ironcore-dev/cloud-provider-metal) (CCM) | Cloud Controller Manager. Syncs labels and addresses between the Kubernetes `Node` and the underlying server, and propagates maintenance state. |
| [machine-controller-manager](https://github.com/gardener/machine-controller-manager) (MCM) | Manages the machine lifecycle - creates and deletes `Machine` objects, handles rolling updates and health checks. |
| [machine-controller-manager-provider-ironcore-metal](https://github.com/ironcore-dev/machine-controller-manager-provider-ironcore-metal) | Translates each `Machine` into a server claim and an IP claim against the bare-metal layer. |
| [cloud-profile-sync](https://github.com/cobaltcore-dev/cloud-profile-sync) | Keeps the `CloudProfile` (regions, machine types, images) up to date. |
| [cluster-api-provider-ironcore-metal](https://github.com/ironcore-dev/cluster-api-provider-ironcore-metal) | Provisions the base runtime clusters on bare metal via the metal API. |

## See also

- [Bare Metal](/bare-metal/) - how physical servers are discovered and provisioned.
- [Compute - Node Lifecycle](/compute/node-lifecycle) - how a provisioned node becomes an OpenStack hypervisor.
