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
heading: "ManifestBasedAdmissionControlConfig : Admission Policies That Can't Be Deleted ⭐"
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

<!--
KEP-5793 · https://www.kubernetes.dev/resources/keps/5793/

today's admission policies live in etcd. That means there is a window at apiserver startup where no policies are enforced — etcd might not be ready yet. And a privileged user can simply delete the policy you're counting on.

The solution is adding one line in AdmissionConfiguration — staticManifestsDir. The apiserver reads every file in that directory at startup, before it serves its first request. It won't mark itself Ready until all files load cleanly.

The YAML shows what a policy file looks like. The name ends in .static.k8s.io — that suffix is reserved, so no one can create a REST-based object with the same name. The policy itself uses a CEL expression to reject pods with privileged containers, with failurePolicy: Fail meaning the pod is denied if the policy check cannot complete.

Manifest-based objects use a reserved .static.k8s.io suffix that cannot be used by REST-based objects. When the feature gate is enabled, creation of REST-based admission objects with names ending in .static.k8s.io is blocked. Objects loaded from disk are not exposed via the REST API that means kubectl delete command will not work in this case.

-->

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

<!--
KEP-5491 · https://www.kubernetes.dev/resources/keps/5491/

DRA attributes were scalar — one value per attribute. But for certain types of topological relationships, scalar values are insufficient.  a CPU may have adjacency to multiple PCIe roots.

The CPU device has a list attribute — two PCIe roots. The GPU and NIC each have a single PCIe root, which still works because scalar values are treated as single-element lists.

The second block shows the ResourceClaim. It requests one CPU, one GPU, and one NIC. The constraint — matchAttribute: k8s.io/pcieRoot — means the intersection of all the list values among these three candidate devices must be non-empty. In other words, all three must share at least one common PCIe root.

cpu-0 has [pci0000:01, pci0000:02], gpu-0 has pci0000:01, nic-0 has pci0000:01. The intersection is pci0000:01 — constraint satisfied.

For backward compatibility scalar values are treated as single-element lists, so existing device drivers work without any changes.
-->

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

<!--
KEP-5517 · https://www.kubernetes.dev/resources/keps/5517/

when DRA manages CPU or memory, the scheduler has two separate accounting systems that don't talk to each other. The same underlying physical resource is advertised and consumed through two parallel, uncoordinated mechanisms.

One of the failure schenario from the KEP:

scheduler-level oversubscription. The NodeResourcesFit plugin tracks standard requests, the DynamicResources plugin tracks DRA allocations — independently. The scheduler is completely blind to the fact that the DRA draws from the same physical resource. As a result it places more pods than the node can physically support.


The fix shown in the first YAML block: devices declare how they map to node allocatable resources using nodeAllocatableResourceMappings field. The NodeResourcesFit and DynamicResources plugins then synchronize their accounting into a single authoritative ledger. 

The kubelet incorporates DRA allocations when configuring cgroups, and the pod status records the actual allocation in nodeAllocatableResourceClaimStatuses. The quantity "2" means 2 devices were allocated, each with allocationMultiplier "1" — so 2 CPUs deducted from node allocatable.
-->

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

<!--
KEP-5677 · https://www.kubernetes.dev/resources/keps/5677/

"There is no easy way to see how many devices are available". ResourceSlices store capacity data and ResourceClaims track consumption, but there is no API-level distinction between available and allocated capacity. The KEP introduces ResourcePoolStatusRequest

you can create a ResourcePoolStatusRequest, specify the driver and optional pool name, and the controller fills in the status with totalDevices, allocatedDevices, and availableDevices. You get the answer in one API call.

It follows Certificate Signing Request pattern means the controller processes each request exactly once — it skips requests that already have status. The auto-deletion (1h for completed, 24h for pending) means no manual cleanup.
-->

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

<!--
KEP-5729 · https://www.kubernetes.dev/resources/keps/5729/

The current limit of 256 entries in a ResourceClaim's status.reservedFor list means a device can be shared by up to 256 pods. This KEP targets the use case where a user wants to share a single ResourceClaim among more than 256 pods. That opens up the possibility for DRA to orchestrate scheduling large groups of pods that all share a large device.


yaml example:
attach ResourceClaims to the PodGroup, not each pod. The controller creates one ResourceClaim from the template for the group.

The pod's claim uses the same name and refers to the same ResourceClaim or ResourceClaimTemplate as the PodGroup's claim. The controller then wires the reservation to the PodGroup rather than to each pod, bypassing the 256 limit entirely.

reservedFor now references one PodGroup entry instead of potentially hundreds of pod entries. And the ResourceClaim is owned by the PodGroup via ownerReferences — so when the PodGroup is deleted, the claim is cleaned up automatically.
-->

---
layout: feature
heading: "Gang Scheduling · Topology Aware 🗺️"
kep: KEP-5732
kepUrl: https://github.com/kubernetes/enhancements/issues/5732
lead:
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

<!--
KEP-5732: distributed workloads requiring high-bandwidth and low-latency communication between multiple pods to function efficiently. 

"workloads may be fragmented across disparate network domains, drastically degrading performance and wasting the potential of expensive hardware."

New field schedulingConstraints is introduced on PodGroup spec where we can specify the node label under topology key

The algorithm operates in three phases: 

placement generation identifies candidate node subsets where all pods can land; 

feasibility checking validates whether all required pods fit; 

scoring and selection picks the highest-scoring placement.
-->

---
layout: feature
heading: "Gang Scheduling · Workload-Aware Preemption 🛡️"
kep: KEP-5710
kepUrl: https://github.com/kubernetes/enhancements/issues/5710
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

<!--
KEP-5710: Tightly-coupled workloads require ongoing communication between pods to make progress - so disrupting a single pod effectively disrupts the whole workload.

The core problem is that the existing preemption mechanism doesn't address these needs due to its pod-centric nature. When a single pod of a coordinated workload is preempted, "even if the rest of the pods are still running, they are not able to make any progress." So pod-level preemption wastes resources — the surviving pods keep running but do nothing useful.

the DisruptionMode field on PodGroupSpec controls whether pods in a group preempt together (All — the whole group is preempted as a unit) or independently (Single — current pod-by-pod behavior). The PriorityClassName and Priority fields allow priority to be set at the workload level rather than duplicated on every pod. 

The algorithm sorts potential victims by priority and attempts to reprieve the highest-priority victims while keeping the placement feasible.
-->

---
layout: feature
heading: "Gang Scheduling · Job Integration 🎯"
kep: KEP-5547
kepUrl: https://github.com/kubernetes/enhancements/issues/5547
lead: "Parallel applications that require all pods to
  run together or none - gang scheduling - previously had no native Job-level
  scheduling control."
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

<!--
KEP-5547: The Job Controller historically created pods independently without workload-aware scheduling constraints. The v1.36 alpha brought gang scheduling to the Job controller and resolves that gap.

The spec.scheduling field on batch/v1 Job is the key addition.

The YAML is a batch/v1 Job with spec.scheduling added.

parallelism: 4 and completions: 4 — this is a standard indexed Job with 4 workers.

schedulingPolicy.gang: {} — enables gang scheduling. minCount is not set, so it defaults to parallelism (4). This means all 4 pods must be schedulable at the same time or none are scheduled.

schedulingConstraints.topology[].level: "topology.kubernetes.io/zone" — all 4 pods must land in the same zone. The level field maps to a node label key used to identify the topology domain.

disruptionMode.all: {} — if any pod in this Job needs to be preempted, all pods in the group are preempted together rather than one at a time. This prevents the situation where remaining pods are running but making no progress.

When spec.scheduling is omitted, the controller resolves to Basic scheduling.
-->

---
layout: feature
heading: "Sharded List and Watch 📊"
kep: KEP-5866
kepUrl: https://github.com/kubernetes/enhancements/issues/5866
lead: "\"Every replica still receives the full stream of events, paying the CPU
  and network cost to deserialize everything, only to discard items not
  belonging to their shard.\""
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

<!--
KEP-5866: 
Controllers like kube-state-metrics already implement horizontal sharding, but every replica still receives the full stream of events, paying the CPU and network cost to deserialize everything, only to discard items not belonging to their shard. 
This results in wasted network bandwidth (N replicas × full stream) and wasted CPU and memory on processing irrelevant events. 

The shardSelector query parameter moves filtering upstream to the API server. 
Replica 0 gets only pods whose UID hash falls in the lower half, Replica 1 gets the upper half. 
The hash uses FNV-1a on metadata.uid, consistent across all apiserver replicas. 
Multiple ranges can be specified with || for more flexible partitioning.
-->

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

<!--
KEP-5808: 
Classic histograms have two problems. The first is storage — every histogram creates one time series per bucket, plus _count and _sum. Multiply that across hundreds of Kubernetes metrics and it adds up quickly.

The second problem is accuracy. Buckets are fixed at compile time, so if your actual data doesn't align with them, you lose resolution. for example — a request taking 1 microsecond and one taking 4 milliseconds both fall into the same le="0.005" bucket. That's a 4000x difference in latency that becomes completely invisible to you.

Native histograms solve both: exponential bucket boundaries adjust automatically to the data, and you get far fewer time series. 
both formats are exposed at the same time — clients that ask for native format get it, older clients get classic buckets. 
Native histograms are supported from Prometheus 2.40+; 
from Prometheus 3.0+ they are a stable feature and can be enabled per-job with scrape_native_histograms: true.

KEP-5825:
CRI List* RPCs return all results in a single unary response with no way to break up large result sets. 
The KEP documents two real GitHub issues — gRPC limit exceeded at ~11,000 containers and ~14,000 pod sandboxes. When the 16 MB limit is hit, the RPC fails completely, not gracefully.

new StreamContainers and StreamPodSandboxes RPCs send one item per message. The runtime sends nil when done, closing the stream. 
Kubelet aggregates into a single list so existing callers are unaffected. 
If the runtime returns UNIMPLEMENTED, kubelet falls back to the unary RPC automatically.
-->

---
layout: feature
heading: "Pod-Level Resource Managers 📐"
kep: KEP-5526
kepUrl: https://github.com/kubernetes/enhancements/issues/5526
lead: "The Kubelet's Topology, CPU, and Memory Managers operate per-container
  and cannot use <code>pod.spec.resources</code> as the basis for
  NUMA(Non-Uniform Memory Access) alignment. For high-performance workloads,
  minimizing latency requires all pod resources on the same NUMA node."
badge: Alpha
state: "New in v1.36 - requires <code>PodLevelResources</code> +
  <code>PodLevelResourceManagers</code> gates · static CPU / Static memory
  policies only"
---

<Cols class="feature__cols--code">
  <Col head="Two alignment models" kind="amber">

<div class="blist blist--compact">
  <B sm><strong>Pod scope</strong> - secures a single NUMA-aligned pool for the whole pod; partitioned into exclusive slices for Guaranteed containers and a shared pool for the rest</B>
  <B sm><strong>Container scope</strong> - per-container alignment preserved; non-Guaranteed containers run in the node shared pool</B>
</div>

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

<!--
KEP-5526: 
The Kubelet's Topology, CPU, and Memory Managers operate per-container and cannot use pod.spec.resources as the basis for NUMA alignment.  
Minimizing memory and CPU latency is best achieved by ensuring all of a pod's resources are allocated from the same NUMA node.

The two models . 
Pod scope secures a single NUMA-aligned pool for the whole pod, then partitions it — guaranteed containers get exclusive slices, the rest share what remains. 
Container scope preserves the existing per-container alignment behavior.

Here is an example yaml:
The pod-level budget is 4 CPUs total. 
container-1 requests 2 CPUs with matching limits — making it Guaranteed — so it gets an exclusive 2-CPU allocation. container-2 has no resource requests, so it shares the remaining 2 CPUs from the pod pool.

both PodLevelResources and PodLevelResourceManagers feature gates must be enabled, and only static CPU Manager and Static Memory Manager policies are supported.
-->

---
layout: feature
heading: "ImageVolume With Digest 🔖"
kep: KEP-5365
kepUrl: https://github.com/kubernetes/enhancements/issues/5365
lead: "ImageVolume digests were not advertised in pod status - unlike container
  image digests - making monitoring, GitOps workflows, and live-migration use
  cases impossible."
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

<!--
KEP-5365: 
ImageVolume digests were not advertised in pod status — unlike container image digests, making monitoring, GitOps workflows, and live-migration in KubeVirt difficult. Container image digests are already available in containerStatuses, and ImageVolumes should have the same capability for the same reasons.

new field — ImageRef in VolumeMountStatus. 
ImageRef is the digest of the image used for this volume. It should have a value that's similar to the pod's status.containerStatuses[i].imageID. 
The field is optional and only populated for ImageVolume sources — other volume types leave it empty. 
It requires CRI support since the digest must be passed from the runtime through to kubelet.
-->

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

<!--
KEP-5366 — left column:
 When the component loses its leader lock, it shuts down and waits for kubelet to detect it as unhealthy and restart it. This creates unnecessary computational overhead and prevents graceful shutdown.

The overall idea of this KEP is that the leader actively releases the Lease object when the context is cancelled instead of waiting for TTL expiry.

The before/after diagram shows the behavioral difference. 
Before: SIGTERM arrives, the component holds the lock until the TTL expires, then the standby is finally elected. 
After: SIGTERM arrives, the component actively releases the lock, and the standby can take over immediately.



KEP-5541 — right column:
PersistentVolumeClaims can accumulate over time. When applications are deleted or migrated, their associated PVCs may be left behind, consuming storage resources and incurring costs. Today there is no mechanism within Kubernetes to determine when a PVC was last actively used by a workload.

The reason this is done in Kubernetes rather than externally is that only Kubernetes has accurate knowledge of when a PVC is mounted by a pod, making it the ideal place to track usage.

When the last pod referencing a PVC is deleted or reaches a terminal state, the condition is set to True with Reason NoPodsUsingPVC. When a new pod starts referencing the PVC, it flips back to False with Reason PodUsingPVC.

The lastTransitionTime indicates when the PVC last changed between used and unused states, providing the equivalent of an "unused since" timestamp.
-->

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
lead: "kube-apiserver now rejects four previously-accepted IP / CIDR patterns
  that are ambiguous across parsers."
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

<!--
KEP-4858
StrictIPCIDRValidation enabled by default — means this is a breaking change for any existing API objects with non-strict IP/CIDR values.

Kubeapiserver will now reject the following previously accepted IP/CIDR patterns

Leading zeros in IPv4 — the root of CVE-2021-29923. libc-based code interprets octets with leading zeros as octal values, while Go's older functions ignored them. So "012" could mean 12 in one system and 10 in another.

IPv4-mapped IPv6 like ::ffff:1.2.3.4 — these formats exist for dual-stack transition but mostly cause confusion. Different systems interpret them differently, enabling IP addresses to be smuggled past validation checks.

Interface address CIDRs like 192.12.2.8/24 — host bits are set, meaning the address is not the network address. Different APIs interpret this differently — some treat it as the host address, others as a subnet equivalent. The correct form is 192.12.2.0/24.

Zone identifiers like fe80::1234%eth0 — while valid in some networking contexts, the KEP notes these would confusion, causing interoperability issues.

any Shoot with CIDRs that match one of these four patterns will be rejected by the apiserver after upgrading to 1.36.
-->

---
layout: feature
heading: "Deprecating Service.spec.externalIPs 🧼"
kep: KEP-5707
kepUrl: https://github.com/kubernetes/enhancements/issues/5707
lead: "<strong>Phase 1 in v1.36:</strong> deprecation warnings when the field is
  used; the <code>AllowServiceExternalIPs</code> gate is introduced (default
  <strong>true</strong> - no immediate breakage)."
badge: Breaking
state: "Deprecation begins in v1.36"
---

<Cols class="feature__cols--code">
  <Col head="Why deprecated - three problems" kind="red">

<div class="blist blist--compact">
  <B sm>Any user with permission to create or modify Services can claim arbitrary IP addresses, including IPs that may be in use by other systems</B>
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

<!--
KEP-5707 · https://www.kubernetes.dev/resources/keps/5707/

Why deprecated?
Three problems stated in the KEP. 

The first — any user with permission to create or modify Services can claim arbitrary IP addresses — is a security problem.

Second — no built-in validation — means Kubernetes cannot tell you whether the IP is available, routable, or even authorized for use. 

Third — better alternatives now exist — is why the feature is being deprecated rather than fixed. LoadBalancer services, Ingress, and Gateway API all provide proper abstractions with better operational properties.
-->

---
layout: feature
heading: "GitRepoVolumeDriver Locked to Disabled 🗑️"
kep: KEP-5040
kepUrl: https://github.com/kubernetes/enhancements/issues/5040
lead: "\"Remove a vector for remote code execution through an ancient and
  unmaintained volume plugin.\" CVE-2024-10220 showed it can gain root-level RCE
  on cluster nodes."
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

<!--
KEP-5040 · https://www.kubernetes.dev/resources/keps/5040/

the goal is to remove a attack vector for remote code execution through an ancient and unmaintained volume plugin. CVE-2024-10220 is the concrete evidence: the driver can be exploited to gain root-level remote code execution on cluster nodes.

v1.33 introduced the GitRepoVolumeDriver feature gate and disabled it by default. 
v1.36 is the step on this slide — the gate is locked, meaning users can no longer re-enable it even if they wanted to. 
v1.39 is the final step where the code is removed entirely.

pods with gitRepo volumes are not rejected by the apiserver — they are admitted. But when kubelet tries to run them, it fails with an error message. This means existing workloads will appear to be scheduled but will never start.

recommended migration from the KEP: 
An initContainer running git-sync clones the repository into an emptyDir volume, which is then shared with the main container. The git operation now runs inside a container sandbox, not as a kubelet process on the node.
-->

---
layout: feature
heading: "Removed APIs 🗑️"
kep: KEP-2702 + KEP-5832
kepUrl: https://github.com/kubernetes/enhancements/issues/2702
badge: Breaking
state: "Removed in v1.36"
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="autoscaling/v2beta1 &amp; v2beta2 removed" kind="red">

<div class="blist blist--compact">
  <B sm>Both deprecated when <code>autoscaling/v2</code> went GA in v1.23 (KEP-2702) - v1.36 is the removal milestone</B>
  <B sm>Any HPA objects stored in your code repository (all your YAML files) must stop using the v2beta1 format</B>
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

<!--
KEP-2702 

autoscaling/v2beta1 and v2beta2:
These were deprecated when autoscaling/v2 graduated to GA in v1.23. v1.36 is the removal milestone — they are no longer served by the apiserver at all.

Min and Max are renamed to MinChange and MaxChange to eliminate confusion with SelectPolicy. 
Disabled is renamed to ScalingDisabled for better understanding. 
Resource for container targets is renamed to PodResource.

any HPA objects stored in your code repository must stop using the v2beta1 format.

KEP-5832 
scheduling.k8s.io/v1alpha1:
embedding PodGroups within the Workload spec creates challenges around immutability, scaling, and lifecycle management.

PodGroup was embedded inside Workload spec in v1alpha1 — it is now a standalone resource in v1alpha2. 
The pod reference field changed from spec.workloadRef to spec.schedulingGroup. 
The PodGroup field in Workload spec changed from podGroups to podGroupTemplates.

existing PodGroup objects remain in etcd but are ignored. There is no automatic migration — operators must recreate their PodGroup objects using the new v1alpha2 API.
-->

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

<div class="pr-group">
  <div class="pr-group__title"><a href="https://github.com/gardener/gardener/pull/14924">#14924</a> - <strong>Core support PR</strong></div>
  <div class="blist blist--compact">
    <B sm>Feature gates, API groups, admission plugins, controllers updated</B>
    <B sm>DaemonSet helper synced from upstream 1.36</B>
    <B sm>New KCM controllers disabled for workerless shoots (<code>podgroup-protection</code>, <code>resourcepoolstatusrequest</code>)</B>
  </div>
</div>

<div class="pr-group">
  <div class="pr-group__title"><a href="https://github.com/gardener/gardener/pull/15002">#15002</a> - <strong>Go dependency bump</strong></div>
  <div class="blist blist--compact">
    <B sm><code>k8s.io/*</code> → <code>v0.36</code> · <code>sigs.k8s.io/controller-runtime</code> → <code>v0.24</code></B>
    <B sm>Removed APIs: <code>autoscaling/v2beta1</code>, <code>WebhookAdmissionConfiguration/v1alpha1</code>, <code>scheduling/v1alpha1</code></B>
  </div>
</div>

  </Col>
  <VSep />
  <Col head="Tooling, dev &amp; tests" kind="amber">

<div class="pr-group">
  <div class="pr-group__title"><a href="https://github.com/gardener/gardener/pull/15126">#15126</a> - <strong>Local dev setup</strong></div>
  <div class="blist blist--compact">
    <B sm><code>kindest/node</code> image updated to <code>v1.36.1</code></B>
  </div>
</div>

<div class="pr-group">
  <div class="pr-group__title"><a href="https://github.com/gardener/gardener/pull/15221">#15221</a> - <strong>Testing</strong></div>
  <div class="blist blist--compact">
    <B sm>envtest used in integration tests updated to 1.36</B>
  </div>
</div>

<div class="pr-group">
  <div class="pr-group__title"><a href="https://github.com/gardener/gardener/pull/15358">#15358</a> - <strong>e2e Test</strong></div>
  <div class="blist blist--compact">
    <B sm>e2e tests running with Kubernetes v1.36</B>
  </div>
</div>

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
