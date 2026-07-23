---
theme: default
title: "Kubernetes v1.36 - Haru"
info: Kubernetes v1.36 Release Briefing
fonts:
  sans: Inter
  mono: Fira Code
transition: slide-left
canvasWidth: 1280
layout: cover
---

---
layout: agenda
---

<Item num="01">Graduation Ceremony 🎓</Item>
<Item num="02">Beta Bloom 🌸</Item>
<Item num="03">Fresh off the Press 🗞️</Item>
<Item num="04">Security, Deprecations &amp; Removals 🧼</Item>
<Item num="05">What's changing in Gardener 🪴</Item>

---
layout: section
num: "01"
heading: "Graduation<br/>Ceremony 🎓"
---

---
layout: feature
heading: "User Namespaces 🔐"
kep: KEP-127
kepUrl: https://github.com/kubernetes/enhancements/issues/127
lead: "Containers running as root inside their namespace map to unprivileged UIDs on the host - kernel enforces the boundary."
badge: GA
state: "Alpha v1.25 - Beta v1.30 - GA v1.36"
---

<div class="blist">
  <B>UID 0 inside a pod maps to e.g. 65536 on the host - container escapes no longer grant host root</B>
  <B>Opt-in per pod: <code>spec.hostUsers: false</code></B>
  <B>Requires Linux kernel 6.3+ and containerd 2.x / CRI-O 1.25+</B>
  <B>Especially valuable for system components or tenant workloads that must run as root inside their container</B>
</div>

<Callout><strong>Gardener:</strong> Expose as opt-in feature for shoots on kernel 6.3+ node images</Callout>

---
layout: feature
heading: "Mutating Admission Policies 🧬"
kep: KEP-3962
kepUrl: https://github.com/kubernetes/enhancements/issues/3962
lead: "CEL-based mutation rules as a first-class Kubernetes API - no webhook server required, no availability risk, no roundtrip latency."
badge: GA
state: "Alpha v1.32 - Beta v1.34 - GA v1.36 (v1 API, on by default)"
---

<div class="blist">
  <B>New <code>MutatingAdmissionPolicy</code> resource at <strong>v1 API</strong> - enabled by default</B>
  <B>Supports <code>ApplyConfiguration</code> (server-side apply patch) and <code>JSONPatch</code> mutation types</B>
  <B>Complements <code>ValidatingAdmissionPolicy</code> (GA since v1.30) - same CEL authoring model</B>
  <B>Gardener's mutation webhooks (default labels, tolerations, resource limits) can migrate incrementally</B>
</div>

---
layout: feature
heading: "Declarative Validation with validation-gen ✅"
kep: KEP-5073
kepUrl: https://github.com/kubernetes/enhancements/issues/5073
lead: "Validation logic for Kubernetes native types is now generated from <code>+k8s:validateXxx</code> markers on Go structs - the same way deepcopy and conversions are generated."
badge: GA
state: 'GA v1.36 - feature gate <code>DeclarativeValidation</code> locked to enabled'
---

<div class="blist">
  <B>Replaces hand-written validation functions in the Kubernetes codebase with generated code</B>
  <B>Validation runs inside the API server - same guarantees, no webhook overhead</B>
  <B>Stricter rules are being rolled out gradually - some previously accepted fields may now be rejected</B>
  <B>Gardener is adapting: see PR <a class="link" href="https://github.com/gardener/gardener/pull/14924">#14924</a> - feature gates, API groups, and admission plugins updated</B>
</div>

---
layout: feature
heading: "Fine-grained Kubelet API Authorization 🔑"
kep: KEP-2862
kepUrl: https://github.com/kubernetes/enhancements/issues/2862
lead: "Previously any caller with kubelet API access had broad permissions across all endpoints. Now individual endpoints can be authorized separately via RBAC."
badge: GA
state: "Alpha v1.33 - GA v1.36 (gate locked to enabled)"
---

<div class="blist">
  <B>Separate rules for <code>/metrics</code>, <code>/pods</code>, <code>/exec</code>, <code>/logs</code>, <code>/configz</code>, etc.</B>
  <B>Monitoring agents can be granted <code>/metrics</code> without also getting <code>/exec</code></B>
  <B>Feature gate <code>KubeletFineGrainedAuthz</code> is now <strong>locked to true</strong> - cannot be disabled</B>
  <B>Audit any ClusterRoles granting broad kubelet access - least-privilege now enforceable</B>
</div>

---
layout: feature
heading: "Node Log Query via API 📋"
kep: KEP-2258
kepUrl: https://github.com/kubernetes/enhancements/issues/2258
lead: "Query kubelet-managed service logs (containerd, kubelet, kernel) directly via the Kubernetes API - no SSH access to the node needed."
badge: GA
state: "Alpha v1.27 - Beta v1.30 - GA v1.36"
---

<div class="blist">
  <B><code>kubectl get --raw /api/v1/nodes/NODE/proxy/logs/?query=kubelet</code></B>
  <B>Supports filtering by service name, pattern, time range, and tail line count</B>
  <B>Uses <code>journald</code> on Linux and Windows Event Log on Windows</B>
  <B>Particularly useful for Gardener operators debugging shoot nodes without bastion access</B>
</div>

---
layout: feature
heading: "Volume Group Snapshots 💾"
kep: KEP-3476
kepUrl: https://github.com/kubernetes/enhancements/issues/3476
lead: "Snapshot multiple PVCs atomically in a single storage-level operation - essential for crash-consistent backups of stateful applications that span multiple volumes."
badge: GA
state: "Alpha v1.27 - Beta v1.32 - GA v1.36 (external-snapshotter)"
---

<div class="blist">
  <B>New <code>VolumeGroupSnapshot</code> CRD groups PVCs and triggers a coordinated snapshot at the storage layer</B>
  <B>Individual <code>VolumeSnapshot</code> objects are created per PVC - restore individually or as a group</B>
  <B>GA in the external-snapshotter CSI sidecar ecosystem - requires a CSI driver that supports group snapshots</B>
  <B>Valuable for etcd backup consistency across multi-member clusters with separate data volumes per member</B>
</div>

---
layout: feature
heading: "VolumeAttributesClass - Modify PVC Performance 🎛️"
api: storage.k8s.io/v1
lead: "Change a PVC's IOPS or throughput tier without deleting and recreating it - mutate the volume attributes class reference on a live PVC."
badge: GA
state: "Beta v1.31 - GA v1.36 (gate locked to enabled)"
---

<div class="blist">
  <B>New <code>VolumeAttributesClass</code> resource holds mutable storage parameters (IOPS, throughput class)</B>
  <B>Patch <code>pvc.spec.volumeAttributesClassName</code> on a running PVC - the CSI driver applies the change live</B>
  <B>Feature gate locked to enabled, API promoted to <code>storage.k8s.io/v1</code></B>
  <B>Requires CSI driver support - useful for Gardener shoots on cloud providers with tiered storage (AWS gp3, Azure UltraSSD)</B>
</div>

---
layout: feature
heading: "PSI Metrics 📊 &amp; More GA Highlights"
kep: KEP-4205 + others
kepUrl: https://github.com/kubernetes/enhancements/issues/4205
badge: GA
state: "All graduated to stable in v1.36"
stateFull: true
---

<Cols>
  <Col head="PSI Metrics (KEP-4205)" kind="green">
    <B sm>Pressure Stall Information: how much time tasks wait for CPU, memory, or I/O</B>
    <B sm>Exposes <code>container_pressure_*</code> metrics per pod - detects noisy-neighbor CPU stall even when utilization looks fine</B>
    <B sm>Requires kernel 4.20+ with PSI enabled (default on modern distros)</B>
  </Col>
  <VSep />
  <Col head="Other GA Graduations" kind="green">
    <B sm><strong>ImageVolume</strong> - OCI images mountable as pod volumes</B>
    <B sm><strong>ExternalServiceAccountTokenSigner</strong> - external key providers can sign SA tokens</B>
    <B sm><strong>DRA PodResources API</strong> (KEP-3695) - device allocations visible via PodResources API</B>
    <B sm><strong>DRA Prioritized List</strong> (KEP-4816) - prioritized alternatives in DRA device requests</B>
    <B sm><strong>MutableCSINodeAllocatableCount</strong> (KEP-4876) - CSI drivers update node device count dynamically</B>
  </Col>
</Cols>

---
layout: section
num: "02"
heading: "Beta Bloom 🌸"
---

---
layout: feature
heading: "In-Place Pod Resize - Expanded Scope 📐"
stage: Beta - on by default
lead: "In-place resize (GA in v1.35 for containers) gets two new Beta extensions: pod-level resources and init containers."
badge: Beta
state: "Both gates promoted to Beta in v1.36 - on by default - enables VPA resize without pod eviction"
stateFull: true
---

<Cols>
  <Col head="Pod-level resources" kind="blue">
    <B sm>Resize <code>spec.resources</code> at the pod level without restart</B>
    <B sm>Covers shared pod overhead not tied to individual containers</B>
    <B sm>Gate: <code>InPlacePodLevelResourcesVerticalScaling</code></B>
  </Col>
  <VSep />
  <Col head="Init containers" kind="blue">
    <B sm>Init container resource specs can now be resized while pod is running</B>
    <B sm>Takes effect on next init container run (pod restart)</B>
    <B sm>Gate: <code>InPlacePodVerticalScalingInitContainers</code></B>
  </Col>
</Cols>

---
layout: feature
heading: "WebSocket exec/attach/portforward to Kubelet 🔌"
stage: Beta - on by default
lead: "The API server now proxies WebSocket exec/attach/portforward connections directly to the kubelet - no more SPDY translation at the API server."
badge: Beta
state: 'Gates <code>ExtendWebSocketsToKubelet</code> + <code>NodeDeclaredFeatures</code> - both Beta/on in v1.36'
---

<div class="blist">
  <B>SPDY is a deprecated protocol; WebSocket is standard and broadly supported by load balancers</B>
  <B>Removes the SPDY-to-WebSocket translation layer in kube-apiserver - simpler code path, fewer edge cases</B>
  <B>Requires node to advertise support via <code>NodeDeclaredFeatures</code> (also Beta/on in v1.36)</B>
  <B>Gardener: verify ingress/load balancer config for shoot API servers allows WebSocket upgrade headers</B>
</div>

---
layout: feature
heading: "Mixed Version Proxy 🔄"
stage: Beta - on by default
lead: "During a control plane rolling upgrade, API requests for a version no longer served by the receiving API server are proxied to a peer that still supports it."
badge: Beta
state: "Alpha v1.28 - Beta v1.36 (on by default)"
---

<div class="blist">
  <B>Eliminates "API not available" errors during HA control plane rolling upgrades</B>
  <B>Peer discovery uses the existing <code>StorageVersion</code> API - no new infrastructure required</B>
  <B>Gate: <code>UnknownVersionInteroperabilityProxy</code> - Beta, on by default</B>
  <B>Directly improves the Gardener zero-downtime HA control plane upgrade story for shoots</B>
</div>

---
layout: feature
heading: "Stale Cache Consistency for Controllers 🛡️"
stage: Beta - on by default
lead: "Core controllers now defer sync when their informer cache is stale - preventing duplicate pods and inconsistent state during cache re-sync windows."
badge: Beta
state: 'Gates: <code>StaleControllerConsistencyDaemonSet/Job/ReplicaSet/StatefulSet</code> - all Beta/on in v1.36'
---

<div class="blist">
  <B>Affects DaemonSet, Job, ReplicaSet, and StatefulSet controllers - each has its own feature gate</B>
  <B>Fixes race: controller restarts and sees 0 pods in stale cache - creates duplicates before cache populates</B>
  <B>All four <code>StaleControllerConsistency*</code> gates are Beta and on by default in v1.36</B>
  <B>Particularly relevant after control plane restarts - reduces pod proliferation incidents during Gardener shoot upgrades</B>
</div>

---
layout: feature
heading: "More Beta Highlights 🌸"
stage: Beta - on by default (unless noted)
badge: Beta
state: "All promoted to Beta in v1.36"
stateFull: true
---

<Cols>
  <Col head="Reliability &amp; Operations" kind="blue">
    <B sm><strong>ReloadKubeletClientCAFile</strong> - kubelet hot-reloads client CA without restart; updated CAs advertised in TLS</B>
    <B sm><strong>ConstrainedImpersonation</strong> - impersonation restricted to declared service accounts only</B>
    <B sm><strong>RelaxedServiceNameValidation</strong> - previously-invalid but widely-used service names now accepted</B>
    <B sm><strong>kubectl kuberc</strong> - per-context <code>.kuberc</code> config file for kubectl</B>
  </Col>
  <VSep />
  <Col head="Observability &amp; DRA" kind="blue">
    <B sm><strong>ComponentFlagz / ComponentStatusz</strong> - expose flags and status via <code>/flagz</code> and <code>/statusz</code></B>
    <B sm><strong>DRA Granular Status Authorization</strong> - drivers need explicit RBAC grants for <code>resourceclaims/binding</code> subresource</B>
    <B sm><strong>DRA Partitionable Devices</strong> - support for GPU MIG slices and other partitionable devices</B>
    <B sm><strong>DRA Device Taints &amp; Tolerations</strong> (KEP-5055) - taint/toleration model for DRA devices (off by default)</B>
  </Col>
</Cols>

---
layout: section
num: "03"
heading: "Fresh off<br/>the Press 🗞️"
---

---
layout: feature
heading: "Manifest-Based Admission Control Config ⭐"
kep: KEP-5793
kepUrl: https://github.com/kubernetes/enhancements/issues/5793
lead: "<strong>Problem:</strong> privileged users can delete admission policies during bootstrap/recovery - policies can't protect themselves."
badge: Alpha
state: "New in v1.36 - gate <code>ManifestBasedAdmissionControlConfig</code>"
---

<Cols class="feature__cols--code">
  <Col head="What it enables" kind="amber">
    <div class="blist blist--compact">
      <B sm>Load <code>ValidatingAdmissionPolicy</code> / <code>MutatingAdmissionPolicy</code> / webhooks from <strong>disk at apiserver startup</strong></B>
      <B sm>Active before any API request is served - <strong>survives etcd unavailability</strong></B>
      <B sm>Policies named <code>*.static.k8s.io</code> cannot be deleted via the API</B>
    </div>

```yaml
# AdmissionConfiguration
staticManifestsDir: "/etc/kubernetes/admission/policies/"
```

  </Col>
  <VSep />
  <Col head="Undeletable policy from disk" kind="amber">

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  # .static.k8s.io = undeletable
  name: "deny-privileged.static.k8s.io"
spec:
  validations:
  - expression: "!object.spec.containers.exists(c,
      c.securityContext.privileged == true)"
    message: "Privileged containers are not allowed"
```

  </Col>
</Cols>

---
layout: feature
heading: "ShardedListAndWatch 🔀"
kep: KEP-5866
kepUrl: https://github.com/kubernetes/enhancements/issues/5866
lead: "<strong>Problem:</strong> in large clusters (5k+ nodes) each controller replica receives the <em>entire</em> event stream and discards what it doesn't own - wasted CPU, memory, and bandwidth."
badge: Alpha
state: "New in v1.36"
---

<div class="enables">What it enables: API server filters events server-side using a hash range - each replica gets only <em>its shard</em></div>

```go
// Replica 0 of 4 - receives only pods whose UID hashes into [0x0, 0x4000...]
informers.WithTweakListOptions(func(opts *metav1.ListOptions) {
    opts.ShardSelector = "shardRange(object.metadata.uid, '0x0000000000000000', '0x4000000000000000')"
})
```

<div class="blist blist--compact">
  <B><strong>Result:</strong> 4 replicas = each processes <strong>¼ of pods</strong> instead of all pods × 4</B>
</div>

<Callout>Hash is deterministic (FNV-1a on <code>metadata.uid</code> or <code>metadata.namespace</code>), consistent across apiserver replicas</Callout>

---
layout: feature
heading: "NativeHistograms &amp; CRIListStreaming 📊"
kep: KEP-5808 / 5825
kepUrl: https://github.com/kubernetes/enhancements/issues/5808
badge: Alpha
state: "Both new in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="KEP-5808 · NativeHistograms" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>Problem:</strong> classic Prometheus histograms have fixed buckets - poor tail latency resolution</B>
      <B sm><strong>What:</strong> native histograms from all k8s components - dynamic buckets, smaller payload</B>
      <B sm><strong>Requires:</strong> Prometheus &gt;= 2.40 with <code>--enable-feature=native-histograms</code></B>
    </div>

```
# Before: ~20 bucket series per histogram
apiserver_request_duration_seconds_bucket{le="0.005"} 1234
# After: 1 native histogram series, same precision
apiserver_request_duration_seconds{} <native histogram>
```

  </Col>
  <VSep />
  <Col head="KEP-5825 · CRIListStreaming" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>Problem:</strong> on 500+ pod nodes, kubelet buffers the entire <code>ListPodSandbox</code> response → memory spike</B>
      <B sm><strong>What:</strong> CRI streams list responses incrementally - kubelet processes each pod as it arrives</B>
      <B sm><strong>Impact:</strong> eliminates multi-GB memory spikes during kubelet restart on dense nodes</B>
    </div>
  </Col>
</Cols>

---
layout: feature
heading: "Pod-Level Resource Managers &amp; KCM Failover 📐"
kep: KEP-5526 / 5366
kepUrl: https://github.com/kubernetes/enhancements/issues/5526
badge: Alpha
state: "All new in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="KEP-5526 · PodLevelResourceManagers" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>Problem:</strong> sidecars force pods out of Guaranteed QoS - no NUMA alignment for the pod as a whole</B>
      <B sm><strong>What:</strong> CPU/memory/topology managers see pod-level resources → single NUMA decision for the whole pod</B>
    </div>

```yaml
spec:
  resources:          # Pod-level budget
    requests: {cpu: "8", memory: "16Gi"}
    limits:   {cpu: "8", memory: "16Gi"}
  containers:
  - name: database    # Gets 6 exclusive CPUs
    resources:
      requests: {cpu: "6", memory: "12Gi"}
  - name: metrics     # Shares remaining 2 CPU
  - name: backup      # pool with metrics sidecar
```

  </Col>
  <VSep />
  <Col head="KEP-5366 · KCM Lock Release on Exit" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>Problem:</strong> on KCM rolling update, old leader holds lock until TTL expires → 15s+ failover gap</B>
      <B sm><strong>What:</strong> KCM releases the lease lock on graceful shutdown signal</B>
    </div>

```
Before: SIGTERM → wait 15s lease TTL → new leader
After:  SIGTERM → release lock → new leader <1s
```

<div class="code-cap">KEP-5365 · ImageVolumeWithDigest - digest in container status for reproducibility</div>

```yaml
status:
  containerStatuses:
  - imageID: "registry.io/app@sha256:abc123..."
```

  </Col>
</Cols>

---
layout: feature
heading: "Topology-Aware Workload Scheduling 🗺️"
kep: KEP-5732 / 5710
kepUrl: https://github.com/kubernetes/enhancements/issues/5732
lead: "<strong>Problem:</strong> AI/ML training jobs need all N pods scheduled atomically on topology-aligned nodes - or not at all."
badge: Alpha
state: 'Gates: <code>TopologyAwareWorkloadScheduling</code>, <code>WorkloadAwarePreemption</code>, <code>WorkloadWithJob</code>'
---

<Cols class="feature__cols--code">
  <Col head="KEP-5732 · New extension points" kind="amber">
    <div class="blist blist--compact">
      <B sm><code>PlacementGenerate</code> + <code>PlacementScore</code> for topology-aware placement</B>
    </div>

```yaml
apiVersion: scheduling.k8s.io/v1alpha2
kind: PodGroup
metadata:
  name: training-workers
spec:
  schedulingPolicy:
    gang:
      minCount: 4        # all 4 schedule or none
  schedulingConstraints:
    - topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
```

  </Col>
  <VSep />
  <Col head="Preemption &amp; batch integration" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>KEP-5710 · WorkloadAwarePreemption</strong></B>
      <B sm>Old: preempt individual pods one by one</B>
      <B sm>New: preempt the <strong>entire PodGroup</strong> atomically - frees enough resources in one shot</B>
      <B sm><strong>KEP-5547 · WorkloadWithJob</strong> - <code>Job</code> controller creates <code>Workload</code>/<code>PodGroup</code> objects automatically → gang-scheduling for standard batch Jobs</B>
    </div>
  </Col>
</Cols>

---
layout: feature
heading: "DRA Alpha Expansion 🧩"
kep: KEP-5491 + others
kepUrl: https://github.com/kubernetes/enhancements/issues/5491
badge: Alpha
state: "All new in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="Richer selectors &amp; node mapping" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>KEP-5491 · DRAListTypeAttributes</strong> - list-type device attributes for richer selectors</B>
    </div>

```yaml
# supports: [cuda, rocm, vulkan]
cel: "device.attributes['driver']
        .supports.exists(s, s == 'cuda')"
```

  <div class="blist blist--compact">
    <B sm><strong>KEP-5517 · DRANodeAllocatableResources</strong> - map device resources to node allocatable</B>
  </div>

```yaml
devices:
- name: gpu-0
  nodeAllocatableResourceMappings:
    cpu: "4"
    memory: "8Gi"
```

  </Col>
  <VSep />
  <Col head="Pool status &amp; workload claims" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>KEP-5677 · DRAResourcePoolStatus</strong> - query pool availability <em>before</em> submitting workloads</B>
    </div>

```bash
kubectl get resourcepoolstatusrequests -o wide
# NAME          POOL         AVAILABLE  TOTAL
# gpu-pool-req  nvidia-h100  12         16
```

  <div class="blist blist--compact">
    <B sm><strong>KEP-5729 · DRAWorkloadResourceClaims</strong> - workloads reference ResourceClaims directly for scheduling-aware allocation</B>
  </div>

  </Col>
</Cols>

---
layout: feature
heading: "PVC Idle Detection &amp; Kubelet Pods API 💾"
kep: KEP-5541 / 4188
kepUrl: https://github.com/kubernetes/enhancements/issues/5541
badge: Alpha
state: "Both new in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="KEP-5541 · PVCUnusedSinceTime" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>Problem:</strong> no native way to identify idle PVCs - operators manually audit storage costs</B>
      <B sm><strong>What:</strong> PVC protection controller sets <code>Unused=True</code> + <code>lastTransitionTime</code> when no non-terminal pod references it</B>
    </div>

```yaml
status:
  conditions:
  - type: Unused
    status: "True"
    lastTransitionTime: "2026-07-01T10:00:00Z"
    reason: NoConsumingPods
```

<div class="code-cap">Foundation for automated PVC garbage collection</div>

  </Col>
  <VSep />
  <Col head="KEP-4188 · Kubelet Pods API" kind="amber">
    <div class="blist blist--compact">
      <B sm><strong>Problem:</strong> workloads must query kube-apiserver to see pod state - fails when the control plane is down</B>
      <B sm><strong>What:</strong> new gRPC service on <code>/var/lib/kubelet/pods/kubelet.sock</code> - <code>ListPods</code>, <code>GetPod</code>, <code>WatchPods</code></B>
      <B sm>Served direct from the kubelet cache - works during control plane outages</B>
    </div>
  </Col>
</Cols>


---
layout: section
num: "04"
heading: "Security, Deprecations<br/>&amp; Removals 🧼"
small: true
---

---
layout: feature
heading: "StrictIPCIDRValidation - Now On By Default ⚠️"
kep: KEP-4858
kepUrl: https://github.com/kubernetes/enhancements/issues/4858
lead: "kube-apiserver now rejects IP addresses and CIDRs with leading zeros. These are ambiguous - some parsers treat them as octal, others as decimal."
badge: Breaking
state: 'Gate <code>StrictIPCIDRValidation</code> enabled by default in v1.36'
---

<Callout kind="amber"><strong>Action required:</strong> Audit Shoot network CIDRs, node CIDRs, and service CIDRs for leading zeros before upgrading.</Callout>

<div class="blist">
  <B>Affected fields: <code>Service.spec.clusterIP</code>, <code>Node.spec.podCIDR</code>, NetworkPolicy selectors, etc.</B>
  <B>Example: <code>010.0.0.1</code> is now rejected - use <code>10.0.0.1</code></B>
  <B>Feature gate is on by default - can still be disabled in v1.36 as a temporary escape hatch</B>
</div>

---
layout: feature
heading: "git-repo Volume Removed &amp; Other Removals 🗑️"
kep: KEP-5040 + others
kepUrl: https://github.com/kubernetes/enhancements/issues/5040
stateFull: true
---

<Cols>
  <Col head="Removed in v1.36" kind="red">
    <B mark="del" sm><strong>git-repo volume plugin</strong> - locked disabled, no opt-out. Migrate to init containers + <code>git clone</code></B>
    <B mark="del" sm><strong>autoscaling/v2beta1 and v2beta2</strong> - removed. Migrate HPAs to <code>autoscaling/v2</code></B>
    <B mark="del" sm><strong>scheduling.k8s.io/v1alpha1</strong> - replaced by <code>v1alpha2</code></B>
    <B mark="del" sm><strong>CSIMigrationPortworx gate</strong> - Portworx in-tree driver fully removed; CSI only</B>
    <B mark="del" sm><strong>kubeadm flex-volume support</strong> - removed; migrate to CSI drivers</B>
  </Col>
  <VSep />
  <Col head="Deprecated / Behavior changes" kind="red">
    <B mark="warn" sm><strong>AllowServiceExternalIPs</strong> - <code>spec.externalIPs</code> deprecated; future removal planned</B>
    <B mark="warn" sm><strong>MaxUnavailableStatefulSet</strong> - back to disabled; was accidentally on in v1.35.0-1.35.3 (deadlock #137409)</B>
    <B mark="warn" sm><strong>SchedulerAsyncAPICalls</strong> - disabled due to API client throttling performance issues</B>
    <B mark="warn" sm><strong>DRA Granular Status Auth</strong> - Beta/on: DRA drivers need explicit RBAC grants for subresources or updates will be rejected</B>
  </Col>
</Cols>

---
layout: section
num: "05"
heading: "What's changing<br/>in Gardener 🪴"
small: true
---

---
layout: feature
heading: "Gardener Support for Kubernetes v1.36 🪴"
kep: PR #14924
kepUrl: https://github.com/gardener/gardener/pull/14924
---

<Cols>
  <Col head="What changed in Gardener" kind="green">
    <B sm>Feature gates updated for v1.36 - locked gates removed, new gates registered</B>
    <B sm>API group changes: <code>autoscaling/v2beta1+2</code> removed, <code>scheduling.k8s.io/v1alpha1</code> replaced</B>
    <B sm>Admission plugins and controllers updated for new v1.36 defaults</B>
    <B sm>DaemonSet helper image bump + kubeadm <code>v1beta4</code> migration for HA webhooks</B>
    <B sm>kindest/node bumped to v1.36.1 for local development and CI</B>
    <B sm>Adapting <strong>DeclarativeValidation</strong>: validation-gen markers applied to Gardener types where applicable</B>
  </Col>
  <VSep />
  <Col head="Action items for operators" kind="amber">
    <B mark="!" sm><strong>Audit CIDRs</strong> for leading zeros in all Shoot specs before upgrading (<code>StrictIPCIDRValidation</code>)</B>
    <B mark="!" sm><strong>Migrate HPAs</strong> from <code>autoscaling/v2beta1/2</code> to <code>autoscaling/v2</code> in seed and shoot clusters</B>
    <B mark="!" sm><strong>Check DRA RBAC</strong> if DRA is in use - drivers need explicit subresource grants</B>
    <B mark="!" sm><strong>Verify WebSocket</strong> compatibility for shoot API server ingress (exec/attach/portforward)</B>
    <B sm><strong>Consider enabling</strong> PSI metrics in Gardener monitoring dashboards now that the gate is GA</B>
  </Col>
</Cols>

---
layout: thanks
---

---
layout: refs
---

<RefGroup title="Kubernetes ☸️">
  <a href="https://kubernetes.io/blog/2026/04/22/kubernetes-v1-36-release/">Kubernetes v1.36: Haru</a>
  <a href="https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md#v1360">Changelog v1.36.0</a>
  <a href="https://github.com/kubernetes/enhancements/issues?q=milestone%3Av1.36">v1.36 Enhancement Tracking</a>
</RefGroup>

<RefGroup title="Gardener 🪴">
  <a href="https://github.com/gardener/gardener/pull/14924">Support PR #14924</a>
  <a href="https://github.com/gardener/gardener/releases">Gardener Releases</a>
  <a href="https://github.com/gardener/gardener/issues">Kubernetes Release Responsible Plan</a>
</RefGroup>
