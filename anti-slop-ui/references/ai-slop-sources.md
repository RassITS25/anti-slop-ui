# AI Slop Reference Sources

Distilled design, structural, and copy anti-patterns from the four core reference articles used by `anti-slop-ui`.

---

## 1. Paralect — "Signs of AI slop in design: 21 patterns that make your site look AI-generated"
- **URL:** `https://www.paralect.com/blog/signs-of-ai-slop-in-design`
- **Core Thesis:** Unguided LLMs predict statistically probable UI patterns, producing polished-looking pages that share unmistakable visual fingerprints and erode trust.
- **Key Patterns Distilled:**
  - **Cards & Containers:** Colored accent stripes on rounded cards (`border-l-4` used purely as decoration); borders wrapped around every single block instead of whitespace; identical corner radii and soft shadows on buttons, inputs, and cards (flattening click affordance).
  - **Typography & Micro-chrome:** Colored italic accent words inside headings; all-caps eyebrow labels above every section heading; monospace labels/inputs on non-technical UI; numbers spelled out as words where digits scan faster; long titles crammed with stacked nouns.
  - **Meaningless Decoration & Motion:** Badges and pulsing dots with no real state; visual metaphors that need text labels to explain abstract shapes; purple/blue gradients on backgrounds, buttons, and text; glow/neon halos and dark-mode grid lines; pulsing/bouncing motion and heavy scroll-fade animations on every block; emoji bullets.
  - **Assets:** Unreplaced placeholders (initials in colored circles, grey logo boxes, empty image frames) left in place of real photos, logos, or screenshots.

## 2. Supercharge Design — "60+ Signs of AI Slop in UI Design (and How to Fix Them)"
- **URL:** `https://supercharge.design/blog/60-signs-of-ai-slop-in-design` (Andrija Prelec)
- **Core Thesis:** AI slop looks superficially modern but lacks intentional design decisions—prioritizing surface flair over clarity, brand identity, and information architecture across seven categories.
- **Key Categories Distilled:**
  1. **Surface & Color Defaults:** Purple-to-blue/cyan gradients, ambient aurora/glow blobs, frosted glassmorphism (`backdrop-blur`) applied everywhere instead of purposeful layering.
  2. **Typography & Hierarchy:** Unexamined safe fonts (Inter, Roboto, Arial) without intentional scale, low-contrast secondary gray text, ubiquitous uppercase letter-spaced eyebrow kickers.
  3. **Overdecoration & Meaningless Chrome:** Decorative hairlines, dots between words, pill badges, blinking green status dots, bouncing buttons, status indicators disconnected from real state.
  4. **Repetitive Layouts & Component Clichés:** "Hero headline + centered text + 3 identical feature cards" template, colored side-stripes on cards, sparkle (`✨`) and rocket icon spam.
  5. **Disconnected or Fake Imagery:** Generic 3D blobs, abstract floating shapes, stock portraits, and placeholder avatars unrelated to the product.
  6. **Generic UX & Marketing Copy:** Interchangeable SaaS buzzwords (*"Supercharge your workflow"*, *"Unlock your potential"*), formulaic *"It's not X, it's Y"* phrasing, excessive em-dashes, repetitive cadence.
  7. **Animation & Interaction Overkill:** Scroll-triggered fade/unblur on every block and cursor-following glow effects.
- **Fix Discipline:** Define tokens (type scale, spacing, color logic) *before* prompting; strip every border, badge, gradient, and animation that lacks a functional job.

## 3. UX Collective — "How to de-slopify your designs. Tips for anyone who vibecodes"
- **URL:** `https://uxdesign.cc/how-to-de-slopify-your-designs-4c40c57c1dc9` (Maya Brennan)
- **Core Thesis:** Asking an AI "not to be sloppy" fails; treat first-draft AI output as raw material and move deliberately up four levels of craft.
- **Four Levels of De-Slopifying:**
  - **Level 0 (One-Shot Prompt):** Raw single-prompt output with high visual density, repetitive centered layouts, and generic defaults.
  - **Level 1 (Clean Up the Slop):** Recognize and strip redundant wrappers, ornamental glows, double primary/secondary CTA clutter, emoji-heavy cards, and fake social proof. Fix alignment (left-align body copy and lists instead of centering everything).
  - **Level 2 (Define the Aesthetic):** Replace vague adjectives with concrete inputs—distinct typefaces, curated color palettes, consistent single-family icon sets (e.g., Lucide without mixed emojis), and real photography.
  - **Level 3 (Design It for Real):** Establish layout blueprints and visual hierarchy in a real design tool or structural spec before generating surface code.

## 4. Noqode — "AI slop design: 10 signs your website was made by AI"
- **URL:** `https://www.noqode.fr/en/blog/design-ia-generique` (Amaury de Luca)
- **Core Thesis:** Unguided AI websites converge on ten recognizable tells that make distinct products look interchangeable.
- **The 10 Signs:**
  1. Indigo and purple palette on a dark background (often paired with blurred glows and dot grids).
  2. Huge headlines in a very thin font weight (and low opacity/contrast that fails readability).
  3. A card for every piece of information (overused bento grids).
  4. The same layout template for every product.
  5. Every section carrying equal visual weight (no hierarchy or pacing).
  6. Decoration that does not serve the user (pointless glowing borders, hover gimmicks).
  7. Visuals without a single real photo (generic 3D shapes or stock portraits).
  8. Copy that could fit any website (filler vocabulary and punctuation quirks).
  9. Invented figures and reviews (fabricated testimonials and metrics).
  10. Nothing specific to the brand.

---

## 5. Incorporating Optional User-Supplied Sources
When the user provides additional URLs or local `.md` files containing team style bans or copy clichés:
1. Read/fetch the supplied source before generating or auditing UI.
2. Treat every user-supplied cliché rule as additive to [anti-patterns.md](anti-patterns.md), while still honoring the Functional Exceptions in `SKILL.md` unless the user explicitly overrides a specific exception.
3. Cite the custom source alongside any flagged finding in the Post-Generation Self-Audit.
