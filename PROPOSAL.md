# CKA Practice Environments — Proposal

## Goal

Create reproducible, kind-based Kubernetes clusters with intentionally broken or
incomplete configurations that simulate CKA exam scenarios. Each scenario should:

- Stand up in under 2 minutes on any machine with Docker and kind installed
- Present a clear objective (mirroring exam question style)
- Include a verification script that checks the solution
- Cover the five CKA exam domains weighted by importance

---

## CKA Exam Domains (2025/2026 Curriculum)

| Domain | Weight |
|--------|--------|
| Troubleshooting | 30% |
| Cluster Architecture, Installation & Configuration | 25% |
| Services & Networking | 20% |
| Workloads & Scheduling | 15% |
| Storage | 10% |

---

## Approach Options

### Option A — Shell Script Scenario Runner (Recommended)

Each scenario is a self-contained directory with three scripts:

```
scenarios/
  troubleshooting/
    01-broken-scheduler/
      README.md          # Objective, context, hints
      setup.sh           # Creates kind cluster + injects fault
      verify.sh          # Checks if the candidate fixed it
      solution.md        # Walkthrough (hidden by default)
    02-kubelet-misconfigured/
      ...
  networking/
    01-network-policy/
      ...
```

**How it works:**

1. `setup.sh` creates a named kind cluster (`kind create cluster --name scenario-X
   --config kind.yaml`) and then injects a specific fault using `kubectl` and
   `docker exec` commands against the kind node containers.
2. The candidate uses `kubectl` to diagnose and fix the problem.
3. `verify.sh` runs assertions (pod status, service reachability, etc.) and
   prints PASS/FAIL.

**Pros:** Simple, portable, easy to contribute new scenarios, no extra tooling.
**Cons:** Each scenario is a separate cluster (takes ~30s to create).

### Option B — Single Cluster with Namespaced Scenarios

One kind cluster with multiple namespaces, each containing a broken workload.

**Pros:** Faster iteration, all scenarios in one cluster.
**Cons:** Cannot simulate node-level or control-plane faults; limited to workload
and networking scenarios only.

### Option C — Multi-Cluster Exam Simulation

Create 6 named kind clusters (matching the real exam) and assign scenarios across
them. A wrapper script handles context switching, just like the exam.

```bash
# Simulates exam context switching
./exam.sh start    # Creates all 6 clusters
./exam.sh q1       # Switches context + prints question 1
./exam.sh verify   # Scores all answers
./exam.sh cleanup  # Tears down everything
```

**Pros:** Most realistic exam simulation.
**Cons:** Heavier resource usage (6 clusters running concurrently).

---

## Recommended Architecture

**Combine Options A and C:**

- Use Option A's per-scenario directory structure for development and individual
  practice sessions (study one topic at a time).
- Use Option C's multi-cluster runner for full mock exams (timed, multi-cluster,
  scored).

### Directory Layout

```
cka-study/
├── kind/                           # Kind cluster configs
│   ├── single-node.yaml            # 1 control-plane
│   ├── multi-node.yaml             # 1 control-plane + 2 workers
│   └── ha-control-plane.yaml       # 3 control-plane + 2 workers
├── scenarios/                      # Individual practice scenarios
│   ├── troubleshooting/            # 30% weight — most scenarios here
│   │   ├── 01-broken-scheduler/
│   │   ├── 02-kubelet-misconfigured/
│   │   ├── 03-crashing-pod/
│   │   ├── 04-node-not-ready/
│   │   ├── 05-dns-resolution-failure/
│   │   └── 06-control-plane-certs/
│   ├── cluster-architecture/       # 25% weight
│   │   ├── 01-kubeadm-upgrade/
│   │   ├── 02-rbac-clusterrole/
│   │   ├── 03-etcd-backup-restore/
│   │   └── 04-custom-scheduler/
│   ├── networking/                 # 20% weight
│   │   ├── 01-network-policy/
│   │   ├── 02-service-exposure/
│   │   ├── 03-ingress-gateway/
│   │   └── 04-dns-coredns/
│   ├── workloads/                  # 15% weight
│   │   ├── 01-rolling-update/
│   │   ├── 02-configmap-secret/
│   │   ├── 03-resource-limits/
│   │   └── 04-helm-kustomize/
│   └── storage/                    # 10% weight
│       ├── 01-pv-pvc/
│       ├── 02-storageclass/
│       └── 03-volume-troubleshoot/
├── exams/                          # Full mock exam runner
│   ├── exam-01/
│   │   ├── exam.sh                 # Orchestrates 6 clusters + questions
│   │   ├── questions.yaml          # Question definitions
│   │   └── scoring.sh              # Grades all answers
│   └── exam-02/
├── lib/                            # Shared helper scripts
│   ├── cluster.sh                  # Create/delete kind clusters
│   ├── inject.sh                   # Common fault injection helpers
│   └── verify.sh                   # Common assertion helpers
├── BACKLOG.md                      # Implementation backlog
├── PROPOSAL.md                     # This document
└── README.md                       # Existing study notes
```

### Fault Injection Techniques

Since kind nodes are Docker containers, we can inject realistic faults:

| Fault Type | Technique |
|------------|-----------|
| Break static pod (scheduler, controller-manager) | `docker exec` to modify manifests in `/etc/kubernetes/manifests/` |
| Misconfigure kubelet | Modify kubelet config and restart the service inside the container |
| Certificate issues | Replace or corrupt certs under `/etc/kubernetes/pki/` |
| DNS failure | Scale down CoreDNS or corrupt its ConfigMap |
| Network partition | Use `docker network disconnect` on specific nodes |
| Resource exhaustion | Deploy pods with high resource requests to fill nodes |
| Broken RBAC | Create ServiceAccounts with missing or wrong bindings |
| Storage failures | Create PVCs that don't match any PV or StorageClass |

### Prerequisites

- Docker (or Podman with rootless support)
- kind v0.20+
- kubectl v1.29+
- Helm 3.x (for Helm scenarios)
- ~8 GB RAM free for multi-cluster exam simulations

---

## Sources

- [CNCF CKA Certification](https://www.cncf.io/training/certification/cka/)
- [CKA Program Changes (Linux Foundation)](https://training.linuxfoundation.org/certified-kubernetes-administrator-cka-program-changes/)
- [kind Documentation](https://kind.sigs.k8s.io/)
- [kind-for-cka (GitHub)](https://github.com/latermonk/kind-for-cka)
- [CKA Guide 2025 (GitHub)](https://github.com/Cloud-Native-Islamabad/Certified-Kubernetes-Administrator-CKA-Guide-2025)
- [CKA Practice Exercises (GitHub)](https://github.com/alijahnas/CKA-practice-exercises)
- [DevOpsCube CKA Study Guide](https://devopscube.com/cka-exam-study-guide/)
