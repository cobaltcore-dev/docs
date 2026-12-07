---
title: Hypervisor
order: 10
outline: deep
---

# Hypervisor

::: tip Source Code
[github.com/cobaltcore-dev/openstack-hypervisor-operator](https://github.com/cobaltcore-dev/openstack-hypervisor-operator)
:::

The hypervisor is the bare metal node that runs virtual machines. CobaltCore manages hypervisors through a set of Kubernetes operators and containerized agents that handle configuration, health reporting, and VM lifecycle - without requiring direct access to the node.

## Component stack

Each hypervisor node runs the following components on top of GardenLinux:

```mermaid
block-beta
    columns 1
    block:vms
        columns 3
        vm ["Virtual Machine 1"]
        vm2 ["Virtual Machine 2"]
    end
    libvirt ["LibVirt"]
    block:containers
        columns 3
        kvm ["Node Agent"]
        nova ["Nova Agent"]
        neutron ["Neutron Agent"]
        ha ["HA Agent"]
    end
    block:os
        gl ["GardenLinux"]
    end
    hv ["Hypervisor Baremetal Node"]
```

| Agent | Role |
|---|---|
| **Node Agent** | Manages node lifecycle and exposes hardware state to Kubernetes |
| **Nova Agent** | Handles compute scheduling and VM creation via libvirt |
| **Neutron Agent** | Manages VM network interfaces via OVN/OVS |
| **HA Agent** | Monitors libvirt events and reports telemetry to the HA Service |

## Interactions

Components communicate through Unix domain sockets or TCP. Key system dependencies:

```mermaid
flowchart LR
  subgraph agents ["Containerized Agents"]
    direction TB
    kvm["KVM Node Agent"]
    nova["Nova Agent"]
    neutron["Neutron Agent"]
    ha["HA Agent"]
    logs["Logs Collector"]
  end

  subgraph host ["Host Facilities"]
    direction TB
    libvirt["LibVirt"]
    systemd["systemd"]
    os_vif["os_vif"]
    network["Networking<br/>(iptables / OVS)"]
    journal["Journald"]
    vms["Virtual Machines"]
  end

  kvm -- accesses --> libvirt
  kvm -- accesses --> systemd
  nova -- manages compute --> libvirt
  nova -- plugs interfaces --> os_vif
  os_vif -- configures --> network
  neutron -- manages networking --> network
  ha -- ensures reliability --> libvirt
  logs -- collects logs --> journal
  libvirt -- runs --> vms
```

## KVM Node Agent

::: tip Source Code
[github.com/cobaltcore-dev/kvm-node-agent](https://github.com/cobaltcore-dev/kvm-node-agent)
:::

The Node Agent runs on each hypervisor and exposes the node's hardware state and VM inventory to the Kubernetes API through two CRDs:

### `hypervisors.kvm.cobaltcore.dev`

Represents a hypervisor node. Tracks hardware model, CPU/memory topology, GardenLinux version, running VMs, and systemd service status.

```shell
$ kubectl get hypervisors.kvm.cobaltcore.dev
NAME            NODE            VERSION               INSTANCES   HARDWARE               KERNEL          AGE
node001-bb234   node001-bb234   Garden Linux 1933.0   11          PowerEdge R860         6.12.38-amd64   4d8h
node006-bb123   node006-bb123   Garden Linux 1933.0   0           ProLiant DL560 Gen11   6.12.38-amd64   27h
```

See the full spec for details.

### `migrations.kvm.cobaltcore.dev`

Tracks live migration operations between hypervisors - source, destination, progress (data transferred, memory iteration, elapsed time).

```shell
$ kubectl get migrations.kvm.cobaltcore.dev
NAME                                   ORIGIN          DESTINATION     TYPE        OPERATION       STARTED   ELAPSED     DATA TOTAL
12e479eb-6bef-4fdb-bfdc-0388df68bed9   node002-bb086   node008-bb086   completed   migration_in    74d       2.755s      4.0 GiB
1552e60a-bdba-4850-84da-07dd635bce2c   node006-bb086   node003-bb087   completed   migration_out   22d       35.078s     64.0 GiB
```

See the full spec for details.

## KVM HA Agent

::: tip Source Code
[github.com/cobaltcore-dev/kvm-ha-agent](https://github.com/cobaltcore-dev/kvm-ha-agent)
:::

The HA Agent subscribes to libvirt domain events and periodically reports instance state and host uptime to the central [HA Service](/compute/ha-service). The HA Service uses this telemetry to detect unhealthy nodes and trigger evacuation.

```mermaid
graph TB;
    subgraph controlplane [Control Plane]
    kvm_ha_service(KVM HA Service)
    end

    subgraph host [Hypervisor Node]
    subgraph kvm_ha_agent [KVM HA Agent]
    libvirt_events(Libvirt events);
    libvirt_events ---> |reports to|kvm_ha_service;
    libvirt_instances(Libvirt instances);
    libvirt_instances ---> |reports to|kvm_ha_service;
    uptime(Uptime);
    uptime ---> |reports to|kvm_ha_service;
    end
    end
```

Monitored libvirt events include: lifecycle changes, reboots, watchdog triggers, I/O errors, control errors, agent lifecycle, and memory failures.
