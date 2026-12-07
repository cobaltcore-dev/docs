---
title: Maintenance & Eviction
order: 25
outline: deep
---

# Maintenance & Eviction

::: tip Source Code
[github.com/cobaltcore-dev/maintenance-controller](https://github.com/cobaltcore-dev/maintenance-controller)
:::

When a compute node needs work - a hardware repair, an OS or kubelet update, or a full decommission -
CobaltCore takes it out of service without dropping any workloads. It does this by moving every VM off
the node *first*, then handing the empty node over for maintenance, and finally bringing it back (or
deleting it). A set of operators drives this handshake across several clusters.

::: info Eviction vs. evacuation
These two words sound alike but mean different things:

- **Eviction** (this page) is *planned*. VMs are migrated off a healthy node before maintenance -
  **live migration** for running VMs (no downtime), **cold migration** for stopped ones. Nothing is lost.
- **Evacuation** is *unplanned*. After a node fails or goes unreachable, VMs are **rebuilt** on other
  hosts, which can lose in-memory state. That path is handled by the [HA Service](/compute/ha-service).
:::

## Components involved

| Component | Where it runs | Purpose |
|---|---|---|
| [maintenance-controller](https://github.com/cobaltcore-dev/maintenance-controller) | Compute cluster | Orchestrates the maintenance state machine and rate limiting. |
| [hypervisor-operator](https://github.com/cobaltcore-dev/openstack-hypervisor-operator) | Compute cluster | Disables nova-compute and evicts VMs (live/cold migration). |
| [cloud-provider-metal](https://github.com/ironcore-dev/cloud-provider-metal) (CCM) | Management cluster | Syncs maintenance labels between the server resources and the Kubernetes `Node`. |
| [metal-operator](https://github.com/ironcore-dev/metal-operator) | Runtime / metal-API cluster | Drives bare-metal server lifecycle and raises hardware maintenance requests. |
| [machine-controller-manager](https://github.com/gardener/machine-controller-manager) (MCM) | Management cluster | Manages the node lifecycle, in-place updates, and machine deletion. |

### How the clusters line up

```mermaid
graph TD
  subgraph metal ["Runtime / metal-API cluster"]
    mo["metal-operator<br/>manages Server, ServerClaim,<br/>raises maintenance requests"]
  end

  subgraph mgmt ["Management cluster"]
    ccm["cloud-provider-metal (CCM)<br/>syncs maintenance labels to/from Nodes"]
    mcm["machine-controller-manager<br/>node lifecycle, in-place updates"]
  end

  subgraph cc ["Compute cluster"]
    mc["maintenance-controller<br/>runs the maintenance state machine"]
    ho["hypervisor-operator<br/>disables nova-compute, evicts VMs"]
    hv["Hypervisor resource<br/>tracks state and conditions"]
  end

  mo -- "labels synced via CCM" --> ccm
  ccm -- "maintenance labels" --> mc
  mcm -- "controls node lifecycle" --> mc
  mc -- "sets spec.maintenance" --> hv
  hv --> ho
```

## The eviction mechanism

The **hypervisor-operator** does the actual VM eviction. It watches the `Hypervisor` resource and reacts
to its `spec.maintenance` field.

### Maintenance modes

| `spec.maintenance` | Meaning |
|---|---|
| `""` (empty) | Normal operation - nova-compute enabled, node accepts VMs. |
| `auto` | Automatic maintenance - disable the service and evict VMs. |
| `manual` | Same as `auto`, but requires a maintenance reason to be set. |
| `termination` | Node is being deleted - evict VMs and offboard from Nova entirely. |

### Eviction flow

```mermaid
graph TD
  start["spec.maintenance = auto"]
  disable["Disable the nova-compute service<br/>(no new VMs scheduled here)"]
  create["Create an Eviction resource<br/>condition Evicting = True"]
  migrate["Live-migrate running VMs,<br/>cold-migrate stopped VMs"]
  done["All VMs gone<br/>condition Evicting = False"]

  start --> disable --> create --> migrate --> done
```

### Key conditions on the Hypervisor resource

| Condition | Status | Meaning |
|---|---|---|
| `Evicting` | `True` | VM migration is in progress. |
| `Evicting` | `False` | All VMs evicted (or none were running). |
| `Offboarded` | `True` | Compute service removed from Nova (termination only). |

## The orchestrator

The **maintenance-controller** decides *when* a node may enter maintenance. It is a Kubernetes
controller that reconciles `Node` objects on a fixed interval (every few seconds by default). On each
cycle, for every node and every active profile, it:

1. Evaluates **checks** - boolean expressions that query node state (labels, conditions, external systems).
2. If all checks for a transition pass, runs the **triggers** - actions such as setting a label or
   modifying the `Hypervisor` resource.
3. Moves the node to the next state.

Because checks run on every cycle rather than on events, the controller continuously re-evaluates
whether a transition should happen.

**The vocabulary:**

- **Profile** - a named maintenance workflow (hardware maintenance, in-place update, decommission).
  Several profiles can be active on the same node at once, each tracking its own state.
- **Check** - a plugin that returns true/false. Checks combine with boolean logic (`&&`, `||`, `!`).
- **Trigger** - a plugin that performs an action when a transition fires.
- **Transition** - a rule: if these checks pass, run these triggers, then move to the next state.

### Maintenance state machine

Every tracked node moves through three states, then back to the start:

```mermaid
graph LR
  op["operational<br/>VMs running"]
  req["maintenance-required<br/>hypervisor in maintenance mode,<br/>VMs being evicted"]
  inm["in-maintenance<br/>VMs gone, work in progress"]

  op --> req --> inm --> op
```

In the current configuration a node always returns directly to `operational` once the work is done.

### Rate-limiting controls

These checks gate the `operational` -> `maintenance-required` transition so the cloud never pulls too
many nodes at once:

| Check | Type | What it limits |
|---|---|---|
| Stagger | `stagger` | Only one node may enter maintenance every N seconds. |
| Concurrent maintenance | `maxMaintenance` | Caps how many nodes are in maintenance per worker group. |
| Pending maintenance | `maxMaintenance` | Caps how many nodes sit in `maintenance-required` per worker group. |
| Time window | `timeWindow` | Only allows transitions during permitted hours/days (e.g. a change freeze). |

## Maintenance flows

The same eviction mechanism serves all three scenarios below - only the trigger and the final action
differ.

### Flow 1: Hardware maintenance

The metal layer needs to work on the physical server (firmware, disk replacement, BIOS).

```mermaid
graph TD
  req["metal-operator requests maintenance<br/>sets maintenance-needed on the server"]
  sync1["CCM syncs the label to the Node"]
  gate["maintenance-controller (if checks pass):<br/>sets spec.maintenance = auto,<br/>state -> maintenance-required"]
  evict["hypervisor-operator:<br/>disables nova-compute, evicts VMs,<br/>sets Evicting = False when done"]
  approve["maintenance-controller sees Evicting = False:<br/>sets maintenance-approved on the Node,<br/>state -> in-maintenance"]
  sync2["CCM syncs maintenance-approved back to the server"]
  work["metal-operator performs the hardware work,<br/>then clears maintenance-needed"]
  back["maintenance-controller sees the label cleared:<br/>clears spec.maintenance, state -> operational;<br/>hypervisor-operator re-enables nova-compute"]

  req --> sync1 --> gate --> evict --> approve --> sync2 --> work --> back
```

### Flow 2: In-place OS / kubelet update

The machine-controller-manager is rolling out a worker update (OS image or kubelet version) in place,
without replacing the node.

```mermaid
graph TD
  cand["MCM marks the node as an update candidate"]
  gate["maintenance-controller sees the candidate label:<br/>sets spec.maintenance = auto,<br/>state -> maintenance-required"]
  evict["hypervisor-operator:<br/>disables nova-compute, evicts VMs,<br/>sets Evicting = False"]
  sel["maintenance-controller sees Evicting = False:<br/>marks the node update-selected,<br/>state -> in-maintenance"]
  update["MCM drains the node (Kubernetes pods)<br/>and performs the in-place update,<br/>then clears the candidate label"]
  back["maintenance-controller sees the label cleared:<br/>clears spec.maintenance, state -> operational"]

  cand --> gate --> evict --> sel --> update --> back
```

::: info Two different "drains"
MCM's drain is **Kubernetes pod eviction** - it cordons the node and evicts pods like nova-compute and
the neutron agent. That is separate from the hypervisor-operator's **VM eviction** (OpenStack live/cold
migration). The VM eviction happens first, while the node is in `maintenance-required`; the pod drain
only happens afterwards, once the node is marked update-selected.
:::

### Flow 3: Decommissioning

The node is being deleted - scaled down, replaced, or removed after failing a health check.

```mermaid
graph TD
  term["MCM begins deletion:<br/>marks the Node Terminating"]
  fin["maintenance-controller:<br/>adds a decommission finalizer,<br/>sets spec.maintenance = termination,<br/>state -> maintenance-required"]
  off["hypervisor-operator (termination mode):<br/>disables nova-compute, evicts all VMs,<br/>drains agent pods, deletes the compute service,<br/>cleans up Placement, sets Offboarded = True"]
  rel["maintenance-controller sees Offboarded = True:<br/>removes the finalizer"]
  del["MCM deletes the Node and Machine;<br/>the server is released and wiped for reuse"]

  term --> fin --> off --> rel --> del
```

## Observability & troubleshooting

### Labels and annotations on the Node

| Label / annotation | Set by | Meaning |
|---|---|---|
| `metal.ironcore.dev/maintenance-needed` | CCM (from the server) | Hardware maintenance has been requested. |
| `metal.ironcore.dev/maintenance-approved` | maintenance-controller | VMs are evicted; maintenance may proceed. |
| update-candidate label | MCM | The node is a candidate for an in-place update. |
| update-selected label | maintenance-controller | VMs evicted; the node is cleared for the update. |
| maintenance-state label | maintenance-controller | Current maintenance state (informational). |
| maintenance-profile label | maintenance-controller | Which profiles are active on this node. |
| maintenance-data annotation | maintenance-controller | JSON: per-profile state, transition times, history. |

### Useful commands

```shell
# Inspect a hypervisor's maintenance state and conditions
kubectl get hypervisor <node-name> -o yaml
# look at: spec.maintenance ("", auto, manual, termination)
#          status.conditions: Evicting / Offboarded / Ready

# Check the eviction progress for a node
kubectl get eviction <node-name> -o yaml
kubectl get eviction <node-name> -o jsonpath='{.status.outstandingInstances}'

# Tail the controller logs
kubectl -n <namespace> logs deployment/maintenance-controller
kubectl -n <namespace> logs deployment/hypervisor-operator-controller-manager
```

### Common issues

| Symptom | Likely cause | What to check |
|---|---|---|
| Node stuck in `maintenance-required` | VMs are not being evicted | Eviction resource status, hypervisor-operator logs. |
| Node stuck in `maintenance-required` | Rate limit not yet satisfied | Other nodes in maintenance, the `maxMaintenance` caps. |
| Node stuck in `operational` | A gating check is failing | The stagger lease, the time window, maintenance-controller logs. |
| VMs not migrating | No healthy target host | Nova compute service list and available capacity. |
| Node won't return to `operational` | Trigger label still present | Whether `maintenance-needed` or the update-candidate label is still set. |

## Configuration reference

The maintenance-controller reads its profiles and checks from a ConfigMap. The shape of the tuning knobs:

```yaml
intervals:
  requeue: 5s                 # how often the controller re-evaluates each node

instances:
  check:
    - type: stagger
      name: check_stagger
      config:
        duration: 20s         # minimum gap between node evictions

    - type: maxMaintenance
      name: count_in_maintenance
      config:
        max: 10               # max nodes in maintenance per worker group
        groupBy:
          - "<worker-group-label>"
        skipAfter: 96h        # stop counting nodes stuck longer than this

    - type: timeWindow
      name: check_time
      config:
        start: "00:00"
        end: "23:59"
        weekdays: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]
        exclude: ["<change-freeze-dates>"]
```

## See also

- [Compute - Node Lifecycle](/compute/node-lifecycle) - how a node is onboarded and offboarded.
- [Compute - HA Service](/compute/ha-service) - unplanned evacuation when a node fails.
- [Compute - Hypervisor](/compute/hypervisor) - what runs on a hypervisor node.
- [Bare Metal](/bare-metal/) - server discovery, provisioning, and hardware maintenance.
