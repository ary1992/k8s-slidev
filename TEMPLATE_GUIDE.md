# Kubernetes Release Presentation — Template Guide

## Quick start

```bash
npm install          # first time only
npm run dev          # opens http://localhost:3030
npm run export       # export to PDF (needs playwright-chromium)
```

## Design system

Light theme. All styles are inline — no external CSS classes.

| Token | Value | Used for |
|-------|-------|----------|
| Background (default) | `#f8fafc` | Most slides |
| Background (content) | `#ffffff` | Content + references slides |
| Text primary | `#0f172a` | Headings, names |
| Text secondary | `#475569` | Body copy |
| Text muted | `#94a3b8` | Labels, captions |
| Accent green | `#16a34a` | Section numbers, KEP pills, links |
| Accent blue | `#0284c7` | Reference links, gradients |
| Border | `#e2e8f0` | Dividers |

---

## What to update for each new release

### 1. Cover slide (slide 1)

| Field | Where in the file | Example |
|-------|------------------|---------|
| Version number | `font-size:3.8rem` div | `v1.35` |
| Codename | italic div below version | `Of Wind &amp; Will` |
| Date | small muted div | `August 27, 2026` |
| Presenter 1 name + photo | first presenter block | `image10.jpeg`, name div |
| Presenter 2 name + photo | second presenter block | `image7.jpeg`, name div |
| Release artwork | right panel `img` | `:src="'/images/image9.png'"` |

Replace images in `public/images/` — keep the same filenames or update the `:src` paths.

### 2. Agenda slide (slide 2)

Only update if section names or emojis change. The five rows are fixed for this release series:

```
01  Graduation Ceremony 🎓
02  Beta Bloom 🌸
03  Fresh off the Press 🗞️
04  Security, Deprecations & Removals 🧼
05  What's changing in Gardener 🪴
```

### 3. Section divider slides (slides 3, 5, 6, 7, 8)

One divider per section. Update the ghost number and title text. The structure is identical for all five — copy-paste and change only these two values:

```html
<div style="...font-size:22rem;...">01</div>   ← ghost number
<div style="...font-size:4rem;...">Graduation<br/>Ceremony 🎓</div>   ← title
```

### 4. Content slides (slide 4, and all new feature slides)

One slide per feature. Insert them **after** the matching section divider.

Copy this block verbatim and fill in the marked fields:

```html
---
layout: none
---

<div style="position:absolute;inset:0;background:#ffffff;display:flex;flex-direction:column;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:1.6rem 3rem;border-bottom:1px solid #e2e8f0;">
    <div style="font-size:1.15rem;font-weight:700;color:#0f172a;">FEATURE NAME 🎉</div>
    <a href="KEP_URL" target="_blank" style="font-size:0.78rem;font-weight:600;color:#16a34a;background:#f0fdf4;border:1px solid #bbf7d0;padding:0.3rem 0.8rem;border-radius:999px;text-decoration:none;">KEP-XXXX</a>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;padding:2rem 3rem 1.5rem;">
    <div style="flex:1;">
      <p style="color:#475569;font-size:0.95rem;margin:0 0 1.2rem;">ONE-LINE PROBLEM STATEMENT</p>

      <!-- Optional: warning/CVE callout box -->
      <div style="background:#fffbeb;border-left:3px solid #f59e0b;border-radius:0 6px 6px 0;padding:0.8rem 1rem;margin-bottom:1.5rem;font-size:0.85rem;color:#92400e;">
        <strong>CVE-XXXX-XXXX</strong> - SHORT DESCRIPTION
      </div>

      <!-- Optional: section label -->
      <div style="color:#94a3b8;font-size:0.75rem;font-weight:600;letter-spacing:0.1em;text-transform:uppercase;margin-bottom:0.8rem;">Solution</div>

      <!-- Numbered steps -->
      <div style="display:flex;flex-direction:column;gap:0.6rem;">
        <div style="display:flex;gap:1rem;align-items:flex-start;color:#334155;font-size:0.9rem;">
          <span style="min-width:1.4rem;font-weight:700;color:#16a34a;font-size:0.8rem;margin-top:0.1rem;">1</span>
          <span>STEP ONE</span>
        </div>
        <div style="display:flex;gap:1rem;align-items:flex-start;color:#334155;font-size:0.9rem;">
          <span style="min-width:1.4rem;font-weight:700;color:#16a34a;font-size:0.8rem;margin-top:0.1rem;">2</span>
          <span>STEP TWO</span>
        </div>
      </div>

      <!-- Bullet points (alternative to numbered steps) -->
      <div style="display:flex;flex-direction:column;gap:0.5rem;">
        <div style="display:flex;gap:0.8rem;color:#334155;font-size:0.9rem;">
          <span style="color:#16a34a;margin-top:0.2rem;">▸</span>
          <span>BULLET POINT</span>
        </div>
      </div>
    </div>

    <!-- Status badge + state line — always present -->
    <div style="border-top:1px solid #e2e8f0;padding-top:1rem;font-size:0.78rem;color:#94a3b8;display:flex;align-items:center;gap:0.6rem;">
      <span style="background:#dbeafe;color:#1d4ed8;border-radius:999px;padding:0.15rem 0.65rem;font-weight:600;font-size:0.72rem;">Alpha/Beta/GA/Stable</span>
      Introduced as X in vA.B - Promoted to Y in vC.D
    </div>
  </div>
</div>
```

**Badge color by stage:**

| Stage | Background | Text color |
|-------|-----------|------------|
| Alpha | `#fef3c7` | `#92400e` |
| Beta | `#dbeafe` | `#1d4ed8` |
| GA / Stable | `#dcfce7` | `#15803d` |

### 5. Thank you slide

Update presenter names, emails, and portrait `:src` paths. Logos stay the same.

### 6. References slide

Update Kubernetes version numbers in all four changelog links and the blog post URL. Update Gardener issue/PR/release numbers.

---

## Rules for AI generation

- Do NOT use HTML comments (`<!-- -->`). Vue's template compiler rejects them and breaks the slide.
- Do NOT use em-dashes (`—`). Use a plain hyphen `-` instead.
- Do NOT use `src=` for images. Always use `:src="'/images/filename.ext'"` (Vue binding).
- Every slide starts immediately after `---\nlayout: none\n---` with no blank line before the opening `<div>`.
- The outermost `<div>` on every slide must have `position:absolute;inset:0;` so it fills the slide canvas.
- Do not add `<style>` blocks anywhere in `slides.md`.
- Keep all styles inline. There is no external CSS to rely on.
