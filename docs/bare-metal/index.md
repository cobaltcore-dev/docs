---
title: Bare Metal Management
order: 1
---

# Bare Metal Management

CobaltCore can use different bare metal operators to provision hardware. In the reference implementation, we use the [Metal Operator](https://ironcore.dev/baremetal/) provided by the [IronCore project](https://ironcore.dev/).

## Overview of the Metal Operator

The [Metal Operator](https://ironcore.dev/baremetal/) provides bare metal management and automation designed to deliver a comprehensive solution for managing physical servers in a Kubernetes-native way. It leverages Kubernetes Custom Resource Definitions (CRDs) to represent servers and their configuration as declarative Kubernetes objects, bridging your cloud-native environment with your hardware. It automates:

- **Discovery** - Automatically detect and register bare metal servers.
- **Provisioning** - Deploy and configure servers using Ignition.
- **Day-2 Operations** - Manage BIOS, firmware, and hardware inventory declaratively.
- **3rd Party Integrations** - Seamlessly integrate with existing tools such as vendor-specific management tools.
- **Kubernetes Support** - Run Kubernetes on bare metal servers with support for Cluster API and Gardener.

## Getting Started

Check out the [Metal Operator](https://ironcore.dev/baremetal/) documentation to learn more.

## Provisioning operators

A few operators work together to take a server from "powered on" to "a ready Kubernetes node". The
server announces itself over the network, gets booted into a discovery OS, is recorded as a `Server`
resource, and is later claimed and provisioned when a cluster needs a worker.

```mermaid
sequenceDiagram
    participant S as Server
    participant B as boot-operator
    participant M as metal-operator

    S->>B: PXE boot request
    B-->>S: Boot image + ignition config
    S->>M: Register via BMC
    M->>M: Configure BIOS
    Note over M: Server is Available
    M->>S: Bind ServerClaim, provision OS image
    Note over S: Ready to join a cluster
```

| Operator | Role |
|---|---|
| [metal-operator](https://github.com/ironcore-dev/metal-operator) | Core controller for `Server`, `ServerClaim`, and `BMC` resources; discovers servers, configures BIOS, and drives their lifecycle. |
| [boot-operator](https://github.com/ironcore-dev/boot-operator) | Serves boot images and ignition configs for the PXE boot process. |
| [network-operator](https://github.com/ironcore-dev/network-operator) | Configures switch ports for bare-metal servers via gNMI/OpenConfig. |
| [cloud-provider-metal](https://github.com/ironcore-dev/cloud-provider-metal) (CCM) | Syncs labels and addresses between each Kubernetes `Node` and its server. |
| [machine-controller-manager](https://github.com/gardener/machine-controller-manager) (MCM) | Manages the machine lifecycle; its ironcore-metal provider turns each `Machine` into a `ServerClaim`. |

::: tip
For how a provisioned server becomes an OpenStack hypervisor and back, see
[Compute - Node Lifecycle](/compute/node-lifecycle).
:::
