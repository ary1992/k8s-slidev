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
heading: "Admission Policies That Can't Be Deleted ⭐"
kep: KEP-5793
kepUrl: https://github.com/kubernetes/enhancements/issues/5793
lead: "<strong>Problem:</strong> today's admission policies live in etcd - a privileged user can just delete them, and they don't enforce during bootstrap or etcd outages."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Solution: load policies from disk" kind="amber">

<div class="blist blist--compact">
  <B sm>Add one line to <code>AdmissionConfiguration</code>, then drop policy files in that directory</B>
  <B sm>Policy file name must end in <code>.static.k8s.io</code></B>
</div>

```yaml
# AdmissionConfiguration
staticManifestsDir:
  "/etc/kubernetes/admission/policies/"
```

<Callout><strong>Result:</strong> active before the first request · never in etcd · <code>kubectl delete</code> finds nothing · watched for changes - last good config kept if reload fails</Callout>

  </Col>
  <VSep />
  <Col head="An undeletable policy file" kind="amber">

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: "deny-privileged.static.k8s.io"
spec:
  failurePolicy: Fail
  validations:
  - expression: "!object.spec.containers.exists(c,
      c.securityContext.privileged == true)"
    message: "Privileged containers are not allowed"
```

  </Col>
</Cols>

---
layout: feature
heading: "DRA · List Type Attributes 🧩"
kep: KEP-5491
kepUrl: https://github.com/kubernetes/enhancements/issues/5491
lead: "<strong>Problem:</strong> DRA device attributes could only be scalar - one value per attribute. But a CPU may have adjacency to <strong>multiple PCIe roots</strong> - that's a list, not a scalar."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Scenario: co-locate CPU + GPU + NIC on one PCIe root" kind="amber">

```yaml
# ResourceSlice - CPU on TWO PCIe roots
attributes:
  k8s.io/pcieRoot:
    strings: ["pci0000:01", "pci0000:02"]
# GPU: k8s.io/pcieRoot: "pci0000:01"  (scalar)
# NIC: k8s.io/pcieRoot: "pci0000:01"  (scalar)
```

  </Col>
  <VSep />
  <Col head="ResourceClaim: all three share a root" kind="amber">

```yaml
spec:
  requests:
  - name: "cpu"
    exactly: {deviceClassName: cpu.example.com}
  - name: "gpu"
    exactly: {deviceClassName: gpu.example.com}
  - name: "nic"
    exactly: {deviceClassName: nic.example.com}
  constraints:
  - requests: ["cpu", "gpu", "nic"]
    matchAttribute: k8s.io/pcieRoot
```

  </Col>
</Cols>

<Callout>Scheduler picks the intersection <code>pci0000:01</code> ✅ · scalar attributes are treated as single-element lists - fully backward compatible</Callout>

---
layout: feature
heading: "DRA · Node Allocatable Resources 🧮"
kep: KEP-5517
kepUrl: https://github.com/kubernetes/enhancements/issues/5517
lead: "<strong>Problem:</strong> when DRA manages CPU or memory, the scheduler has two separate accounting systems that don't talk to each other - blind to the fact that DRA draws from the same physical resource."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Devices map to node allocatable" kind="amber">

```yaml
devices:
- name: cpu0
  nodeAllocatableResourceMappings:
    cpu:
      direct:
        # claim device = consume 1 real CPU
        allocationMultiplier: "1"
```

<div class="blist blist--compact">
  <B sm><code>NodeResourcesFit</code> and <code>DynamicResources</code> plugins share one ledger - no overcommit</B>
  <B sm>Kubelet uses DRA allocations when setting cgroup limits - correct QoS class</B>
</div>

  </Col>
  <VSep />
  <Col head="Pod status records the allocation" kind="amber">

```yaml
status:
  nodeAllocatableResourceClaimStatuses:
  - resourceClaimName: cpu-claim
    direct:
    - name: cpu
      quantity: "2"
```

  </Col>
</Cols>

---
layout: feature
heading: "DRA · Resource Pool Status 📊"
kep: KEP-5677
kepUrl: https://github.com/kubernetes/enhancements/issues/5677
lead: "<strong>Problem:</strong> no easy way to see how many devices are available in a pool before submitting a workload."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Ask: create a ResourcePoolStatusRequest" kind="amber">

```yaml
apiVersion: resource.k8s.io/v1alpha3
kind: ResourcePoolStatusRequest
metadata:
  name: check-gpus
spec:
  driver: example.com/gpu
  poolName: node-1
  limit: 100
```

  </Col>
  <VSep />
  <Col head="Answer: controller fills in status" kind="amber">

```yaml
status:
  poolCount: 2
  pools:
  - driver: example.com/gpu
    poolName: node-1
    totalDevices: 4
    allocatedDevices: 3
    availableDevices: 1
  conditions:
  - type: Complete
    status: "True"
```

  </Col>
</Cols>

<Callout>Follows the CSR pattern · requests auto-deleted after 1h (completed) or 24h (pending)</Callout>

---
layout: feature
heading: "DRA · ResourceClaims for Workloads 🎟️"
kep: KEP-5729
kepUrl: https://github.com/kubernetes/enhancements/issues/5729
lead: "<strong>Problem:</strong> <code>reservedFor</code> in a ResourceClaim is
  limited to <strong>256 entries</strong> - and every pod must reference the
  claim individually by name."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Attach claims to the PodGroup, not each Pod" kind="amber">

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: my-podgroup-1
spec:
  resourceClaims:
  - name: pg-claim
    resourceClaimTemplateName: pg-claim-template
```

<div class="blist blist--compact">
  <B sm>Pod just uses the same name - controller matches and wires it up</B>
</div>

```yaml
spec:
  resourceClaims:
  - name: pg-claim
    resourceClaimTemplateName: pg-claim-template
```

  </Col>
  <VSep />
  <Col head="What changes" kind="amber">

<div class="blist blist--compact">
  <B sm><code>reservedFor</code> references the PodGroup - not each individual pod</B>
  <B sm>ResourceClaim owned by the PodGroup via <code>ownerReferences</code> - auto-deleted when the group is deleted</B>
  <B sm>The pod's claim "must have the same name and refer to the same ResourceClaim or ResourceClaimTemplate"</B>
</div>

  </Col>
</Cols>

---
layout: feature
heading: "Gang Scheduling · Topology Aware 🗺️"
kep: KEP-5732
kepUrl: https://github.com/kubernetes/enhancements/issues/5732
lead: "<strong>KEP-5732 · 5710 · 5547</strong> - AI/ML training jobs need all N pods scheduled atomically, or not at all."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="TopologyAwareWorkloadScheduling" kind="amber">

<div class="quote">"Distributed workloads...often require high-bandwidth and low-latency communication between multiple pods to function efficiently."</div>

<div class="blist blist--compact">
  <B sm>Without topology awareness, workloads fragment across disparate network domains, degrading performance</B>
  <B sm>Adds <code>SchedulingConstraints</code> to PodGroup - embedded in kube-scheduler, no external system needed</B>
</div>

```yaml
# New field on PodGroup spec:
spec:
  schedulingConstraints:
    topology:
    # all pods must land in the same rack
    - key: "topology.kubernetes.io/rack"
```

  </Col>
  <VSep />
  <Col head="Scheduler algorithm - three phases" kind="amber">

<div class="steps">
  <Step n="1"><strong>Placement Generation</strong> - find candidate node subsets matching topology label values</Step>
  <Step n="2"><strong>Feasibility Check</strong> - validate all required pods fit within each placement</Step>
  <Step n="3"><strong>Scoring &amp; Selection</strong> - evaluate placements; pick the highest-scoring option</Step>
</div>

  </Col>
</Cols>

---
layout: feature
heading: "Gang Scheduling · Workload-Aware Preemption 🛡️"
kep: KEP-5710
kepUrl: https://github.com/kubernetes/enhancements/issues/5710
lead: "Tightly-coupled workloads require ongoing communication between pods to make progress - so disrupting a single pod effectively disrupts the whole workload."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Priority &amp; disruption at workload level" kind="amber">

<div class="quote">"Tightly-coupled workloads can require ongoing communication between multiple pods to make progress...disrupting a single pod of such workload effectively disrupts the whole workload."</div>

<div class="blist blist--compact">
  <B sm>Extends the <code>Workload</code> and <code>PodGroup</code> APIs with priority and disruption mode</B>
</div>

```go
type PodGroupSpec struct {
  // priority at workload level, not per-pod
  PriorityClassName *string
  Priority          *int32
  // Single = pods disrupted independently
  // All    = all pods disrupted together
  DisruptionMode    *DisruptionMode
}
```

  </Col>
  <VSep />
  <Col head="Algorithm" kind="amber">

<div class="blist blist--compact">
  <B sm>Sort potential victim pod groups by priority</B>
  <B sm>Attempt to reprieve highest-priority victims while keeping placement feasible</B>
  <B sm>Pod groups preempted as a unit when <code>DisruptionMode=All</code></B>
</div>

<Callout>Backward compatible - individual pods unaffected.</Callout>

  </Col>
</Cols>

---
layout: feature
heading: "Gang Scheduling · Job Integration 🎯"
kep: KEP-5547
kepUrl: https://github.com/kubernetes/enhancements/issues/5547
lead: "Parallel applications (AI/ML training, MPI jobs) that require all pods to run together or none - gang scheduling - previously had no native Job-level scheduling control."
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="WorkloadWithJob" kind="amber">

<div class="blist blist--compact">
  <B sm>Adds a new <code>spec.scheduling</code> field to <code>batch/v1</code> Jobs</B>
  <B sm>The Job controller translates it into <code>Workload</code> and <code>PodGroup</code> objects automatically</B>
  <B sm>Without <code>spec.scheduling</code>, a Job defaults to <code>Basic</code> scheduling - fully backward compatible</B>
</div>

  </Col>
  <VSep />
  <Col head="batch/v1 Job with gang scheduling" kind="amber">

```yaml
spec:
  parallelism: 4
  completions: 4
  completionMode: Indexed
  scheduling:
    schedulingPolicy:
      gang: {}      # minCount defaults to parallelism (4)
    schedulingConstraints:
      topology:
      - level: "topology.kubernetes.io/zone"
    disruptionMode:
      all: {}       # all pods disrupted together
```

  </Col>
</Cols>

---
layout: feature
heading: "Sharded List and Watch 📊"
kep: KEP-5866
kepUrl: https://github.com/kubernetes/enhancements/issues/5866
lead: "\"Every replica still receives the full stream of events, paying the CPU and network cost to deserialize everything, only to discard items not belonging to their shard.\""
badge: Alpha
state: "New in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Server-side sharded event streams" kind="amber">

<div class="blist blist--compact">
  <B sm>Clients request a filtered event stream using a <code>shardSelector</code></B>
  <B sm>Server hashes <code>object.metadata.uid</code> with FNV-1a and dispatches only matching events</B>
  <B sm>Multiple ranges supported via <code>||</code></B>
  <B sm>Use case: sharded <code>kube-state-metrics</code> across a large cluster</B>
</div>

  </Col>
  <VSep />
  <Col head="Request a shard range" kind="amber">

```
GET /api/v1/pods?watch=true
  &shardSelector=shardRange(
    object.metadata.uid,
    '0x0000000000000000',
    '0x8000000000000000')

# Replica 0 gets pods in [0x0, 0x8000...]
# Replica 1 gets       [0x8000..., 0xffff...]
```

  </Col>
</Cols>

---
layout: feature
heading: "Native Histograms &amp; CRI List Streaming 📈"
kep: KEP-5808 / 5825
kepUrl: https://github.com/kubernetes/enhancements/issues/5808
badge: Alpha
state: "Both new in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="KEP-5808 · NativeHistograms" kind="amber">

<div class="blist blist--compact">
  <B sm>Classic histograms: fixed buckets - requests completing in 1µs and 4ms fall in the same bucket; that 4000x difference is invisible</B>
  <B sm>Each histogram creates multiple time series - high storage at scale</B>
  <B sm>Native histograms: exponential bucket boundaries, ~10x storage reduction</B>
  <B sm><strong>Both formats exposed simultaneously</strong> - format depends on the client <code>Accept</code> header</B>
  <B sm>Requires Prometheus 3.x with <code>scrape_native_histograms: true</code></B>
</div>

  </Col>
  <VSep />
  <Col head="KEP-5825 · CRIListStreaming" kind="amber">

<div class="quote">"CRI's List* RPCs currently return all results in a single unary response...responses exceeding the gRPC limit (16 MB) cause complete RPC failures"</div>

<div class="blist blist--compact">
  <B sm>Triggered at ~11,000 containers or ~14,000 pod sandboxes</B>
  <B sm>New <code>StreamContainers</code> / <code>StreamPodSandboxes</code> RPCs send one item per message</B>
  <B sm>Kubelet aggregates into a single list - existing callers unaffected</B>
  <B sm>Falls back to unary RPC if the runtime doesn't support streaming</B>
</div>

  </Col>
</Cols>

---
layout: feature
heading: "Pod-Level Resource Managers 📐"
kep: KEP-5526
kepUrl: https://github.com/kubernetes/enhancements/issues/5526
lead: "The Kubelet's Topology, CPU, and Memory Managers operate per-container and cannot use <code>pod.spec.resources</code> as the basis for NUMA alignment. For high-performance workloads, minimizing latency requires all pod resources on the same NUMA node."
badge: Alpha
state: "New in v1.36 - requires <code>PodLevelResources</code> + <code>PodLevelResourceManagers</code> gates · static CPU / Static memory policies only"
---

<Cols class="feature__cols--code">
  <Col head="Two alignment models" kind="amber">

<div class="blist blist--compact">
  <B sm><strong>Pod scope</strong> - secures a single NUMA-aligned pool for the whole pod; partitioned into exclusive slices for Guaranteed containers and a shared pool for the rest</B>
  <B sm><strong>Container scope</strong> - per-container alignment preserved; non-Guaranteed containers run in the node shared pool</B>
</div>

<Callout>Lets ML engineers deploy a training container with sidecars where the primary container gets exclusive NUMA-aligned resources and helpers share the remaining pool - all within one <code>Guaranteed</code> pod.</Callout>

  </Col>
  <VSep />
  <Col head="Pod scope - one NUMA hint from pod.spec.resources" kind="amber">

```yaml
spec:
  resources:            # Pod-level budget - sole
    requests: {cpu: "4", memory: "4Gi"}   # QoS determinant
    limits:   {cpu: "4", memory: "4Gi"}
  containers:
  - name: container-1   # Guaranteed - exclusive 2 CPUs
    resources:
      requests: {cpu: "2", memory: "2Gi"}
      limits:   {cpu: "2", memory: "2Gi"}
  - name: container-2   # Shares remaining 2 CPUs
    image: example-image
```

  </Col>
</Cols>

---
layout: feature
heading: "ImageVolume With Digest 🔖"
kep: KEP-5365
kepUrl: https://github.com/kubernetes/enhancements/issues/5365
lead: "ImageVolume digests were not advertised in pod status - unlike container image digests - making monitoring, GitOps workflows, and live-migration use cases impossible."
badge: Alpha
state: "New in v1.36 - requires CRI support (containerd, CRI-O)"
---

<Cols class="feature__cols--code">
  <Col head="New ImageRef field on VolumeMountStatus" kind="amber">

```yaml
# status.containerStatuses[i].volumeMounts[j]
volumeMounts:
- name: my-image-volume
  mountPath: /mnt/image
  # ← new field
  imageRef: "registry.io/app@sha256:abc123..."
```

  </Col>
  <VSep />
  <Col head="Notes" kind="amber">

<div class="quote">"ImageRef is the digest of the image used for this volume. It should have a value that's similar to the pod's status.containerStatuses[i].imageID."</div>

<div class="blist blist--compact">
  <B sm>Field is optional - only populated for <code>ImageVolume</code> sources</B>
  <B sm>Digest matches the container's <code>imageID</code> format</B>
</div>

  </Col>
</Cols>


---
layout: feature
heading: "Ops &amp; Storage 🛠️"
kep: KEP-5366 / 5541
kepUrl: https://github.com/kubernetes/enhancements/issues/5366
badge: Alpha
state: "Both new in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="KEP-5366 · ControllerManagerReleaseLeaderElectionLockOnExit" kind="amber">

<div class="blist blist--compact">
  <B sm>Old behavior: on lost leadership the component shuts down and waits for the kubelet to detect it's unhealthy and restart it - unnecessary overhead</B>
  <B sm>Now: the leader actively releases the Lease object when its context is cancelled, instead of waiting for TTL expiry</B>
  <B sm>Faster failover without waiting for TTL; controllers terminate without leaking goroutines</B>
</div>

```
Before:  SIGTERM → hold lock
         → wait TTL → standby elected
After:   SIGTERM → release lock
         → standby elected faster
```

  </Col>
  <VSep />
  <Col head="KEP-5541 · PersistentVolumeClaimUnusedSinceTime" kind="amber">

<div class="blist blist--compact">
  <B sm>A new <code>Unused</code> condition on PVC status, managed by the PVC protection controller in kube-controller-manager</B>
  <B sm><code>lastTransitionTime</code> = the "unused since" timestamp</B>
</div>

```yaml
# Last Pod deleted or terminal:
status:
  conditions:
  - type: Unused
    status: "True"
    reason: NoPodsUsingPVC
    lastTransitionTime: "2026-07-01..."
# New Pod starts referencing:
  - type: Unused
    status: "False"
    reason: PodUsingPVC
```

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
heading: "StrictIPCIDRValidation - On By Default ⚠️"
kep: KEP-4858
kepUrl: https://github.com/kubernetes/enhancements/issues/4858
lead: "kube-apiserver now rejects four previously-accepted IP / CIDR patterns that are ambiguous across parsers."
badge: Breaking
state: "Gate <code>StrictIPCIDRValidation</code> enabled by default in v1.36"
---

| Pattern | Example | Why rejected |
|---|---|---|
| IPv4 with leading zeros | `012.000.001.002` | decimal vs octal ambiguity (CVE-2021-29923) |
| IPv4-mapped IPv6 | `::ffff:1.2.3.4` | ambiguous cross-system interpretation |
| Interface address CIDR | `192.12.2.8/24` (host bits set) | context-dependent: use `192.12.2.0/24` |
| Zone identifiers | `fe80::1234%eth0` | network interface spec not valid in API |

<Callout kind="amber"><strong>Action:</strong> audit Shoot CIDRs, node CIDRs, and service CIDRs for these patterns before upgrading to 1.36.</Callout>

---
layout: feature
heading: "Deprecating Service.spec.externalIPs 🧼"
kep: KEP-5707
kepUrl: https://github.com/kubernetes/enhancements/issues/5707
lead: "<strong>Phase 1 in v1.36:</strong> deprecation warnings when the field is used; the <code>AllowServiceExternalIPs</code> gate is introduced (default <strong>true</strong> - no immediate breakage)."
badge: Breaking
state: "Deprecation begins in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Why deprecated - three problems" kind="red">

<div class="blist blist--compact">
  <B sm>"Any user with permission to create or modify Services can claim arbitrary IP addresses, including IPs that may be in use by other systems"</B>
  <B sm>No built-in validation that specified IPs are available, routable, or authorized</B>
  <B sm>Better alternatives exist: LoadBalancer services, Gateway API, Ingress</B>
</div>

  </Col>
  <VSep />
  <Col head="Deprecation timeline" kind="red">

| Version | Change |
|---|---|
| v1.36 | Deprecation warnings · gate = true |
| v1.40 | Gate defaults to **false** · kube-proxy stops supporting externalIPs |
| v1.43 | Gate locked · kube-proxy code removed |

<div class="blist blist--compact">
  <B sm><strong>Migration paths:</strong> LoadBalancer service · Gateway API · Ingress controller</B>
</div>

  </Col>
</Cols>

---
layout: feature
heading: "GitRepoVolumeDriver Locked to Disabled 🗑️"
kep: KEP-5040
kepUrl: https://github.com/kubernetes/enhancements/issues/5040
lead: "\"Remove a vector for remote code execution through an ancient and unmaintained volume plugin.\" CVE-2024-10220 showed it can gain root-level RCE on cluster nodes."
badge: Breaking
state: "Gate locked in v1.36 - code removal planned for v1.39"
---

<Cols class="feature__cols--code">
  <Col head="What changed" kind="red">

| Version | Change |
|---|---|
| v1.33 | gate introduced, **disabled by default** |
| v1.36 | gate **locked** - can no longer re-enable |
| v1.39 | code removal and gate elimination |

<div class="blist blist--compact">
  <B sm>Pods with <code>gitRepo</code> volumes are admitted by kube-apiserver but kubelet <strong>fails to run them</strong> with an error</B>
</div>

  </Col>
  <VSep />
  <Col head="Migration: initContainer + emptyDir" kind="red">

```yaml
initContainers:
- name: git-sync
  image: registry.k8s.io/git-sync/git-sync:v4
  args: ["--repo=https://github.com/...",
         "--root=/git"]
  volumeMounts:
  - name: git-data
    mountPath: /git
volumes:
- name: git-data
  emptyDir: {}
```

  </Col>
</Cols>

---
layout: feature
heading: "Removed APIs 🗑️"
kep: KEP-2702 + others
kepUrl: https://github.com/kubernetes/enhancements/issues/2702
badge: Breaking
state: "Removed in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="autoscaling/v2beta1 &amp; v2beta2 removed" kind="red">

<div class="blist blist--compact">
  <B sm>Both deprecated when <code>autoscaling/v2</code> went GA in v1.23 (KEP-2702) - v1.36 is the removal milestone</B>
  <B sm>"Any HPA objects stored in your code repository (all your YAML files) must stop using the v2beta1 format"</B>
</div>

| v2beta | v2 stable |
|---|---|
| `Min` / `Max` | `MinChange` / `MaxChange` |
| `Disabled` | `ScalingDisabled` |
| `Resource` (container) | `PodResource` |

  </Col>
  <VSep />
  <Col head="scheduling.k8s.io/v1alpha1 removed" kind="red">

<div class="blist blist--compact">
  <B sm>Replaced by <code>v1alpha2</code>: v1alpha1 embedded PodGroups in <code>Workload</code> spec - "challenges around immutability, scaling, and lifecycle"</B>
</div>

| | v1alpha1 | v1alpha2 |
|---|---|---|
| PodGroup | embedded | standalone |
| Pod ref | `spec.workloadRef` | `spec.schedulingGroup` |
| field | `podGroups` | `podGroupTemplates` |

<div class="blist blist--compact">
  <B sm>Existing <code>PodGroup</code> objects remain in etcd but are ignored - no automatic migration</B>
</div>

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
kep: "PR #14924"
kepUrl: https://github.com/gardener/gardener/pull/14924
---

<Cols>
  <Col head="Core support" kind="green">
    <B sm><a class="link" href="https://github.com/gardener/gardener/pull/14924">#14924</a> - <strong>Core support PR</strong></B>
    <B sm>Feature gates, API groups, admission plugins, controllers updated</B>
    <B sm>DaemonSet helper synced from upstream 1.36</B>
    <B sm>New KCM controllers disabled for workerless shoots (<code>podgroup-protection</code>, <code>resourcepoolstatusrequest</code>)</B>
    <B sm><a class="link" href="https://github.com/gardener/gardener/pull/15002">#15002</a> - <strong>Go dependency bump</strong></B>
    <B sm><code>k8s.io/*</code> → <code>v0.36</code> · <code>sigs.k8s.io/controller-runtime</code> → <code>v0.24</code></B>
    <B sm>Removed APIs: <code>autoscaling/v2beta1</code>, <code>WebhookAdmissionConfiguration/v1alpha1</code>, <code>scheduling/v1alpha1</code></B>
  </Col>
  <VSep />
  <Col head="Tooling, dev &amp; tests" kind="amber">
    <B sm><a class="link" href="https://github.com/gardener/gardener/pull/15126">#15126</a> - <strong>Local dev setup</strong>: <code>kindest/node</code> image updated to <code>v1.36.1</code></B>
    <B sm><a class="link" href="https://github.com/gardener/gardener/pull/15221">#15221</a> - <strong>Testing</strong>: envtest used in integration tests updated to 1.36</B>
    <B sm><a class="link" href="https://github.com/gardener/gardener/pull/15358">#15358</a> - <strong>e2e Test</strong>: e2e tests running with Kubernetes v1.36</B>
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
