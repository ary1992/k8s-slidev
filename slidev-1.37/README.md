# Kubernetes v1.36 — Slidev (idiomatic rewrite)

A clean, Markdown-driven rewrite of the deck in the parent folder. Same visual
design, but slide content is authored as concise Markdown + frontmatter instead
of hand-written inline-styled HTML. All styling lives in `styles/index.css`;
all structure lives in reusable layouts and components.

## Run

```bash
npm install     # first time only (or reuse the parent's node_modules)
npm run dev     # http://localhost:3030
npm run export  # PDF / PNG export (needs playwright-chromium)
```

## How it's structured

| Path | Purpose |
|------|---------|
| `slides.md` | All 28 slides — frontmatter picks a layout, body fills the slot |
| `layouts/cover.vue` | Title slide |
| `layouts/agenda.vue` | Agenda (rows via `<Item>`) |
| `layouts/section.vue` | Section divider — props: `num`, `heading`, `small` |
| `layouts/feature.vue` | Content slide — props: `heading`, `kep`/`kepUrl`/`api`/`stage`, `lead`, `badge`, `state`, `stateFull` |
| `layouts/thanks.vue` | Closing slide |
| `layouts/refs.vue` | References (groups via `<RefGroup>`) |
| `components/*.vue` | `B` (bullet), `Cols`/`Col`/`VSep` (two-column), `Item`, `RefGroup`, `Callout` |
| `styles/index.css` | Design tokens + every class |

### Authoring a feature slide

```markdown
---
layout: feature
heading: "My Feature 🎉"
kep: KEP-1234
kepUrl: https://github.com/kubernetes/enhancements/issues/1234
lead: "One-line problem statement."
badge: GA          # GA | Beta | Alpha | Breaking
state: "Alpha v1.30 - Beta v1.33 - GA v1.36"
---

<div class="blist">
  <B>First point with <code>inline code</code></B>
  <B>Second point</B>
</div>

<Callout><strong>Gardener:</strong> impact note</Callout>
```

Note: use `heading:` (not `title:`) for the on-slide header — `title` is
reserved by Slidev for the navigation/overview label.
