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
heading: "User Namespaces in Pods 🔐"
kep: KEP-127
kepUrl: https://github.com/kubernetes/enhancements/issues/127
lead: "Map a privileged user or group ID inside the pod to an unprivileged one on the host - using Linux's user namespaces feature."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="What it does" kind="green">
    <div class="blist blist--compact">
      <B sm>Maps a privileged UID/GID in the pod to an unprivileged one on the host</B>
      <B sm>Uses Linux's <strong>user namespaces</strong> feature</B>
      <B sm>Increases isolation / security</B>
      <B sm>By default it is <strong>not</strong> used</B>
    </div>
  </Col>
  <VSep />
  <Col head="Enabling it" kind="green">

```yaml
kind: Pod
metadata:
  name: userns-demo
spec:
  hostUsers: false   # NEW: false -> pod gets its
                     # own user namespace
                     # true / unset -> uses the host
                     # user namespace (default, as today)
  containers:
    - name: app
      image: registry.k8s.io/pause:3.10
      # ...
```

  </Col>
</Cols>

---
layout: feature
heading: "Node Log Query 📋"
kep: KEP-2258
kepUrl: https://github.com/kubernetes/enhancements/issues/2258
lead: "Query services on the node without needing to SSH onto it."
badge: GA
state: ""
---

<div class="enables">Fetch kubelet-managed service logs directly through the Kubernetes API</div>

```bash
# Fetch kubelet logs from a node named node-1.example
kubectl get --raw "/api/v1/nodes/node-1.example/proxy/logs/?query=kubelet"

# Fetch kubelet logs from a node named node-1.example that have the word "error"
kubectl get --raw "/api/v1/nodes/node-1.example/proxy/logs/?query=kubelet&pattern=error"

# Display foo.log from a node named node-1.example
kubectl get --raw "/api/v1/nodes/node-1.example/proxy/logs/?query=/foo.log"
```

---
layout: feature
heading: "Fine-grained Kubelet API Authorization 🔑"
kep: KEP-2862
kepUrl: https://github.com/kubernetes/enhancements/issues/2862
lead: "Finer authorization for the kubelet API to increase security."
badge: GA
state: ""
---

<div class="blist">
  <B>Finer authz for the kubelet API to increase security</B>
  <B>e.g. <code>/healthz</code> was on the unauthenticated read-only port, which is disabled by default now</B>
  <B>The authenticated port however had a coarse authz scheme</B>
  <B>e.g. logging agents then needed <code>proxy</code> subresource access, which also allows them calling <code>/exec/</code></B>
  <B>New subresources <code>configz</code>, <code>healthz</code> and <code>pods</code> were introduced</B>
</div>

---
layout: feature
heading: "Mutating Admission Policies 🧬"
kep: KEP-3962
kepUrl: https://github.com/kubernetes/enhancements/issues/3962
lead: "Gives the opportunity to replace some prior custom webhook applications with Kubernetes-native resources."
badge: GA
state: ""
---

<div class="enables">A Policy consists of three parts:</div>

<div class="blist">
  <B><code>MutatingAdmissionPolicy</code> - abstract logic ("this policy sets a particular label to a particular value")</B>
  <B><strong>parameter resource</strong> - ("set the <code>owner</code> label to something like <code>company.example.com</code>")</B>
  <B><code>MutatingAdmissionPolicyBinding</code> - links policy with parameter resource</B>
</div>

---
layout: feature
heading: "VolumeSource: OCI Artifact or OCI Image 📦"
kep: KEP-4639
kepUrl: https://github.com/kubernetes/enhancements/issues/4639
lead: "Allowing OCI images to be mounted as a volume source to containers."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="What it enables" kind="green">
    <div class="blist blist--compact">
      <B sm>Mount an OCI image / artifact directly as a pod volume</B>
      <B sm>No init container or sidecar needed to unpack the image</B>
    </div>
  </Col>
  <VSep />
  <Col head="Example" kind="green">

```yaml
kind: Pod
metadata:
  name: example-pod
spec:
  volumes:
  - name: oci-volume
    image:
      reference: "example.com/my-image:latest"
      pullPolicy: IfNotPresent
  containers:
  # ...
```

  </Col>
</Cols>

---
layout: feature
heading: "Mutable CSINode Allocatable Property 💾"
kep: KEP-4876
kepUrl: https://github.com/kubernetes/enhancements/issues/4876
lead: "CSI drivers can now dynamically adjust the maximum number of attachable volumes at runtime."
badge: GA
state: ""
---

<div class="blist">
  <B>Node's reported vs. actual volume attachment capacity can <strong>drift</strong></B>
  <B>Slots get consumed after the CSI driver starts, so kube-scheduler places pods on nodes that can't actually attach their volumes</B>
</div>

<div class="enables">Potential triggers:</div>

<div class="blist blist--compact">
  <B sm>Out-of-band attachments (e.g. admins)</B>
  <B sm>Multiple CSI drivers competing for slots on one node</B>
  <B sm>Non-CSI consumers: network interfaces, GPUs / specialized hardware</B>
</div>

---
layout: feature
heading: "Declarative Validation with validation-gen ✅"
kep: KEP-5073
kepUrl: https://github.com/kubernetes/enhancements/issues/5073
lead: "Replace manually written validation logic with generation at compile time using tags at API definition."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="What it does" kind="green">
    <div class="blist blist--compact">
      <B sm>Replaces hand-written validation logic with code generated at compile time from tags on the API definition</B>
      <B sm>We plan on leveraging this within <strong>Gardener</strong> as well, in the context of the 1.36 support implementation efforts</B>
    </div>
  </Col>
  <VSep />
  <Col head="Validation tags on the type" kind="green">

```go
// ReplicationControllerSpec is the specification
// of a replication controller.
type ReplicationControllerSpec struct {
    // +k8s:optional
    // +k8s:minimum=0
    Replicas *int32 `json:"replicas,omitempty"`

    // +k8s:optional
    // +k8s:minimum=0
    MinReadySeconds int32 `json:"minReadySeconds,omitempty"`
    // ...
}
```

  </Col>
</Cols>

---
layout: section
num: "02"
heading: "Beta Bloom 🌸"
---

---
layout: feature
heading: "Separate kubectl User Preferences from Cluster Configs ⚙️"
kep: KEP-3104
kepUrl: https://github.com/kubernetes/enhancements/issues/3104
lead: "Introduces <code>kuberc</code> - user preferences / customizations for <code>kubectl</code>, kept separate from cluster config."
badge: Beta
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="What it does" kind="blue">
    <div class="blist blist--compact">
      <B sm>Introduces <code>kuberc</code></B>
      <B sm>Allows user preferences / customizations for <code>kubectl</code></B>
      <B sm>Define command <strong>aliases</strong> and per-command <strong>defaults</strong></B>
    </div>
  </Col>
  <VSep />
  <Col head="Example kuberc" kind="blue">

```yaml
apiVersion: kubectl.config.k8s.io/v1beta1
kind: Preference
aliases:
  - name: getdbprod
    command: get
    prependArgs:
    - pods
    options:
    - name: labels
      default: what=database
    - name: namespace
      default: us-2-production
defaults:
  - command: apply
    options:
      - name: server-side
        default: "true"
  - command: delete
```

  </Col>
</Cols>

---
layout: feature
heading: "Statusz / Flagz for Kubernetes Components 📈"
kep: KEP-4827 / 4828
kepUrl: https://github.com/kubernetes/enhancements/issues/4827
lead: "Adds <code>statusz</code> / <code>flagz</code> endpoints to components - easier observability of status / configuration without SSH or control-plane access."
badge: Beta
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="/statusz" kind="blue">

```bash
❯ k get --raw '/statusz'

apiserver statusz
Warning: This endpoint is not meant to be
machine parseable ... debugging purposes only.

Started: Fri Jul 24 09:50:44 UTC 2026
Up: 0 hr 00 min 11 sec
Go version: go1.26.2
Binary version: 1.36.1
Emulation version: 1.36
Paths: /flagz /healthz /livez /metrics
       /readyz /statusz /version
```

  </Col>
  <VSep />
  <Col head="/flagz" kind="blue">

```bash
❯ k get --raw '/flagz'

apiserver flagz
Warning: This endpoint is not meant to be
machine parseable ... debugging purposes only.
admission-control: []
admission-control-config-file:
advertise-address: 172.18.0.2
aggregator-reject-forwarding-redirect: true
allow-metric-labels: []
allow-metric-labels-manifest:
allow-privileged: true
```

  </Col>
</Cols>

---
layout: feature
heading: "Constrained Impersonation 🎭"
kep: KEP-5284
kepUrl: https://github.com/kubernetes/enhancements/issues/5284
lead: "Finer grained control over who can impersonate whom - four scoped impersonation verbs."
badge: Beta
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="Scoped verbs" kind="blue">
    <div class="blist blist--compact">
      <B sm><code>impersonate:user-info</code> - generic users only (users/uids/groups/extras). <em>Not</em> nodes (<code>system:node:</code>) or SAs (<code>system:serviceaccount:</code>)</B>
      <B sm><code>impersonate:serviceaccount</code> - a specific SA by <code>namespace/name</code></B>
      <B sm><code>impersonate:arbitrary-node</code> - any node by name</B>
      <B sm><code>impersonate:associated-node</code> - only the node the impersonator runs on (name via downward API)</B>
    </div>
  </Col>
  <VSep />
  <Col head="Example ClusterRole" kind="blue">

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: constrained-impersonate-only-someUser
rules:
- apiGroups:
  - authentication.k8s.io
  resources:
  # allowed: users/groups/userextras/uids
  - users
  resourceNames:
  - someUser
  verbs:
  - impersonate:user-info
```

  </Col>
</Cols>

---
layout: feature
heading: "Relaxed Validation for Service Names ✅"
kep: KEP-5311
kepUrl: https://github.com/kubernetes/enhancements/issues/5311
lead: "Service name validation switches from <code>NameIsDNS1035Label</code> to <code>NameIsDNSLabel</code>."
badge: Beta
state: ""
---

<div class="blist">
  <B>Service names can now start with a number</B>
  <B>e.g. <code>1someservice</code> is now allowed</B>
  <B>Aligns with other resource name validations</B>
</div>

---
layout: feature
heading: "Node Declared Features 🚩"
kep: KEP-5328
kepUrl: https://github.com/kubernetes/enhancements/issues/5328
lead: "Formerly Node Capabilities - helps e.g. scheduling avoid mistakes in clusters with version skew."
badge: Beta
state: ""
---

<div class="enables">Nodes advertise which features they support via <code>status.declaredFeatures</code></div>

```bash
❯ k get no kind-control-plane -oyaml | yq .status.declaredFeatures
- ExtendWebSocketsToKubelet
- InPlacePodLevelResourcesVerticalScaling
- InPlacePodVerticalScalingInitContainers
- RestartAllContainersOnContainerExits
```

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
