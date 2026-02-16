# CKA Kind Practice — Implementation Backlog

> Items ordered by CKA exam domain weight. Each item is a discrete, shippable
> unit of work. Check the box when complete.

---

## Infrastructure & Scaffolding

- [ ] **INFRA-01**: Create `lib/cluster.sh` — helper functions to create/delete
  named kind clusters from config files, wait for readiness, and export kubeconfig
- [ ] **INFRA-02**: Create kind cluster configs (`kind/single-node.yaml`,
  `kind/multi-node.yaml`, `kind/ha-control-plane.yaml`) with appropriate node
  counts and Kubernetes version pinning (v1.31.x)
- [ ] **INFRA-03**: Create `lib/inject.sh` — shared fault injection functions
  (break static pod, corrupt cert, kill process, disconnect network)
- [ ] **INFRA-04**: Create `lib/verify.sh` — shared assertion helpers (check pod
  status, check service reachable, check node ready, check resource exists)
- [ ] **INFRA-05**: Create scenario template (`scenarios/TEMPLATE/`) with
  boilerplate `setup.sh`, `verify.sh`, `README.md`, and `solution.md`

---

## Troubleshooting — 30% of Exam (Highest Priority)

- [ ] **TRBL-01**: Broken kube-scheduler — static pod manifest has wrong image
  tag; pods stuck in Pending. Candidate must identify the scheduler is down, fix
  the manifest in `/etc/kubernetes/manifests/`, and verify pods get scheduled.
- [ ] **TRBL-02**: Kubelet misconfigured — kubelet service on a worker node
  configured with wrong CA certificate path; node shows NotReady. Candidate must
  SSH into node, inspect kubelet logs, fix the config, restart kubelet.
- [ ] **TRBL-03**: CrashLoopBackOff diagnosis — deploy a pod with a broken
  command/entrypoint. Candidate must read logs, describe events, and fix the pod
  spec.
- [ ] **TRBL-04**: Node NotReady — worker node with stopped kubelet. Candidate
  must identify the failing node, exec into the container, start kubelet, and
  verify the node returns to Ready.
- [ ] **TRBL-05**: DNS resolution failure — CoreDNS deployment scaled to 0
  replicas. Services resolve by IP but not by name. Candidate must diagnose and
  restore CoreDNS.
- [ ] **TRBL-06**: Control plane certificate expired — kube-apiserver cert
  replaced with an expired one. `kubectl` commands fail with TLS errors.
  Candidate must regenerate certificates.
- [ ] **TRBL-07**: Application log analysis — deploy an app writing structured
  logs; inject a configuration error that surfaces only in logs. Candidate must
  use `kubectl logs` to identify root cause.
- [ ] **TRBL-08**: Service selector mismatch — service exists but has selectors
  that don't match any pod labels. Candidate must find the mismatch and fix it.
- [ ] **TRBL-09**: Resource monitoring — node under memory pressure. Candidate
  must use `kubectl top` to identify resource-hungry pods, then evict or set
  resource limits.
- [ ] **TRBL-10**: Broken controller-manager — static pod manifest for
  kube-controller-manager has incorrect flag. Deployments don't scale.
  Candidate must fix the manifest.

---

## Cluster Architecture, Installation & Configuration — 25%

- [ ] **ARCH-01**: kubeadm cluster upgrade — kind cluster running v1.30;
  candidate must upgrade control plane and worker nodes to v1.31 using kubeadm
  upgrade procedure.
- [ ] **ARCH-02**: RBAC ClusterRole and RoleBinding — create a ServiceAccount
  that can only list and get pods in a specific namespace. Verify with
  `kubectl auth can-i`.
- [ ] **ARCH-03**: etcd snapshot and restore — take an etcd snapshot using
  `etcdctl`, simulate data loss, restore from snapshot. (Note: while manual etcd
  backup may be de-emphasized, understanding the process is still valuable.)
- [ ] **ARCH-04**: Custom scheduler — deploy a second scheduler and configure a
  pod to use it. Verify the pod is scheduled by the custom scheduler.
- [ ] **ARCH-05**: CRD and Operator — install a CRD, create a custom resource
  instance, and verify it can be managed via kubectl.
- [ ] **ARCH-06**: HA control plane — create a kind cluster with 3 control-plane
  nodes, verify failover by stopping one control-plane container.
- [ ] **ARCH-07**: Node management — cordon, drain, and uncordon a worker node.
  Verify pods are evicted and rescheduled, then the node is re-enabled.

---

## Services & Networking — 20%

- [ ] **NET-01**: Network policy — deploy two namespaces with pods; create a
  NetworkPolicy that allows traffic only from namespace A to namespace B on
  port 80. Verify with curl/wget from pods.
- [ ] **NET-02**: Service types — create ClusterIP, NodePort, and LoadBalancer
  services. Verify reachability from inside and outside the cluster.
- [ ] **NET-03**: Ingress with Gateway API — deploy an ingress controller (e.g.
  nginx), create Gateway, GatewayClass, and HTTPRoute resources to route traffic
  to two backend services based on path.
- [ ] **NET-04**: CoreDNS troubleshooting — corrupt the CoreDNS ConfigMap (add
  invalid directive). DNS queries fail. Candidate must inspect CoreDNS logs, fix
  the ConfigMap, and restart CoreDNS pods.
- [ ] **NET-05**: Pod-to-pod networking — verify cross-node pod communication
  using a multi-node cluster. Deploy pods on specific nodes via nodeSelector and
  test connectivity.
- [ ] **NET-06**: Service DNS and headless services — create a headless service
  for a StatefulSet. Verify individual pod DNS records resolve correctly.

---

## Workloads & Scheduling — 15%

- [ ] **WORK-01**: Rolling update and rollback — create a Deployment, update the
  image, verify rolling update, then rollback to previous revision. Check
  rollout history.
- [ ] **WORK-02**: ConfigMap and Secret management — create a ConfigMap and
  Secret, mount them into a pod as environment variables and volume mounts.
  Update the ConfigMap and verify the pod picks up changes.
- [ ] **WORK-03**: Resource requests and limits — deploy pods with specific CPU
  and memory requests/limits. Create a LimitRange and ResourceQuota in a
  namespace. Verify enforcement.
- [ ] **WORK-04**: Helm and Kustomize — install a chart with Helm, customize
  values. Create a Kustomize overlay that patches a base deployment. Verify
  both approaches produce correct resources.
- [ ] **WORK-05**: Pod scheduling — use nodeSelector, nodeAffinity, taints, and
  tolerations to control pod placement. Verify pods land on expected nodes.
- [ ] **WORK-06**: DaemonSet — create a DaemonSet that runs on all worker nodes.
  Add a taint to one node and verify the pod is evicted unless a toleration is
  added.
- [ ] **WORK-07**: Jobs and CronJobs — create a Job that runs to completion and
  a CronJob on a schedule. Verify completion status and cleanup behavior.
- [ ] **WORK-08**: HPA autoscaling — deploy an app with an HPA. Generate load
  and verify the HPA scales the deployment up, then scales down when load drops.

---

## Storage — 10%

- [ ] **STOR-01**: PersistentVolume and PersistentVolumeClaim — create a hostPath
  PV, bind it to a PVC, mount it in a pod, write data, delete the pod, recreate,
  verify data persists.
- [ ] **STOR-02**: StorageClass and dynamic provisioning — create a StorageClass
  with a local provisioner. Create a PVC that dynamically provisions a PV.
  Verify the volume is bound.
- [ ] **STOR-03**: Volume troubleshooting — PVC stuck in Pending because no
  matching PV exists (wrong access mode or storage size). Candidate must diagnose
  the mismatch and fix it.
- [ ] **STOR-04**: Volume access modes — create PVs with ReadWriteOnce,
  ReadOnlyMany, and ReadWriteMany. Demonstrate which pods can mount each and
  what happens on conflicts.

---

## Mock Exams

- [ ] **EXAM-01**: Build `exams/exam-01/exam.sh` — orchestrate 6 named kind
  clusters, assign one scenario from each domain to a cluster, handle context
  switching, implement a 2-hour timer, and score results at the end.
- [ ] **EXAM-02**: Create question bank (`exams/exam-01/questions.yaml`) with
  16 questions drawn from the scenarios above, weighted by domain percentages.
- [ ] **EXAM-03**: Build `exams/exam-01/scoring.sh` — run all verification
  scripts and produce a percentage score with pass/fail determination (66%
  threshold).
- [ ] **EXAM-04**: Create a second mock exam (`exams/exam-02/`) with a different
  question set drawn from the same scenario pool.

---

## Documentation & Polish

- [ ] **DOC-01**: Update `README.md` with quick-start instructions (prerequisites,
  how to run a single scenario, how to run a mock exam).
- [ ] **DOC-02**: Write contributor guide explaining how to add new scenarios
  using the template.

---

## Summary

| Domain | Items | Exam Weight |
|--------|-------|-------------|
| Troubleshooting | TRBL-01 through TRBL-10 | 30% |
| Cluster Architecture | ARCH-01 through ARCH-07 | 25% |
| Services & Networking | NET-01 through NET-06 | 20% |
| Workloads & Scheduling | WORK-01 through WORK-08 | 15% |
| Storage | STOR-01 through STOR-04 | 10% |
| Infrastructure | INFRA-01 through INFRA-05 | — |
| Mock Exams | EXAM-01 through EXAM-04 | — |
| Documentation | DOC-01 through DOC-02 | — |
| **Total** | **46 items** | |
