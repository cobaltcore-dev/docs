---
title: Compute
order: 1
---

# Compute

The compute layer runs virtual machines on bare metal nodes using KVM and libvirt. Kubernetes operators manage node lifecycle, health monitoring, and failover.

## Components

| Component | Role |
|---|---|
| [Hypervisor](/compute/hypervisor) | KVM hypervisor managed by the Hypervisor Operator; runs VMs via libvirt |
| [HA Service](/compute/ha-service) | Monitors hypervisor health and triggers evacuation when nodes fail |
| [Maintenance & Eviction](/compute/maintenance) | Safely drains a node by migrating its VMs off before maintenance, updates, or removal |
| [Node Lifecycle](/compute/node-lifecycle) | How a bare-metal server is onboarded as a hypervisor and offboarded cleanly |

Behind these, a handful of operators do the heavy lifting: the **hypervisor-operator** onboards and
offboards nodes into OpenStack, the **kvm-node-agent** runs on each node to report health and validate
hardware, **cortex** acts as Nova's scheduler, and the **maintenance-controller** coordinates safe node
removal. See [Node Lifecycle](/compute/node-lifecycle) for how they fit together, and
[Maintenance & Eviction](/compute/maintenance) for how nodes are safely drained for maintenance.

## How it fits in the stack

The compute layer sits between the platform (IronCore-managed bare metal, Gardener-managed Kubernetes) and OpenStack (Nova scheduler, which places VMs on hypervisors). The Hypervisor Operator connects these: it registers new nodes discovered by IronCore into Nova, and drives the evacuation flow when a node needs to be drained.
