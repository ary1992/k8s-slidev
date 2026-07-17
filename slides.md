---
theme: default
layout: none
title: "Kubernetes v1.36 - Haru"
fonts:
  sans: "Inter, sans-serif"
  mono: "Fira Code, monospace"
transition: slide-left
canvasWidth: 1280
---

<div style="position:absolute;inset:0;display:flex;background:#f8fafc;">
  <div style="width:52%;display:flex;flex-direction:column;justify-content:space-between;padding:3.5rem 4rem;">
    <div style="display:flex;align-items:center;gap:2rem;">
      <img :src="'/images/image8.png'" style="height:28px;object-fit:contain;" />
      <div style="width:1px;height:20px;background:#e2e8f0;"></div>
      <img :src="'/images/image1.png'" style="height:26px;object-fit:contain;" />
    </div>
    <div>
      <div style="font-size:0.75rem;font-weight:600;letter-spacing:0.18em;text-transform:uppercase;color:#16a34a;margin-bottom:1.2rem;">Kubernetes Release Briefing</div>
      <div style="font-size:3.8rem;font-weight:800;line-height:1.0;color:#0f172a;margin-bottom:0.5rem;">v1.36</div>
      <div style="font-size:1.6rem;font-weight:300;color:#64748b;margin-bottom:2.5rem;font-style:italic;">Haru - ハル</div>
      <div style="width:3rem;height:3px;background:linear-gradient(90deg,#16a34a,#0284c7);border-radius:2px;margin-bottom:2rem;"></div>
      <div style="font-size:0.9rem;color:#94a3b8;">April 22, 2026</div>
    </div>
    <div>
      <div style="font-size:0.7rem;font-weight:600;letter-spacing:0.12em;text-transform:uppercase;color:#94a3b8;margin-bottom:1rem;">Presented by</div>
      <div style="display:flex;gap:1.5rem;align-items:center;">
        <div style="display:flex;align-items:center;gap:0.75rem;">
          <img :src="'/images/image10.jpeg'" style="width:40px;height:40px;border-radius:50%;object-fit:cover;border:2px solid #e2e8f0;" />
          <div>
            <div style="font-size:0.85rem;font-weight:600;color:#0f172a;">Tobias Schlicht</div>
            <div style="font-size:0.72rem;color:#94a3b8;">SAP</div>
          </div>
        </div>
        <div style="display:flex;align-items:center;gap:0.75rem;">
          <img :src="'/images/image7.jpeg'" style="width:40px;height:40px;border-radius:50%;object-fit:cover;border:2px solid #e2e8f0;" />
          <div>
            <div style="font-size:0.85rem;font-weight:600;color:#0f172a;">Johannes Scheerer</div>
            <div style="font-size:0.72rem;color:#94a3b8;">SAP</div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div style="flex:1;position:relative;overflow:hidden;background:linear-gradient(135deg,#0f172a 0%,#1e3a5f 60%,#0f172a 100%);">
    <div style="position:absolute;inset:0;background:linear-gradient(90deg,#f8fafc 0%,transparent 25%);z-index:1;"></div>
    <img :src="'/images/image9.png'" style="position:absolute;right:-2%;bottom:-5%;width:90%;object-fit:contain;object-position:bottom right;" />
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#f8fafc;display:flex;align-items:center;">
  <div style="position:absolute;left:0;top:0;bottom:0;width:4px;background:linear-gradient(180deg,#16a34a,#0284c7,#7c3aed);"></div>
  <div style="padding:0 5rem;width:100%;">
    <div style="font-size:0.75rem;font-weight:600;letter-spacing:0.16em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Today's Session</div>
    <div style="font-size:2.8rem;font-weight:800;color:#0f172a;margin-bottom:2.5rem;">Agenda</div>
    <div style="display:flex;flex-direction:column;">
      <div style="display:flex;align-items:center;gap:2rem;padding:0.9rem 0;border-bottom:1px solid #e2e8f0;">
        <span style="font-size:0.75rem;font-weight:700;color:#16a34a;min-width:1.8rem;">01</span>
        <span style="font-size:1.1rem;font-weight:500;color:#0f172a;">Graduation Ceremony 🎓</span>
      </div>
      <div style="display:flex;align-items:center;gap:2rem;padding:0.9rem 0;border-bottom:1px solid #e2e8f0;">
        <span style="font-size:0.75rem;font-weight:700;color:#16a34a;min-width:1.8rem;">02</span>
        <span style="font-size:1.1rem;font-weight:500;color:#0f172a;">Beta Bloom 🌸</span>
      </div>
      <div style="display:flex;align-items:center;gap:2rem;padding:0.9rem 0;border-bottom:1px solid #e2e8f0;">
        <span style="font-size:0.75rem;font-weight:700;color:#16a34a;min-width:1.8rem;">03</span>
        <span style="font-size:1.1rem;font-weight:500;color:#0f172a;">Fresh off the Press 🗞️</span>
      </div>
      <div style="display:flex;align-items:center;gap:2rem;padding:0.9rem 0;border-bottom:1px solid #e2e8f0;">
        <span style="font-size:0.75rem;font-weight:700;color:#16a34a;min-width:1.8rem;">04</span>
        <span style="font-size:1.1rem;font-weight:500;color:#0f172a;">Security, Deprecations &amp; Removals 🧼</span>
      </div>
      <div style="display:flex;align-items:center;gap:2rem;padding:0.9rem 0;">
        <span style="font-size:0.75rem;font-weight:700;color:#16a34a;min-width:1.8rem;">05</span>
        <span style="font-size:1.1rem;font-weight:500;color:#0f172a;">What's changing in Gardener 🪴</span>
      </div>
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#f8fafc;display:flex;align-items:center;overflow:hidden;">
  <div style="position:absolute;right:3rem;bottom:-2rem;font-size:22rem;font-weight:900;color:#f1f5f9;line-height:1;user-select:none;pointer-events:none;">01</div>
  <div style="padding:0 5rem;position:relative;z-index:1;">
    <div style="font-size:0.75rem;font-weight:600;letter-spacing:0.16em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Section</div>
    <div style="font-size:4rem;font-weight:800;color:#0f172a;line-height:1.1;margin-bottom:2rem;">Graduation<br/>Ceremony 🎓</div>
    <div style="display:flex;gap:0.4rem;">
      <div style="height:3px;width:3rem;background:#16a34a;border-radius:2px;"></div>
      <div style="height:3px;width:2rem;background:#0284c7;border-radius:2px;opacity:0.4;"></div>
      <div style="height:3px;width:1rem;background:#7c3aed;border-radius:2px;opacity:0.2;"></div>
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">User Namespaces 🔐</div>
    <a href="https://github.com/kubernetes/enhancements/issues/127" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-127</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Containers running as root inside their namespace map to unprivileged UIDs on the host - kernel enforces the boundary.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>UID 0 inside a pod maps to e.g. 65536 on the host - container escapes no longer grant host root</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Opt-in per pod: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">spec.hostUsers: false</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Requires Linux kernel 6.3+ and containerd 2.x / CRI-O 1.25+</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Especially valuable for system components or tenant workloads that must run as root inside their container</span>
        </div>
      </div>
      <div style="background:#f0fdf4;border-left:3px solid #16a34a;border-radius:0 6px 6px 0;padding:0.8rem 1rem;font-size:0.85rem;color:#166534;">
        <strong>Gardener:</strong> Expose as opt-in feature for shoots on kernel 6.3+ node images
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
      Alpha v1.25 - Beta v1.30 - GA v1.36
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Mutating Admission Policies 🧬</div>
    <a href="https://github.com/kubernetes/enhancements/issues/3962" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-3962</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">CEL-based mutation rules as a first-class Kubernetes API - no webhook server required, no availability risk, no roundtrip latency.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>New <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">MutatingAdmissionPolicy</code> resource at <strong>v1 API</strong> - enabled by default</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Supports <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">ApplyConfiguration</code> (server-side apply patch) and <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">JSONPatch</code> mutation types</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Complements <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">ValidatingAdmissionPolicy</code> (GA since v1.30) - same CEL authoring model</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Gardener's mutation webhooks (default labels, tolerations, resource limits) can migrate incrementally</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
      Alpha v1.32 - Beta v1.34 - GA v1.36 (v1 API, on by default)
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Declarative Validation with validation-gen ✅</div>
    <a href="https://github.com/kubernetes/enhancements/issues/5073" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-5073</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Validation logic for Kubernetes native types is now generated from <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;">+k8s:validateXxx</code> markers on Go structs - the same way deepcopy and conversions are generated.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Replaces hand-written validation functions in the Kubernetes codebase with generated code</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Validation runs inside the API server - same guarantees, no webhook overhead</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Stricter rules are being rolled out gradually - some previously accepted fields may now be rejected</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Gardener is adapting: see PR <a href="https://github.com/gardener/gardener/pull/14924" style="color:#0284c7;text-decoration:none;">#14924</a> - feature gates, API groups, and admission plugins updated</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
      GA v1.36 - feature gate <code style="font-size:0.72rem;">DeclarativeValidation</code> locked to enabled
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Fine-grained Kubelet API Authorization 🔑</div>
    <a href="https://github.com/kubernetes/enhancements/issues/2862" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-2862</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Previously any caller with kubelet API access had broad permissions across all endpoints. Now individual endpoints can be authorized separately via RBAC.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Separate rules for <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">/metrics</code>, <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">/pods</code>, <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">/exec</code>, <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">/logs</code>, <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">/configz</code>, etc.</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Monitoring agents can be granted <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">/metrics</code> without also getting <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">/exec</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Feature gate <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">KubeletFineGrainedAuthz</code> is now <strong>locked to true</strong> - cannot be disabled</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Audit any ClusterRoles granting broad kubelet access - least-privilege now enforceable</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
      Alpha v1.33 - GA v1.36 (gate locked to enabled)
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Node Log Query via API 📋</div>
    <a href="https://github.com/kubernetes/enhancements/issues/2258" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-2258</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Query kubelet-managed service logs (containerd, kubelet, kernel) directly via the Kubernetes API - no SSH access to the node needed.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">kubectl get --raw /api/v1/nodes/NODE/proxy/logs/?query=kubelet</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Supports filtering by service name, pattern, time range, and tail line count</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Uses <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">journald</code> on Linux and Windows Event Log on Windows</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Particularly useful for Gardener operators debugging shoot nodes without bastion access</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
      Alpha v1.27 - Beta v1.30 - GA v1.36
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Volume Group Snapshots 💾</div>
    <a href="https://github.com/kubernetes/enhancements/issues/3476" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-3476</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Snapshot multiple PVCs atomically in a single storage-level operation - essential for crash-consistent backups of stateful applications that span multiple volumes.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>New <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">VolumeGroupSnapshot</code> CRD groups PVCs and triggers a coordinated snapshot at the storage layer</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Individual <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">VolumeSnapshot</code> objects are created per PVC - restore individually or as a group</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>GA in the external-snapshotter CSI sidecar ecosystem - requires a CSI driver that supports group snapshots</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Valuable for etcd backup consistency across multi-member clusters with separate data volumes per member</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
      Alpha v1.27 - Beta v1.32 - GA v1.36 (external-snapshotter)
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">VolumeAttributesClass - Modify PVC Performance 🎛️</div>
    <div style="display:flex;gap:0.5rem;align-items:center;">
      <span style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;">storage.k8s.io/v1</span>
    </div>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Change a PVC's IOPS or throughput tier without deleting and recreating it - mutate the volume attributes class reference on a live PVC.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>New <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">VolumeAttributesClass</code> resource holds mutable storage parameters (IOPS, throughput class)</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Patch <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">pvc.spec.volumeAttributesClassName</code> on a running PVC - the CSI driver applies the change live</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Feature gate locked to enabled, API promoted to <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">storage.k8s.io/v1</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Requires CSI driver support - useful for Gardener shoots on cloud providers with tiered storage (AWS gp3, Azure UltraSSD)</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
      Beta v1.31 - GA v1.36 (gate locked to enabled)
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">PSI Metrics 📊 &amp; More GA Highlights</div>
    <a href="https://github.com/kubernetes/enhancements/issues/4205" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-4205 + others</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;display:flex;gap:3rem;">
      <div style="flex:1;display:flex;flex-direction:column;gap:0.7rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#16a34a;margin-bottom:0.2rem;">PSI Metrics (KEP-4205)</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Pressure Stall Information: how much time tasks wait for CPU, memory, or I/O</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Exposes <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.82rem;">container_pressure_*</code> metrics per pod - detects noisy-neighbor CPU stall even when utilization looks fine</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Requires kernel 4.20+ with PSI enabled (default on modern distros)</span>
        </div>
      </div>
      <div style="width:1px;background:#e2e8f0;"></div>
      <div style="flex:1;display:flex;flex-direction:column;gap:0.6rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#16a34a;margin-bottom:0.2rem;">Other GA Graduations</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>ImageVolume</strong> - OCI images mountable as pod volumes</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>ExternalServiceAccountTokenSigner</strong> - external key providers can sign SA tokens</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>DRA PodResources API</strong> (KEP-3695) - device allocations visible via PodResources API</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>DRA Prioritized List</strong> (KEP-4816) - prioritized alternatives in DRA device requests</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>MutableCSINodeAllocatableCount</strong> (KEP-4876) - CSI drivers update node device count dynamically</span>
        </div>
      </div>
    </div>
  </div>
  <div style="border-top:1px solid #e2e8f0;padding:1rem 3rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
    <span style="background:#dcfce7;color:#15803d;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">GA</span>
    All graduated to stable in v1.36
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#f8fafc;display:flex;align-items:center;overflow:hidden;">
  <div style="position:absolute;right:3rem;bottom:-2rem;font-size:22rem;font-weight:900;color:#f1f5f9;line-height:1;user-select:none;pointer-events:none;">02</div>
  <div style="padding:0 5rem;position:relative;z-index:1;">
    <div style="font-size:0.75rem;font-weight:600;letter-spacing:0.16em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Section</div>
    <div style="font-size:4rem;font-weight:800;color:#0f172a;line-height:1.1;margin-bottom:2rem;">Beta Bloom 🌸</div>
    <div style="display:flex;gap:0.4rem;">
      <div style="height:3px;width:3rem;background:#16a34a;border-radius:2px;"></div>
      <div style="height:3px;width:2rem;background:#0284c7;border-radius:2px;opacity:0.4;"></div>
      <div style="height:3px;width:1rem;background:#7c3aed;border-radius:2px;opacity:0.2;"></div>
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">In-Place Pod Resize - Expanded Scope 📐</div>
    <span style="font-size:0.78rem;font-weight:600;color:#1d4ed8;background:#dbeafe;border:1px solid #bfdbfe;padding:0.3rem 0.8rem;border-radius:999px;">Beta - on by default</span>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">In-place resize (GA in v1.35 for containers) gets two new Beta extensions: pod-level resources and init containers.</p>
      <div style="display:flex;gap:3rem;">
        <div style="flex:1;display:flex;flex-direction:column;gap:0.6rem;">
          <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#1d4ed8;margin-bottom:0.2rem;">Pod-level resources</div>
          <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
            <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
            <span>Resize <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.82rem;">spec.resources</code> at the pod level without restart</span>
          </div>
          <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
            <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
            <span>Covers shared pod overhead not tied to individual containers</span>
          </div>
          <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
            <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
            <span>Gate: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.82rem;">InPlacePodLevelResourcesVerticalScaling</code></span>
          </div>
        </div>
        <div style="width:1px;background:#e2e8f0;"></div>
        <div style="flex:1;display:flex;flex-direction:column;gap:0.6rem;">
          <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#1d4ed8;margin-bottom:0.2rem;">Init containers</div>
          <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
            <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
            <span>Init container resource specs can now be resized while pod is running</span>
          </div>
          <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
            <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
            <span>Takes effect on next init container run (pod restart)</span>
          </div>
          <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
            <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
            <span>Gate: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.82rem;">InPlacePodVerticalScalingInitContainers</code></span>
          </div>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dbeafe;color:#1d4ed8;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Beta</span>
      Both gates promoted to Beta in v1.36 - on by default - enables VPA resize without pod eviction
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">WebSocket exec/attach/portforward to Kubelet 🔌</div>
    <span style="font-size:0.78rem;font-weight:600;color:#1d4ed8;background:#dbeafe;border:1px solid #bfdbfe;padding:0.3rem 0.8rem;border-radius:999px;">Beta - on by default</span>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">The API server now proxies WebSocket exec/attach/portforward connections directly to the kubelet - no more SPDY translation at the API server.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>SPDY is a deprecated protocol; WebSocket is standard and broadly supported by load balancers</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Removes the SPDY-to-WebSocket translation layer in kube-apiserver - simpler code path, fewer edge cases</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Requires node to advertise support via <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">NodeDeclaredFeatures</code> (also Beta/on in v1.36)</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Gardener: verify ingress/load balancer config for shoot API servers allows WebSocket upgrade headers</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dbeafe;color:#1d4ed8;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Beta</span>
      Gates <code style="font-size:0.72rem;">ExtendWebSocketsToKubelet</code> + <code style="font-size:0.72rem;">NodeDeclaredFeatures</code> - both Beta/on in v1.36
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Mixed Version Proxy 🔄</div>
    <span style="font-size:0.78rem;font-weight:600;color:#1d4ed8;background:#dbeafe;border:1px solid #bfdbfe;padding:0.3rem 0.8rem;border-radius:999px;">Beta - on by default</span>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">During a control plane rolling upgrade, API requests for a version no longer served by the receiving API server are proxied to a peer that still supports it.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Eliminates "API not available" errors during HA control plane rolling upgrades</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Peer discovery uses the existing <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">StorageVersion</code> API - no new infrastructure required</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Gate: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">UnknownVersionInteroperabilityProxy</code> - Beta, on by default</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Directly improves the Gardener zero-downtime HA control plane upgrade story for shoots</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dbeafe;color:#1d4ed8;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Beta</span>
      Alpha v1.28 - Beta v1.36 (on by default)
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Stale Cache Consistency for Controllers 🛡️</div>
    <span style="font-size:0.78rem;font-weight:600;color:#1d4ed8;background:#dbeafe;border:1px solid #bfdbfe;padding:0.3rem 0.8rem;border-radius:999px;">Beta - on by default</span>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Core controllers now defer sync when their informer cache is stale - preventing duplicate pods and inconsistent state during cache re-sync windows.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Affects DaemonSet, Job, ReplicaSet, and StatefulSet controllers - each has its own feature gate</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Fixes race: controller restarts and sees 0 pods in stale cache - creates duplicates before cache populates</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>All four <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">StaleControllerConsistency*</code> gates are Beta and on by default in v1.36</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Particularly relevant after control plane restarts - reduces pod proliferation incidents during Gardener shoot upgrades</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dbeafe;color:#1d4ed8;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Beta</span>
      Gates: <code style="font-size:0.72rem;">StaleControllerConsistencyDaemonSet/Job/ReplicaSet/StatefulSet</code> - all Beta/on in v1.36
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">More Beta Highlights 🌸</div>
    <span style="font-size:0.78rem;font-weight:600;color:#1d4ed8;background:#dbeafe;border:1px solid #bfdbfe;padding:0.3rem 0.8rem;border-radius:999px;">Beta - on by default (unless noted)</span>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:1.8rem 3rem 1.5rem;">
    <div style="flex:1;display:flex;gap:3rem;">
      <div style="flex:1;display:flex;flex-direction:column;gap:0.6rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#1d4ed8;margin-bottom:0.2rem;">Reliability &amp; Operations</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>ReloadKubeletClientCAFile</strong> - kubelet hot-reloads client CA without restart; updated CAs advertised in TLS</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>ConstrainedImpersonation</strong> - impersonation restricted to declared service accounts only</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>RelaxedServiceNameValidation</strong> - previously-invalid but widely-used service names now accepted</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>kubectl kuberc</strong> - per-context <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">.kuberc</code> config file for kubectl</span>
        </div>
      </div>
      <div style="width:1px;background:#e2e8f0;"></div>
      <div style="flex:1;display:flex;flex-direction:column;gap:0.6rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#1d4ed8;margin-bottom:0.2rem;">Observability &amp; DRA</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>ComponentFlagz / ComponentStatusz</strong> - expose flags and status via <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">/flagz</code> and <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">/statusz</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>DRA Granular Status Authorization</strong> - drivers need explicit RBAC grants for <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">resourceclaims/binding</code> subresource</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>DRA Partitionable Devices</strong> - support for GPU MIG slices and other partitionable devices</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>DRA Device Taints &amp; Tolerations</strong> (KEP-5055) - taint/toleration model for DRA devices (off by default)</span>
        </div>
      </div>
    </div>
  </div>
  <div style="border-top:1px solid #e2e8f0;padding:1rem 3rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
    <span style="background:#dbeafe;color:#1d4ed8;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Beta</span>
    All promoted to Beta in v1.36
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#f8fafc;display:flex;align-items:center;overflow:hidden;">
  <div style="position:absolute;right:3rem;bottom:-2rem;font-size:22rem;font-weight:900;color:#f1f5f9;line-height:1;user-select:none;pointer-events:none;">03</div>
  <div style="padding:0 5rem;position:relative;z-index:1;">
    <div style="font-size:0.75rem;font-weight:600;letter-spacing:0.16em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Section</div>
    <div style="font-size:4rem;font-weight:800;color:#0f172a;line-height:1.1;margin-bottom:2rem;">Fresh off<br/>the Press 🗞️</div>
    <div style="display:flex;gap:0.4rem;">
      <div style="height:3px;width:3rem;background:#16a34a;border-radius:2px;"></div>
      <div style="height:3px;width:2rem;background:#0284c7;border-radius:2px;opacity:0.4;"></div>
      <div style="height:3px;width:1rem;background:#7c3aed;border-radius:2px;opacity:0.2;"></div>
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Topology-Aware Workload Scheduling 🗺️</div>
    <span style="font-size:0.78rem;font-weight:600;color:#92400e;background:#fef3c7;border:1px solid #fde68a;padding:0.3rem 0.8rem;border-radius:999px;">Alpha - off by default</span>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Gang-scheduling primitives built into the Kubernetes scheduler - schedule groups of pods together with topology awareness, without an external scheduler.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>New <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">SchedulingConstraints</code> object groups pods into a <em>PodGroup</em> with a min-member threshold</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>New extension points: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">PlacementGenerate</code> and <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">PlacementScore</code> for topology-aware placement hints</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>WorkloadAwarePreemption</strong> (Alpha) - preempts the entire PodGroup when it cannot be placed, not individual pods</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Potential to replace coscheduling plugins in Gardener shoots running AI/ML or HPC batch workloads</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#fef3c7;color:#92400e;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Alpha</span>
      Gates: <code style="font-size:0.72rem;">TopologyAwareWorkloadScheduling</code>, <code style="font-size:0.72rem;">WorkloadAwarePreemption</code>, <code style="font-size:0.72rem;">WorkloadWithJob</code> - new in v1.36
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Manifest-Based Admission Config 📄</div>
    <a href="https://github.com/kubernetes/enhancements/issues/5793" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-5793</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.4rem;">Load admission webhook configs and CEL policies from static files on disk at API server startup - active before etcd is fully available.</p>
      <div style="display:flex;flex-direction:column;gap:0.55rem;margin-bottom:1.4rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Admission policies applied from the very first API request - no bootstrapping window where they are absent</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Survives etcd outages - policies from disk still enforce even when etcd is unreachable</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Gate: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">ManifestBasedAdmissionControlConfig</code> - Alpha, off by default</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Useful for Gardener seed clusters where early enforcement of security policies is critical</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#fef3c7;color:#92400e;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Alpha</span>
      New in v1.36
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">More Alpha Highlights 🗞️</div>
    <span style="font-size:0.78rem;font-weight:600;color:#92400e;background:#fef3c7;border:1px solid #fde68a;padding:0.3rem 0.8rem;border-radius:999px;">Alpha - off by default</span>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:1.8rem 3rem 1.5rem;">
    <div style="flex:1;display:flex;gap:3rem;">
      <div style="flex:1;display:flex;flex-direction:column;gap:0.6rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#92400e;margin-bottom:0.2rem;">Scalability</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>ShardedListAndWatch</strong> - server-side sharding of list/watch for large clusters</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>CRIListStreaming</strong> - stream CRI pod/container lists instead of buffering; reduces memory spike on large nodes</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>ControllerManagerReleaseLeaderElectionLockOnExit</strong> - KCM releases leader lock on shutdown for faster failover</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>NativeHistograms</strong> - Prometheus native histograms from Kubernetes components</span>
        </div>
      </div>
      <div style="width:1px;background:#e2e8f0;"></div>
      <div style="flex:1;display:flex;flex-direction:column;gap:0.6rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#92400e;margin-bottom:0.2rem;">Storage &amp; Resources</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>PVCUnusedSinceTime</strong> - PVC protection sets <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">Unused=True</code> with timestamp when no pods reference the PVC</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>PodLevelResourceManagers</strong> - CPU/memory/topology managers aware of pod-level resource specs</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>DRANativeResources</strong> - CPU and memory managed as DRA resources</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span><strong>DRAResourcePoolStatus</strong> - query DRA pool availability before submitting workloads</span>
        </div>
      </div>
    </div>
  </div>
  <div style="border-top:1px solid #e2e8f0;padding:1rem 3rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
    <span style="background:#fef3c7;color:#92400e;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Alpha</span>
    All new in v1.36
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#f8fafc;display:flex;align-items:center;overflow:hidden;">
  <div style="position:absolute;right:3rem;bottom:-2rem;font-size:22rem;font-weight:900;color:#f1f5f9;line-height:1;user-select:none;pointer-events:none;">04</div>
  <div style="padding:0 5rem;position:relative;z-index:1;">
    <div style="font-size:0.75rem;font-weight:600;letter-spacing:0.16em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Section</div>
    <div style="font-size:3.6rem;font-weight:800;color:#0f172a;line-height:1.1;margin-bottom:2rem;">Security, Deprecations<br/>&amp; Removals 🧼</div>
    <div style="display:flex;gap:0.4rem;">
      <div style="height:3px;width:3rem;background:#16a34a;border-radius:2px;"></div>
      <div style="height:3px;width:2rem;background:#0284c7;border-radius:2px;opacity:0.4;"></div>
      <div style="height:3px;width:1rem;background:#7c3aed;border-radius:2px;opacity:0.2;"></div>
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">StrictIPCIDRValidation - Now On By Default ⚠️</div>
    <a href="https://github.com/kubernetes/enhancements/issues/4858" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-4858</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.2rem;">kube-apiserver now rejects IP addresses and CIDRs with leading zeros. These are ambiguous - some parsers treat them as octal, others as decimal.</p>
      <div style="background:#fffbeb;border-left:3px solid #f59e0b;border-radius:0 6px 6px 0;padding:0.8rem 1rem;margin-bottom:1.4rem;font-size:0.85rem;color:#92400e;">
        <strong>Action required:</strong> Audit Shoot network CIDRs, node CIDRs, and service CIDRs for leading zeros before upgrading.
      </div>
      <div style="display:flex;flex-direction:column;gap:0.55rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Affected fields: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">Service.spec.clusterIP</code>, <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">Node.spec.podCIDR</code>, NetworkPolicy selectors, etc.</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Example: <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">010.0.0.1</code> is now rejected - use <code style="background:#f1f5f9;padding:0.1rem 0.4rem;border-radius:4px;font-size:0.85rem;">10.0.0.1</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>Feature gate is on by default - can still be disabled in v1.36 as a temporary escape hatch</span>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#fef3c7;color:#92400e;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Breaking</span>
      Gate <code style="font-size:0.72rem;">StrictIPCIDRValidation</code> enabled by default in v1.36
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">git-repo Volume Removed &amp; Other Removals 🗑️</div>
    <a href="https://github.com/kubernetes/enhancements/issues/5040" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-5040 + others</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;display:flex;gap:3rem;">
      <div style="flex:1;display:flex;flex-direction:column;gap:0.7rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#b91c1c;margin-bottom:0.2rem;">Removed in v1.36</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#ef4444;margin-top:0.2rem;">▸</span>
          <span><strong>git-repo volume plugin</strong> - locked disabled, no opt-out. Migrate to init containers + <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">git clone</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#ef4444;margin-top:0.2rem;">▸</span>
          <span><strong>autoscaling/v2beta1 and v2beta2</strong> - removed. Migrate HPAs to <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">autoscaling/v2</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#ef4444;margin-top:0.2rem;">▸</span>
          <span><strong>scheduling.k8s.io/v1alpha1</strong> - replaced by <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">v1alpha2</code></span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#ef4444;margin-top:0.2rem;">▸</span>
          <span><strong>CSIMigrationPortworx gate</strong> - Portworx in-tree driver fully removed; CSI only</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#ef4444;margin-top:0.2rem;">▸</span>
          <span><strong>kubeadm flex-volume support</strong> - removed; migrate to CSI drivers</span>
        </div>
      </div>
      <div style="width:1px;background:#e2e8f0;"></div>
      <div style="flex:1;display:flex;flex-direction:column;gap:0.7rem;">
        <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#b91c1c;margin-bottom:0.2rem;">Deprecated / Behavior changes</div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#f59e0b;margin-top:0.2rem;">▸</span>
          <span><strong>AllowServiceExternalIPs</strong> - <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">spec.externalIPs</code> deprecated; future removal planned</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#f59e0b;margin-top:0.2rem;">▸</span>
          <span><strong>MaxUnavailableStatefulSet</strong> - back to disabled; was accidentally on in v1.35.0-1.35.3 (deadlock #137409)</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#f59e0b;margin-top:0.2rem;">▸</span>
          <span><strong>SchedulerAsyncAPICalls</strong> - disabled due to API client throttling performance issues</span>
        </div>
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;">
          <span style="color:#f59e0b;margin-top:0.2rem;">▸</span>
          <span><strong>DRA Granular Status Auth</strong> - Beta/on: DRA drivers need explicit RBAC grants for subresources or updates will be rejected</span>
        </div>
      </div>
    </div>
  </div>
  <div style="border-top:1px solid #e2e8f0;padding:1rem 3rem;font-size:0.78rem;color:#94a3b8;">
    Check <a href="https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md" style="color:#0284c7;text-decoration:none;">CHANGELOG-1.36</a> for the full list before upgrading
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#f8fafc;display:flex;align-items:center;overflow:hidden;">
  <div style="position:absolute;right:3rem;bottom:-2rem;font-size:22rem;font-weight:900;color:#f1f5f9;line-height:1;user-select:none;pointer-events:none;">05</div>
  <div style="padding:0 5rem;position:relative;z-index:1;">
    <div style="font-size:0.75rem;font-weight:600;letter-spacing:0.16em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Section</div>
    <div style="font-size:3.8rem;font-weight:800;color:#0f172a;line-height:1.1;margin-bottom:2rem;">What's changing<br/>in Gardener 🪴</div>
    <div style="display:flex;gap:0.4rem;">
      <div style="height:3px;width:3rem;background:#16a34a;border-radius:2px;"></div>
      <div style="height:3px;width:2rem;background:#0284c7;border-radius:2px;opacity:0.4;"></div>
      <div style="height:3px;width:1rem;background:#7c3aed;border-radius:2px;opacity:0.2;"></div>
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">Gardener Support for Kubernetes v1.36 🪴</div>
    <a href="https://github.com/gardener/gardener/pull/14924" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">PR #14924</a>
  </div>
  <div style="flex:1;display:flex;gap:3rem;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;display:flex;flex-direction:column;gap:0.7rem;">
      <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#16a34a;margin-bottom:0.2rem;">What changed in Gardener</div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
        <span>Feature gates updated for v1.36 - locked gates removed, new gates registered</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
        <span>API group changes: <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">autoscaling/v2beta1+2</code> removed, <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">scheduling.k8s.io/v1alpha1</code> replaced</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
        <span>Admission plugins and controllers updated for new v1.36 defaults</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
        <span>DaemonSet helper image bump + kubeadm <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">v1beta4</code> migration for HA webhooks</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
        <span>kindest/node bumped to v1.36.1 for local development and CI</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
        <span>Adapting <strong>DeclarativeValidation</strong>: validation-gen markers applied to Gardener types where applicable</span>
      </div>
    </div>
    <div style="width:1px;background:#e2e8f0;"></div>
    <div style="flex:1;display:flex;flex-direction:column;gap:0.7rem;">
      <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:#f59e0b;margin-bottom:0.2rem;">Action items for operators</div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#f59e0b;margin-top:0.2rem;">!</span>
        <span><strong>Audit CIDRs</strong> for leading zeros in all Shoot specs before upgrading (<code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">StrictIPCIDRValidation</code>)</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#f59e0b;margin-top:0.2rem;">!</span>
        <span><strong>Migrate HPAs</strong> from <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">autoscaling/v2beta1/2</code> to <code style="background:#f1f5f9;padding:0.1rem 0.3rem;border-radius:4px;font-size:0.82rem;">autoscaling/v2</code> in seed and shoot clusters</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#f59e0b;margin-top:0.2rem;">!</span>
        <span><strong>Check DRA RBAC</strong> if DRA is in use - drivers need explicit subresource grants</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#f59e0b;margin-top:0.2rem;">!</span>
        <span><strong>Verify WebSocket</strong> compatibility for shoot API server ingress (exec/attach/portforward)</span>
      </div>
      <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.88rem;align-items:flex-start;">
        <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
        <span><strong>Consider enabling</strong> PSI metrics in Gardener monitoring dashboards now that the gate is GA</span>
      </div>
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#f8fafc;display:flex;flex-direction:column;justify-content:space-between;padding:4rem 5rem;">
  <div>
    <div style="font-size:3rem;font-weight:800;color:#0f172a;margin-bottom:0.5rem;">Thank you! 🙇</div>
    <div style="width:3rem;height:3px;background:linear-gradient(90deg,#16a34a,#0284c7);border-radius:2px;margin-bottom:3rem;"></div>
    <div style="display:flex;flex-direction:column;gap:1.5rem;">
      <div style="display:flex;align-items:center;gap:1.2rem;">
        <img :src="'/images/image10.jpeg'" style="width:52px;height:52px;border-radius:50%;object-fit:cover;border:2px solid #e2e8f0;" />
        <div>
          <div style="font-size:1rem;font-weight:600;color:#0f172a;">Tobias Schlicht</div>
          <a href="mailto:tobias.schlicht@sap.com" style="font-size:0.85rem;color:#16a34a;text-decoration:none;">tobias.schlicht@sap.com</a>
        </div>
      </div>
      <div style="display:flex;align-items:center;gap:1.2rem;">
        <img :src="'/images/image7.jpeg'" style="width:52px;height:52px;border-radius:50%;object-fit:cover;border:2px solid #e2e8f0;" />
        <div>
          <div style="font-size:1rem;font-weight:600;color:#0f172a;">Johannes Scheerer</div>
          <a href="mailto:johannes.scheerer@sap.com" style="font-size:0.85rem;color:#16a34a;text-decoration:none;">johannes.scheerer@sap.com</a>
        </div>
      </div>
    </div>
  </div>
  <div>
    <div style="display:flex;gap:2rem;align-items:center;margin-bottom:0.8rem;">
      <img :src="'/images/image1.png'" style="height:28px;object-fit:contain;" />
      <img :src="'/images/image8.png'" style="height:24px;object-fit:contain;" />
    </div>
    <div style="font-size:0.6rem;color:#94a3b8;max-width:44rem;line-height:1.5;">
      © 2026 SAP SE or an SAP affiliate company. All rights reserved. See Legal Notice on www.sap.com/legal-notice for use terms, disclaimers, disclosures, or restrictions related to this material.
    </div>
  </div>
</div>

---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;padding:3rem 4rem;">
  <div style="font-size:1.8rem;font-weight:800;color:#0f172a;margin-bottom:0.4rem;">References 🔗</div>
  <div style="width:2.5rem;height:3px;background:linear-gradient(90deg,#16a34a,#0284c7);border-radius:2px;margin-bottom:2.5rem;"></div>
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:3rem;flex:1;">
    <div>
      <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.12em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Kubernetes ☸️</div>
      <div style="display:flex;flex-direction:column;gap:0.6rem;">
        <a href="https://kubernetes.io/blog/2026/04/22/kubernetes-v1-36-release/" style="color:#0284c7;font-size:0.85rem;text-decoration:none;">Kubernetes v1.36: Haru</a>
        <a href="https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md#v1360" style="color:#0284c7;font-size:0.85rem;text-decoration:none;">Changelog v1.36.0</a>
        <a href="https://github.com/kubernetes/enhancements/issues?q=milestone%3Av1.36" style="color:#0284c7;font-size:0.85rem;text-decoration:none;">v1.36 Enhancement Tracking</a>
      </div>
    </div>
    <div>
      <div style="font-size:0.75rem;font-weight:700;letter-spacing:0.12em;text-transform:uppercase;color:#16a34a;margin-bottom:1rem;">Gardener 🪴</div>
      <div style="display:flex;flex-direction:column;gap:0.6rem;">
        <a href="https://github.com/gardener/gardener/pull/14924" style="color:#0284c7;font-size:0.85rem;text-decoration:none;">Support PR #14924</a>
        <a href="https://github.com/gardener/gardener/releases" style="color:#0284c7;font-size:0.85rem;text-decoration:none;">Gardener Releases</a>
        <a href="https://github.com/gardener/gardener/issues" style="color:#0284c7;font-size:0.85rem;text-decoration:none;">Kubernetes Release Responsible Plan</a>
      </div>
    </div>
  </div>
</div>
