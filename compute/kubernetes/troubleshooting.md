---
tags: [troubleshooting]
lastUpdated: 2026-07-09
pinned: true
published: true
---
# Troubleshooting

Pod status is the cluster's own diagnostic readout. Every phase, condition, and waiting reason is written by a specific component. The *pattern* of failing pods therefore tells you which component to suspect, before you run a second command.

## Method

The distribution of failures matters more than any single pod. One pod failing is an application problem; every pod on one node is that node; every new pod cluster-wide is a control-plane component. Read the shape first.

| Probe | Cost | What it buys you |
| --- | --- | --- |
| `kubectl get pods -A -o wide` | one call | Statuses, restart counts, and node placement in one view. The failure distribution names the suspect |
| `kubectl get nodes` | one call | Node conditions: Ready, MemoryPressure, DiskPressure. Splits node from control-plane causes |
| `kubectl get events -A --sort-by=.lastTimestamp` | one call | What the components themselves are complaining about, newest last |
| `kubectl describe pod` | one call | The event trail for one pod: scheduling, pulling, mounting, starting |
| `kubectl logs --previous` | one call | Why the last container died, not the current one's startup |
| `kubectl -n kube-system get pods` | one call | Are the components themselves healthy where they run as pods |
| Node access (`journalctl -u kubelet`), restarts, deletes | interactive or disruptive | Last. Deleting a pod destroys the evidence |

Habits:

**Read the distribution before the instance**
`-o wide` exists so you can see whether failures cluster by node, by workload, or by age. That grouping is the diagnosis.

**Silence is a symptom**
A Pending pod with FailedScheduling events means the scheduler is alive and refusing. A Pending pod with no events means nothing is even looking at it. Absent events implicate the component that should have written them.

**Ask what changed**
Upgrades, certificate rotations, node pool changes, network policy edits. Component failures rarely happen spontaneously.

## Where do failures land?

```mermaid
flowchart TD
    A([Pods misbehaving]) --> B{Failure distribution}
    B -->|One workload only| W[Workload level]
    B -->|Every pod on one node| K[Kubelet and node]
    B -->|All NEW pods, existing fine| S{Pending with events?}
    S -->|Silent| SC[Scheduling]
    S -->|FailedScheduling noise| K2[Capacity, taints, affinity]
    B -->|Cluster-wide Unknown or stale| CP[Control plane]
    B -->|Running pods, service unreachable| N[Networking]
    B -->|Desired state ignored| CM[Controllers]
```

## Scheduling

**Signature: new pods stay Pending; existing pods are untouched.**

The discriminator is the event stream. `FailedScheduling` events mean the scheduler is healthy and the answer is in the message: insufficient CPU or memory, unsatisfied affinity, untolerated taints. No events at all means no scheduler is looking: check the kube-scheduler pods and their leader election.

```bash
kubectl -n kube-system get pods -l component=kube-scheduler
kubectl -n kube-system logs -l component=kube-scheduler --tail=20
```

A scheduler crash-looping on start usually points at its kubeconfig or a control-plane certificate rotation.

## Kubelet and node

**Signature: every pod on one node degrades together; the rest of the cluster is fine.**

Node `NotReady` plus pods flipping to `Unknown` means the kubelet stopped posting status. Pods stuck `Terminating` on one node mean the kubelet or container runtime cannot complete the kill. `Evicted` pods mean the kubelet is healthy and shedding load under Memory or DiskPressure; read the node conditions, not the pod.

```bash
kubectl describe node <node> | sed -n '/Conditions:/,/Addresses:/p'
journalctl -u kubelet --since -15m
```

The kubelet-vs-runtime split: a kubelet log showing PLEG or runtime errors means the container runtime is wedged underneath a healthy kubelet. Restarting the runtime beats rebooting the node.

## Control plane

**Signature: the whole cluster goes stale at once.** All nodes NotReady simultaneously, every pod Unknown, `kubectl` slow or timing out, watches not updating.

Kubelets on every node cannot all fail at once; the component they all report to can. API server first, then what the API server depends on:

- **API server down or overloaded**: `kubectl` latency and 5xx responses. Check its pods or systemd unit, and its certificates. Mass NotReady right after a cert expiry date is not a coincidence.
- **etcd quorum lost**: the API server runs but behaves read-only; writes hang, `kubectl get` works while `kubectl apply` times out. Check etcd member health before touching anything: a quorum-down etcd punishes improvisation.
- **Leader-election flapping** in scheduler and controller-manager logs is a symptom of API server or etcd latency, not of those components.

## Controllers

**Signature: the cluster accepts your intent and then nothing happens.**

Each of these is a controller inside kube-controller-manager failing to reconcile:

- A Deployment that creates no ReplicaSet.
- A ReplicaSet that creates no pods.
- A Service whose EndpointSlices never update.
- Jobs that never spawn pods.
- Terminated nodes whose pods are never rescheduled.

```bash
kubectl -n kube-system logs -l component=kube-controller-manager --tail=30
kubectl get deploy,rs,pods -l app=<name>   # find WHERE the chain stops
```

The chain tells you the layer: intent present but no child object means the controller that makes that child is the failure.

## Networking

**Signature: pods Running and Ready, traffic failing.**

Three components own three failure shapes:

- **CNI**: pods stuck `ContainerCreating` with `FailedCreatePodSandBox` or no IP assigned. The CNI daemonset on that node is the suspect; IP pool exhaustion is the classic cause on cloud CNIs.
- **kube-proxy**: Service ClusterIP unreachable while pod IPs answer directly. Compare `curl <pod-ip>` against `curl <cluster-ip>` from inside the cluster; if only the second fails, the proxy rules on that node are stale.
- **CoreDNS**: name resolution fails while IP connectivity works. `nslookup kubernetes.default` from a debug pod; check CoreDNS pods and their upstream config before blaming the app.

Endpoints deserve one check before all three. An empty EndpointSlice means no backend matched the selector, or none passed readiness. That's a workload problem wearing a networking costume.

## Workload level

**Signature: one workload misbehaves; the platform is fine.** These statuses name application and configuration causes, not component failure:

| Status | Meaning | First probe |
| --- | --- | --- |
| `ImagePullBackOff` | Registry, tag, credentials, or egress | `kubectl describe pod`: the pull error is verbatim |
| `CrashLoopBackOff` | The app starts and dies; the kubelet restarting it is working correctly | `kubectl logs --previous` |
| `OOMKilled` (exit 137) | Container exceeded its memory limit | Raise the limit or fix the leak; check for limit-vs-request confusion |
| `CreateContainerConfigError` | Referenced ConfigMap or Secret missing | `kubectl describe pod` names the missing object |
| `Completed` restarts | A Deployment running a batch process that exits zero | Wrong workload kind: use a Job |

> [!tip] The senior tell
> `CrashLoopBackOff` is the most misread status in Kubernetes: it reports the kubelet doing its job. The diagnosis is always in `logs --previous`, never in the restart behaviour.
