---
name: anti-slop-ui
description: Use when generating or auditing landing pages, UI components, design specs, or marketing copy, especially when pressed for speed, missing real brand or proof assets, or asked to clean up busy interfaces.
---

# Anti-Slop UI

## Overview

Enforce intentional design and truthful copy before generating UI, and audit existing UI against documented AI-slop patterns without stripping functional product signals.

**Violating the letter of these rules is violating the spirit of the rules.** Subtract decoration before adding wrappers, never fabricate proof—even for demos—and never strip a pattern that performs a real UX job.

## Workflow

### 1. Load Reference Patterns
Before writing UI code, layout specs, or copy—or before auditing existing UI—consult:
- [references/anti-patterns.md](references/anti-patterns.md) for the normalized detection, replacement, and exception table.
- [references/ai-slop-sources.md](references/ai-slop-sources.md) for distilled source criteria and how to incorporate user-supplied URLs or `.md` cliché lists.
- [examples/before-after.md](examples/before-after.md) when refactoring an existing component or landing section.

If the user supplies additional URLs or markdown files listing AI design/copy clichés, merge those patterns into your audit pass before generating or editing.

### 2. Pre-Generation Guardrails (Default-Off Clichés)
Keep every pattern below **off by default** unless a Functional Exception in Step 3 applies:

- **Color & Glows:** No default indigo/purple dark-mode palettes (`bg-indigo-*`, `bg-purple-*`), blurred ambient glow orbs (`blur-3xl`), background grid/dot overlays, cursor-following glows, unmotivated gradient text (`bg-clip-text text-transparent`), gradient CTA buttons, or decorative colored left stripes on cards (`border-l-4`).
- **Containers & Symmetry:** No "boxes inside boxes" (bordered cards nested inside bordered sections), borders around every block, uniform 3-card or 6-card grids with identical icon boxes and radii, or repetitive centered-hero-to-bento templates.
- **Typography & Micro-chrome:** No unrequested default font crutches (`Inter`/`Roboto`) when a brand or expressive pairing fits, no all-caps eyebrow kickers above every heading, no meaningless `NEW`/`BETA`/`LIVE` pills or pulsing dots (`animate-pulse`), no `font-mono` on general marketing labels/inputs, and no ultra-thin low-contrast display headings (`font-extralight text-white/70`).
- **Motion & Iconography:** No sparkle icon (`✨`) spam, mixed emoji + icon-library soup, bouncing CTAs, endless logo marquees, or scroll-fade-up animations on every block.
- **Copy & Proof:** No noun-pile headlines (*"Next-Gen Autonomous Financial Reconciliation Hub"*), no spelled-out numbers where digits scan faster, no generic SaaS filler (*"Supercharge your workflow"*), and no fabricated testimonials, logos, avatars, or benchmarks.

### 3. Functional Exceptions ("Leave It When")
Never strip a pattern—even if a user asks to "remove all badges, borders, and monospace"—when it serves an observable product job:

| Pattern | Leave It When |
|---|---|
| Colored left border (`border-l-4`) | Attached to an active error, warning, or validation alert (`role="alert"`, overdue/failure banner). |
| `font-mono` / `tabular-nums` | Applied to code snippets, API keys, reference IDs (`invoice.id`), or aligned financial/table numbers. |
| Status badges & live dots | Bound to real domain state (`PAID` / `OVERDUE` / `PENDING`) or an actual live telemetry/connection stream. |
| Contrast & weight adjustments | Removing low-opacity thin type improves WCAG contrast (`>= 4.5:1` body, `>= 3:1` large text). |
| Borders & containers | Required for clear interactive boundaries (form inputs, data table rows, focus rings, distinct clickable controls). |
| Motion | Provides immediate interaction feedback (tab switch, press state, loading spinner) and respects `prefers-reduced-motion`. |

### 4. Subtract Before Adding & Zero Invented Proof
1. **Subtract first:** Fix hierarchy with spacing, alignment (left-align body/lists by default), type scale, and deliberate layout asymmetry before adding a card border, pill badge, or wrapper container.
2. **Never invent proof:** If real customer quotes, company logos, screenshots, or measured metrics are missing, **do not invent realistic-looking names, quotes, or KPIs**—not even inside `PLACEHOLDER_*` arrays rendered to the screen for a "quick demo." Render explicit `[TODO: Add verified customer quote]` slots, omit the unproven section, or wire it to an explicit empty/pending prop.

### 5. Post-Generation Self-Audit (Required)
Before returning any UI, component, or copy deliverable, run a pass against [references/anti-patterns.md](references/anti-patterns.md) and report a brief **Anti-Slop Audit** summary:
1. **Removed / Avoided:** Specific clichés stripped or kept out.
2. **Preserved Functional Signals:** Any borders, badges, or monospace rules intentionally kept (and why).
3. **Asset & Data Gaps:** Missing real photos, logos, quotes, or metrics left as explicit `TODO`s.

## Rationalizations & Red Flags

| Excuse | Reality |
|---|---|
| "It's just a 10-minute demo, so I'll put fake quotes in `PLACEHOLDER_*` constants" | Rendered fake names, quotes, and numbers still look like real claims in screenshots and demos. Omit or use explicit `TODO` slots. |
| "The PM/user said strip *all* badges, borders, and monospace" | Blanket cleanup destroys functional state, error alerts, and tabular alignment. Preserve functional signals and state why. |
| "A dark grid + subtle glow + gradient span makes the hero look finished" | Those are default AI tells. Use solid contrast, deliberate typography, and real product UI instead. |
| "Three uniform bordered cards keep the layout balanced" | Identical bordered cards inside bordered sections flatten hierarchy. Use spacing, borders only where needed, and varied rhythm. |

**Red Flags — STOP and refactor before replying:**
- Glow orbs (`blur-3xl`), grid/dot backdrops, or `bg-clip-text` gradient headlines.
- `animate-pulse` status dots or `NEW`/`LIVE` pills not tied to live state.
- Any invented person name, company name, or metric (`94%`, `$42K`) not supplied by the user.
- Error banners or invoice/money IDs stripped of functional borders, state badges, or `tabular-nums`.
