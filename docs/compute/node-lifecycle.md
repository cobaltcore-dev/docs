---
title: Node Lifecycle
order: 30
outline: deep
---

# Node Lifecycle

A compute node starts life as a bare-metal server and ends up as an OpenStack hypervisor running
customer VMs - and the whole round trip is automated. This page walks through how a server joins the
cloud (**onboarding**) and how it leaves cleanly without dropping any workloads (**offboarding**).

Several operators across a few clusters cooperate to make this happen. Where they run:

| Cluster role | What it does |
|---|---|
| **Runtime cluster** | Owns the bare-metal tooling (discovery, PXE boot, BIOS). |
| **Metal-API cluster** | Holds the bare-metal state as Kubernetes resources (`Server`, `ServerClaim`). |
| **Management cluster** | Gardener seed; runs the machine lifecycle controllers for the compute cluster. |
| **Compute cluster** | Where the node actually joins and runs VMs as an OpenStack hypervisor. |

The operators that drive the compute side:

| Operator | Role |
|---|---|
| [hypervisor-operator](https://github.com/cobaltcore-dev/openstack-hypervisor-operator) | Onboards and offboards nodes into OpenStack - registers the compute service, manages Nova aggregates and Placement, and drives VM eviction. |
| [kvm-node-agent](https://github.com/cobaltcore-dev/kvm-node-agent) | Per-node agent; validates BIOS, monitors health, handles emergency evacuation. |
| [cortex](https://github.com/cobaltcore-dev/cortex) | Nova external scheduler - decides which hypervisor a VM lands on. |
| [maintenance-controller](https://github.com/cobaltcore-dev/maintenance-controller) | Coordinates node maintenance and the safe termination handshake. |
| [libvirt-kubernetes-exporter](https://github.com/cobaltcore-dev/libvirt-kubernetes-exporter) | Exposes VM placement as Kubernetes resources (alpha). |

## Onboarding

When a new server powers on, it travels from "unknown hardware" to "hypervisor ready for VMs":

```mermaid
graph TD
  subgraph bm ["Bare Metal (runtime + metal-API clusters)"]
    pxe["Server powers on, PXE boot"]
    discover["metal-operator discovers the server<br/>via its BMC, configures BIOS"]
    available["Server is Available"]
    claim["A ServerClaim binds the server,<br/>which is provisioned with the OS image"]
    pxe --> discover --> available --> claim
  end

  subgraph mgmt ["Management cluster"]
    machine["machine-controller-manager creates a Machine;<br/>the provider turns it into a ServerClaim + IP claim"]
  end

  subgraph cc ["Compute cluster"]
    join["Node joins the cluster (kubelet registers)"]
    ccm["CCM fills in node addresses and<br/>topology labels (zone, region, instance type)"]
    onboard["hypervisor-operator onboards the node:<br/>registers the Nova compute service,<br/>adds it to aggregates, updates Placement"]
    agent["kvm-node-agent starts: validates BIOS,<br/>monitors health"]
    ready["cortex registers the hypervisor;<br/>node is ready to receive VMs"]
    join --> ccm --> onboard --> agent --> ready
  end

  claim --> machine --> join
```

Step by step:

1. The server PXE-boots and the bare-metal layer discovers it, configures its BIOS, and marks it `Available`.
2. Gardener's machine controller requests a worker; the provider claims a server and an IP against the metal-API.
3. The server is provisioned with the node OS image and joins the compute cluster as a Kubernetes node.
4. The CCM fills in the node's addresses and copies topology labels (zone, region, instance type) down from the server.
5. The hypervisor-operator **onboards** the node into OpenStack: it registers the Nova compute service, adds the host to the right Nova aggregates, and updates the Placement resource provider.
6. The node agent starts up, validates the BIOS, and begins reporting health; cortex registers the hypervisor in the scheduler. The node can now receive VMs.

## Offboarding

Removing a node is the reverse - and the tricky part is getting the running VMs off it *first*, so no
workload is lost. This runs whether the node is being scaled down, replaced, or has failed a health check.

::: tip
The eviction handshake summarized below has a page of its own: see
[Maintenance & Eviction](/compute/maintenance) for the maintenance modes, the state machine, and the
separate flows for hardware maintenance, in-place updates, and decommissioning.
:::

```mermaid
graph TD
  trigger["Trigger: scale-down, failed health check, or manual removal;<br/>machine-controller-manager marks the node Terminating"]

  subgraph cc ["Compute cluster"]
    finalizer["maintenance-controller adds a finalizer and<br/>flags the hypervisor for termination"]
    evict["hypervisor-operator disables nova-compute and evicts VMs:<br/>live-migrates running VMs, cold-migrates stopped ones"]
    offboard["Once empty: taint the node, drain agent pods,<br/>remove the host from Nova aggregates,<br/>delete the compute service, clean up Placement"]
    done["maintenance-controller removes the finalizer"]
    finalizer --> evict --> offboard --> done
  end

  subgraph rest ["Management + metal-API clusters"]
    delete["machine-controller-manager deletes the Node and Machine;<br/>the provider releases the ServerClaim and IP"]
    wipe["metal-operator wipes the server (secure erase);<br/>Server is Available again for reuse"]
    delete --> wipe
  end

  trigger --> finalizer
  done --> delete
```

Step by step:

1. Something marks the node for removal, and the machine controller sets it `Terminating`.
2. The maintenance-controller adds a finalizer so the node can't be deleted yet, and flags the hypervisor for termination.
3. The hypervisor-operator disables the Nova compute service and **evicts** the VMs - live-migrating running ones to other hosts and cold-migrating stopped ones.
4. With the node empty, it's tainted, the remaining agent pods drain, the host is removed from Nova aggregates, the compute service is deleted, and the Placement record is cleaned up.
5. The maintenance-controller removes its finalizer, which frees the machine controller to delete the node and release the server claim.
6. The bare-metal layer securely wipes the server and marks it `Available` - ready to be onboarded again.

## Compute resources

The hypervisor-operator and node agent expose the compute node's state through these custom resources
on the compute cluster:

| Resource | Purpose |
|---|---|
| `Hypervisor` | The OpenStack compute host's state and onboarding condition. |
| `Eviction` | Tracks the VM migrations during an eviction. |
| `LibvirtDomain` | VM placement information (alpha). |

## How state syncs across clusters

The node's identity is split across two clusters - the server lives in the metal-API, the node lives in
the compute cluster - and the CCM keeps them in agreement by copying labels in both directions:

```mermaid
graph LR
  server["Server / ServerClaim<br/>(metal-API cluster)"]
  node["Node<br/>(compute cluster)"]

  server -- "zone, region, instance type,<br/>maintenance-needed" --> node
  node -- "maintenance-approved<br/>(VMs evicted)" --> server
```

| Label | What it does |
|---|---|
| maintenance-needed | Server tells the node that hardware maintenance has been requested. |
| maintenance-approved | Node tells the server it is drained and maintenance can proceed. |
| zone / region | Server sets the node's availability zone and region. |
| instance type | Server sets the node's machine type. |

## See also

- [Compute - Hypervisor](/compute/hypervisor) - what runs on a hypervisor node.
- [Compute - Maintenance & Eviction](/compute/maintenance) - how a node is drained for planned maintenance.
- [Compute - HA Service](/compute/ha-service) - automatic evacuation when a node fails unexpectedly.
- [Bare Metal](/bare-metal/) - server discovery and provisioning.
- [Managed Kubernetes](/managed-kubernetes/) - the Gardener layer that creates the compute cluster.
