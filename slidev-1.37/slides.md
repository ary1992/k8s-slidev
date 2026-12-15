---
theme: default
title: "Kubernetes v1.37 - Garhwal"
info: Kubernetes v1.37 Release Briefing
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
heading: "Pod Certificates 🔐"
kep: KEP-4317
kepUrl: https://github.com/kubernetes/enhancements/issues/4317
lead: "First-class X.509 certificates for pods via projected volumes — the kubelet generates a key pair, submits a <code>PodCertificateRequest</code>, and mounts the signed cert automatically."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="How it works" kind="green">
    <div class="blist blist--compact">
      <B sm>Pod declares a <code>podCertificate</code> projected volume source with a signer and paths</B>
      <B sm>Kubelet generates a key pair on the node and creates a <code>PodCertificateRequest</code> API object</B>
      <B sm>The signer controller (or external issuer) approves and signs the certificate</B>
      <B sm>Certificate + private key are mounted into the container — automatically rotated before expiry</B>
      <B sm>No external PKI, no init containers, no cert-manager required for basic use</B>
    </div>
  </Col>
  <VSep />
  <Col head="Pod spec" kind="green">

```yaml
spec:
  volumes:
  - name: pod-cert
    projected:
      sources:
      - podCertificate:
          signerName: kubernetes.io/kube-apiserver-client
          path: tls.crt
          keyPath: tls.key
  containers:
  - name: app
    volumeMounts:
    - name: pod-cert
      mountPath: /var/run/secrets/pki
      readOnly: true
```

  </Col>
</Cols>

---
layout: feature
heading: "ClusterTrustBundles 🔏"
kep: KEP-3257
kepUrl: https://github.com/kubernetes/enhancements/issues/3257
lead: "Cluster-scoped resources that hold X.509 trust anchors — pods mount them via projected volumes to verify peer certificates without ConfigMap gymnastics."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="What it enables" kind="green">
    <div class="blist blist--compact">
      <B sm>Cluster admins publish CA certificates as <code>ClusterTrustBundle</code> objects</B>
      <B sm>Pods mount the bundle via a projected volume — no manual ConfigMap management</B>
      <B sm>Works together with <strong>Pod Certificates</strong>: issue certs with Pod Certificates, verify with ClusterTrustBundles</B>
      <B sm>Supports multiple signers — each signer owns its bundle, pods select by <code>signerName</code></B>
    </div>
  </Col>
  <VSep />
  <Col head="Mounting a trust bundle in a pod" kind="green">

```yaml
spec:
  volumes:
  - name: trust-bundle
    projected:
      sources:
      - clusterTrustBundle:
          signerName: kubernetes.io/kube-apiserver-client
          path: ca.crt
  containers:
  - name: app
    volumeMounts:
    - name: trust-bundle
      mountPath: /etc/ssl/cluster
      readOnly: true
```

  </Col>
</Cols>

---
layout: feature
heading: "SELinuxMount &amp; SELinuxChangePolicy ⚡"
kep: KEP-1710
kepUrl: https://github.com/kubernetes/enhancements/issues/1710
lead: "Volumes are now mounted with SELinux context labels directly — eliminating the slow recursive relabeling walk that could block pod startup on large volumes."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="The problem: recursive relabeling" kind="green">
    <div class="blist blist--compact">
      <B sm>Old behavior: kubelet recursively relabels every file in the volume on mount</B>
      <B sm>Blocks pod startup for volumes with many files — could take minutes</B>
      <B sm>New: CSI drivers that opt-in advertise <code>seLinuxMount: true</code> — label is passed at mount time instead</B>
    </div>
  </Col>
  <VSep />
  <Col head="SELinuxChangePolicy on the pod" kind="green">

```yaml
spec:
  securityContext:
    seLinuxOptions:
      level: "s0:c123,c456"
    seLinuxChangePolicy: MountOption
    # MountOption → pass label at mount time (fast)
    # Recursive   → relabel files (old behavior)
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: my-pvc
```

  </Col>
</Cols>

---
layout: feature
heading: "metrics.k8s.io API v1 📊"
kep: KEP-5207
kepUrl: https://github.com/kubernetes/enhancements/issues/5207
lead: "The <code>metrics.k8s.io</code> API for node and pod CPU / memory usage graduates to <code>v1</code> after ~9 years as a beta — a stable contract for HPA and <code>kubectl top</code>."
badge: GA
state: ""
---

<div class="blist">
  <B>Provides real-time CPU and memory usage for nodes and pods</B>
  <B>Powers <code>kubectl top nodes</code> / <code>kubectl top pods</code> and resource-based HPA scaling</B>
  <B>API promoted from <code>v1beta1</code> to <code>v1</code> — backward-compatible; existing clients keep working</B>
  <B>Stable API guarantee: no breaking changes without a full deprecation cycle</B>
</div>

```bash
# Node metrics (now v1)
kubectl get --raw /apis/metrics.k8s.io/v1/nodes

# Pod metrics in a namespace
kubectl get --raw /apis/metrics.k8s.io/v1/namespaces/default/pods
```

---
layout: feature
heading: "Storage Version Migration 🔄"
kep: KEP-4192
kepUrl: https://github.com/kubernetes/enhancements/issues/4192
lead: "Automatically migrates stored API objects to new storage versions after upgrades — <code>storagemigration.k8s.io/v1</code> is now GA and enabled by default."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="The problem" kind="green">
    <div class="blist blist--compact">
      <B sm>After upgrading a CRD's storage version, old objects remain encoded in etcd under the previous version</B>
      <B sm>Mixed storage versions cause operational risk and block safe API deprecation</B>
      <B sm><code>StorageVersionMigration</code> re-reads and re-writes each object to convert it to the current storage version</B>
    </div>
  </Col>
  <VSep />
  <Col head="Trigger a migration" kind="green">

```yaml
apiVersion: storagemigration.k8s.io/v1
kind: StorageVersionMigration
metadata:
  name: migrate-widgets
spec:
  resource:
    group: example.com
    version: v1
    resource: widgets
# status.conditions reflect progress:
# Running → Succeeded / Failed
```

  </Col>
</Cols>

---
layout: feature
heading: "DRA: Device Taints &amp; Tolerations 🏷️"
kep: KEP-5055
kepUrl: https://github.com/kubernetes/enhancements/issues/5055
lead: "Mark individual devices as unavailable or under maintenance — only pods that explicitly tolerate the taint can claim them. Mirrors the familiar node taint / toleration model."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="Tainting a device in ResourceSlice" kind="green">

```yaml
devices:
- name: gpu-0
  taints:
  - key: "example.com/needs-maintenance"
    effect: NoAllocate
    # PreferNoAllocate also available
  basic:
    attributes: { ... }
```

<div class="blist blist--compact">
  <B sm><code>NoAllocate</code> blocks new allocations; existing allocations are not evicted</B>
  <B sm><code>PreferNoAllocate</code> discourages but does not prevent new allocations</B>
</div>

  </Col>
  <VSep />
  <Col head="Tolerating the taint in a ResourceClaim" kind="green">

```yaml
spec:
  devices:
    requests:
    - name: gpu
      exactly:
        deviceClassName: gpu.example.com
      tolerations:
      - key: "example.com/needs-maintenance"
        operator: Exists
        effect: NoAllocate
```

  </Col>
</Cols>

---
layout: feature
heading: "DRA: Extended Resources via DRA Driver 🔌"
kep: KEP-5004
kepUrl: https://github.com/kubernetes/enhancements/issues/5004
lead: "DRA drivers can now fulfill <strong>extended resource requests</strong> (<code>vendor.com/gpu: 1</code>) — enabling gradual migration from Device Plugins to DRA without changing pod specs."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="Pod uses unchanged extended resource syntax" kind="green">

```yaml
# No pod spec change required
resources:
  limits:
    vendor.com/gpu: "1"
# Previously: required a Device Plugin
# Now: a DRA driver can fulfil this too
```

<div class="blist blist--compact">
  <B sm>DRA driver advertises which extended resources it handles via <code>ResourceSlice</code></B>
  <B sm>Existing workloads migrate to DRA transparently — no YAML changes</B>
</div>

  </Col>
  <VSep />
  <Col head="DRA driver advertises the resource" kind="green">

```yaml
# ResourceSlice published by the DRA driver
devices:
- name: gpu-0
  basic:
    capacity:
      vendor.com/gpu: "1"  # driver fulfils this request
    attributes: { ... }
```

<Callout>Device Plugin can be decommissioned once all pods use DRA · both paths coexist during migration</Callout>

  </Col>
</Cols>

---
layout: feature
heading: "DRA: ResourceClaim Device Status 📡"
kep: KEP-4817
kepUrl: https://github.com/kubernetes/enhancements/issues/4817
lead: "DRA drivers can now publish device-specific runtime status back to <code>ResourceClaim.status</code> — particularly useful for network devices to report assigned IPs and interface names."
badge: GA
state: ""
---

<div class="enables">Status surfaced on <code>status.devices[].networkData</code> per allocated device</div>

```yaml
# After allocation, the driver populates:
status:
  devices:
  - name: nic-0
    driver: nic.example.com
    pool: node-1
    device: nic-0
    networkData:
      interfaceName: eth1
      ips:
      - "10.0.1.42/24"
```

<div class="blist blist--compact">
  <B sm>Pod can discover its assigned network interface and IP from the claim status — no sidecar or init-container needed</B>
  <B sm>Drivers publish status via the <code>DRAPlugin</code> gRPC API; kubelet writes it back to the ResourceClaim</B>
</div>

---
layout: feature
heading: "HPA Configurable Tolerance ⚖️"
kep: KEP-4951
kepUrl: https://github.com/kubernetes/enhancements/issues/4951
lead: "Set a custom scaling tolerance per HPA — moving away from the global hardcoded 10 % default that applied to every HPA in the cluster."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="Why it matters" kind="green">
    <div class="blist blist--compact">
      <B sm>Global <code>0.1</code> (10 %) tolerance was hardcoded — same for all HPAs, regardless of workload needs</B>
      <B sm>High-traffic services benefit from a tighter tolerance to react quickly to load spikes</B>
      <B sm>Stable workloads benefit from a higher tolerance to avoid flapping</B>
    </div>
  </Col>
  <VSep />
  <Col head="Per-HPA tolerance in spec.behavior" kind="green">

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  behavior:
    scaleUp:
      tolerance: "0.05"   # scale when 5% above target
    scaleDown:
      tolerance: "0.15"   # only scale down when 15% below
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

  </Col>
</Cols>

---
layout: feature
heading: "KYAML — kubectl -o kyaml 📝"
kep: KEP-5295
kepUrl: https://github.com/kubernetes/enhancements/issues/5295
lead: "A safer, less ambiguous subset of YAML — now a stable output format for <code>kubectl get -o kyaml</code>."
badge: GA
state: ""
stateFull: true
---

<Cols class="feature__cols--code">
  <Col head="Problems with plain YAML" kind="green">
    <div class="blist blist--compact">
      <B sm><strong>Norway problem</strong>: bare <code>NO</code> parsed as boolean <code>false</code> in YAML 1.1 — silent bugs with country-code namespace names</B>
      <B sm>Implicit typing, non-deterministic key ordering, ambiguous scalars</B>
      <B sm>KYAML uses explicit types, quoted strings, and sorted keys</B>
    </div>
  </Col>
  <VSep />
  <Col head="kubectl get -o kyaml" kind="green">

```bash
kubectl get pod my-pod -o kyaml
```

```yaml
# KYAML: strings always quoted,
# keys sorted, types explicit
apiVersion: "v1"
kind: "Pod"
metadata:
  name: "my-pod"
  namespace: "NO"  # stays a string — never bool false
```

  </Col>
</Cols>

---
layout: feature
heading: "Node Declared Features 🚩"
kep: KEP-5328
kepUrl: https://github.com/kubernetes/enhancements/issues/5328
lead: "Nodes advertise the feature-gates they support via <code>status.declaredFeatures</code> — was Beta in v1.36, now GA and enabled by default."
badge: GA
state: ""
---

```bash
❯ k get no kind-worker -oyaml | yq .status.declaredFeatures
- InPlacePodVerticalScaling
- InPlacePodVerticalScalingInitContainers
- PodReadyToStartContainersCondition
- SELinuxMount
```

<div class="blist blist--compact">
  <B sm>Each entry maps to a feature gate that is active on that node</B>
  <B sm>Schedulers and controllers avoid placing pods requiring features the target node does not support</B>
  <B sm>Especially useful in clusters with version skew — mixed kubelet versions</B>
</div>

---
layout: section
num: "02"
heading: "Beta Bloom 🌸"
---

---
layout: section
num: "03"
heading: "Fresh off<br/>the Press 🗞️"
---

---
layout: section
num: "04"
heading: "Security, Deprecations<br/>&amp; Removals 🧼"
small: true
---

---
layout: section
num: "05"
heading: "What's changing<br/>in Gardener 🪴"
small: true
---

---
layout: thanks
---

---
layout: refs
---

<RefGroup title="Kubernetes ☸️">
  <a href="https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/">Kubernetes v1.37: Garhwal</a>
  <a href="https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md">Changelog v1.37.0</a>
  <a href="https://github.com/kubernetes/enhancements/issues?q=milestone%3Av1.37">v1.37 Enhancement Tracking</a>
</RefGroup>

<RefGroup title="Feature blogs ☸️">
  <a href="https://kubernetes.io/blog/2026/08/28/kubernetes-v1-37-pod-certificates-and-cluster-trust-bundles/">Pod Certificates &amp; ClusterTrustBundles</a>
  <a href="https://kubernetes.io/blog/2026/08/31/kubernetes-v1-37-storage-version-migration-ga/">Storage Version Migration GA</a>
  <a href="https://kubernetes.io/blog/2026/08/27/kubernetes-v1-37-metrics-api-ga/">Metrics API GA</a>
  <a href="https://kubernetes.io/blog/2026/09/03/kubernetes-v1-37-dra-updates/">DRA Updates</a>
</RefGroup>

<RefGroup title="Gardener 🪴">
  <a href="https://github.com/gardener/gardener/releases">Gardener Releases</a>
  <a href="https://github.com/gardener/gardener/issues">Kubernetes Release Responsible Plan</a>
</RefGroup>
