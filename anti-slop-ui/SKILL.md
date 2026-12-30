---
name: anti-slop-ui
description: Use when generating or auditing landing pages, UI components, app views, design specs, or marketing copy, especially when rushed to ship a demo, missing real brand or proof assets, tempted to ship happy-path-only screens, or asked to clean up busy or vibe-coded interfaces.
---

# Anti-Slop UI

## Overview

Enforce intentional design, resilient UX states, and truthful copy before generating UI, and audit existing UI against documented AI-slop patterns without stripping functional product signals.

**Violating the letter of these rules is violating the spirit of the rules.** Commit to tokens before writing greenfield markup, subtract decoration before adding wrappers, design unhappy paths alongside happy paths, never fabricate proof (even for demos), and never strip a pattern that performs a real UX job.

## Workflow

### 1. Load Reference Patterns & Commit Tokens
Before writing UI code, layout specs, or copy, or before auditing existing UI, consult:
- [references/anti-patterns.md](references/anti-patterns.md) for the normalized 29-pattern detection, replacement, and exception table.
- [references/ai-slop-sources.md](references/ai-slop-sources.md) for distilled criteria across 9 industry source groups and how to merge user-supplied URLs or `.md` cliché lists.
- [examples/before-after.md](examples/before-after.md) when refactoring an existing component or screen.

**Pre-code token check (greenfield UI):** To defeat distributional convergence, adopt the repo's existing design tokens, or explicitly pick a stepped neutral surface + semantic accent palette, intentional font pairing + distinct type steps, strict spacing scale (`4/8/12/16/24/32/48/64px`), and role-based corner radii *before* emitting JSX/CSS.

### 2. Pre-Generation & Audit Guardrails (Default-Off Clichés)
Flag and replace every pattern below during generation **and** existing-UI audits unless a Functional Exception in Step 3 applies:

- **Color, Surfaces & Glows:** No default `#0f172b` / `bg-slate-950` + `indigo-*`/`purple-*` (`#615fff`/`#8e51ff`) palettes, harsh pure-black `#000000` (`bg-black`) page/panel bases (use stepped off-blacks like `zinc-950`/`neutral-950` + `zinc-900`), `blur-3xl` glow orbs, dot/grid overlays, cursor spotlights, **permanent outer glow halos (`shadow-[0_0_...]`) on buttons/cards/inputs**, unmotivated gradient text (`bg-clip-text text-transparent`), gradient primary CTAs, ubiquitous `backdrop-blur` glass cards, or decorative colored card stripes (`border-l-4`).
- **Containers, Density & Action Hierarchy:** No "boxes inside boxes" (bordered cards inside bordered sections), borders around every block, uniform 3/6-card or Bento grids padded to equal text lengths, identical radii/shadows across controls and containers, **overstuffed single-screen cramming** (use progressive disclosure instead of showing stats, onboarding, forms, filters, and lists all permanently expanded), or **competing primary filled buttons** side-by-side in the same header, toolbar, or card.
- **Typography, Scale & Contrast:** No unexamined `Inter`/`Roboto` defaults when an intentional pairing fits, **no off-grid arbitrary pixel spacing (`p-[19px]`, `space-y-[13px]`, `gap-[11px]`) or step-less type sizes (`14px` to `17px` without clear hierarchy leaps)**, no low-contrast thin headings (`font-extralight text-white/70`) **and no low-contrast muted body, subtitle, or caption copy (`text-white/35`, `text-gray-300` on white; all non-disabled text must pass WCAG AA `>= 4.5:1` body / `>= 3:1` large)**, no all-caps eyebrow kickers above every heading, no colored italic serif accent words in sans-serif titles, no static `NEW`/`BETA`/`LIVE`/`✨ AI-Powered` pills or unbound `animate-pulse` dots, and no `font-mono` on general prose labels or buttons.
- **UX States, Iconography & Motion:** No **happy-path-only collection/data views** (handle `loading`, `empty` with a next step, `no-results`, and conditional `error` states with specific recovery instead of always-visible or vague `"Something went wrong."` banners), no **"demos made of text"** (containers labeled *"Interactive/Live Preview"* that only render static bullet steps), no **decorative tinted-square icon wrappers (`rounded-lg bg-*/10 p-2`) repeated on homogeneous stats or list rows**, no `✨`/`🚀` or mixed emoji+SVG soup, and no scroll-fade-up, bouncing CTA, or static-card hover-lift clutter.
- **Copy & Proof:** No **em-dash (`—`) clause-glue chains** (*"Ship faster — without guesswork — at scale"*), noun-pile titles, `"It's not X, it's Y"` formulas, swap-test filler that fits any competitor, **vague object-less CTAs (`"Submit"`, `"Learn more"`)**, spelled-out numbers where digits scan faster, mixed curly/straight quote paste artifacts, sterile AI stock portraits, training-data personas (*Sarah Johnson*, *John Smith*, *Alex Chen*), or fabricated testimonials, logos, and KPIs.

### 3. Functional Exceptions ("Leave It When")
Never strip a pattern, even when asked for a blanket cleanup, when an observable product job holds:

| Pattern | Leave It When |
|---|---|
| Colored left border (`border-l-4`) | Attached to a conditional active error, warning, or validation alert (`role="alert"`, overdue/failure banner). |
| `font-mono` / `tabular-nums` | Applied to code, CLI flags, URLs/webhooks, API keys/secrets (`whsec_...`), record IDs (`INV-2048`), or aligned numeric figures. |
| Status badges & live dots | Bound to real domain state (`PAID` / `OVERDUE` / `FAILING`) or an active live connection/telemetry stream. |
| Tinted or distinct icons | Differentiating heterogeneous categories/statuses at a glance (e.g., distinct file types or event severities), not repeated on identical rows. |
| Pure `#000` or indigo palette | Explicitly mandated by a documented brand token file, OLED true-black theme, or OS high-contrast mode. |
| Borders & containers | Required for clear interactive hit targets (form inputs, selectable rows, focus rings, split panes). |
| Leaf without collection states | Purely presentational leaf cell/badge whose parent container explicitly owns `loading` / `empty` / `error` handling. |
| Motion | Provides immediate user-triggered state/loading feedback (`motion-safe:animate-spin`) and honors `prefers-reduced-motion`. |

### 4. Subtract First, Complete States & Zero Invented Proof
1. **Subtract before wrapping:** Establish hierarchy through spacing on a strict scale, left-aligned prose/lists, clear typographic steps, one primary CTA per view, and progressive disclosure before adding borders, icon boxes, or badges.
2. **Design unhappy paths:** Every data-bearing view or form needs honest `loading`, `empty`, and conditional `error` handling with specific cause and recovery copy, never an unconditional or generic `"Something went wrong."` block.
3. **Never invent proof:** If verified customer quotes, company logos, screenshots, or measured metrics are absent, **never invent names, quotes, portraits, or KPIs**, not even in `PLACEHOLDER_*` demo constants. Use explicit `[TODO: Add verified customer quote]` slots, omit the unproven section, or wire an empty/pending state.

### 5. Post-Generation Self-Audit (Required)
Before returning any UI, component, refactor, or copy deliverable, verify against [references/anti-patterns.md](references/anti-patterns.md) and report a concise **Anti-Slop Audit**:
1. **Removed / Avoided:** Specific visual, structural, UX-state, and copy clichés eliminated.
2. **Preserved Functional Signals:** Borders, state badges, monospace/tabular tokens, or interaction cues intentionally kept (and why).
3. **Asset & Data Gaps:** Missing real photos, logos, quotes, metrics, or backend handlers left as explicit `TODO`s or props.

## Rationalizations & Red Flags

| Excuse | Reality |
|---|---|
| "QA/PM locked layout, `#000` background, pixel spacing, or button labels" | If the user invoked an `anti-slop-ui` audit/refactor, `bg-black`, off-grid `p-[19px]`, competing glowing CTAs, `"Submit"`/`"Learn more"`, and missing empty/error states *are* explicit violations in `anti-patterns.md`. Fix them unless a Step 3 Functional Exception holds. |
| "Low contrast only applies to thin hero headings, not `<p>` subtitles" | WCAG AA (`>= 4.5:1`) applies to body, subtitle, and caption copy (`text-white/35` and light gray on white fail). Fix all non-disabled low-contrast text. |
| "The bullet steps describe real actions, so the 'Interactive Live Preview' card is fine" | Static text inside a box titled *"Interactive/Live Preview"* is a Paralect #13 "demo made of text." Either build real interactive controls or rename/render it honestly as plain setup steps. |
| "Icon wrappers aren't in a 3-card grid, so `rounded-lg bg-*/10 p-2` on every row is fine" | Repeating identical tinted icon boxes on homogeneous list rows or stats is decorative noise. Strip redundant icon wrappers. |
| "It's a 10-minute demo, so happy-path `.map()` and `PLACEHOLDER_*` quotes are fine" | Demo screenshots leak fake claims and fail on empty arrays. Add honest empty/loading/error handling and explicit `TODO` proof slots. |
| "The user said strip *all* badges, borders, and monospace" | Blanket deletion breaks active `role="alert"` banners, domain status badges, and `tabular-nums` financial alignment. Preserve functional signals and explain why. |

**Red Flags: STOP and refactor before replying:**
- `bg-black` (`#000`), indigo/purple dark defaults, `blur-3xl` orbs, dot/grid overlays, `bg-clip-text` gradient headlines, or `shadow-[0_0_...]` glows on buttons/cards.
- Arbitrary off-grid spacing (`p-[19px]`, `gap-[13px]`), flat `14px` to `17px` type sizes, or `text-white/35` low-contrast subtitles.
- Two filled primary CTAs side-by-side, `"Submit"` / `"Learn more"` button labels, or em-dash (`—`) tagline chains.
- Static bullet text masquerading as an *"Interactive / Live Preview"*, repeated tinted icon squares on homogeneous rows, or `.map()` views with no empty/loading/conditional-error handling.
- Unconditional `"Something went wrong."` banners, unbound `animate-pulse` dots / `NEW` pills, or any invented person name (*Sarah Johnson*), logo, or KPI (`94%`, `$42K`).
