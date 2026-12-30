# AI Slop Reference Sources

Distilled design, structural, UX-state, and copy anti-patterns from the industry articles and diagnostics powering `anti-slop-ui`.

---

## 1. Paralect — "Signs of AI slop in design: 21 patterns that make your site look AI-generated"
- **URL:** `https://www.paralect.com/blog/signs-of-ai-slop-in-design`
- **Core Thesis:** Unguided LLMs predict statistically probable UI patterns, producing superficially sleek screens that share unmistakable visual fingerprints and erode user trust.
- **All 21 Patterns Distilled:**
  - **Cards, Borders & Density:** Colored accent stripes on rounded cards (#1); borders around every block turning pages into boxes-within-boxes (#2); overstuffed single-viewport screens trying to fill all whitespace (#11); frosted glass cards on every layer (#14); identical corner radius and soft drop shadow across buttons, inputs, and cards (#15).
  - **Typography & Micro-chrome:** Colored italic serif accent words inside sans-serif headings (#3); all-caps letter-spaced eyebrow labels above every heading (#4); badges (`NEW`, `BETA`) and green `LIVE` dots unbound to real state (#5); monospace labels and inputs faking a developer aesthetic (#6); numbers written out as words instead of scannable digits (#7); long noun-pile titles (#8); low-contrast light-gray text on white or muted dark backgrounds (#16).
  - **Color, Motion & Metaphors:** Emoji used as UI icons (#9); unreplaced placeholders instead of real avatars, logos, and images (#10); abstract visual metaphors requiring text labels (#12); **"demos made of text"** where static bullets pretend to be interactive product previews (#13); purposeless motion like pulsing dots, bouncing buttons, and logo tickers (#17); heavy scroll-appear animations on every block (#18); uncheckable social proof (#19); purple gradients (#20); ambient glow, neon borders, and grid lines on dark mode (#21).

## 2. Supercharge Design — "60+ Signs of AI Slop in UI Design (and How to Fix Them)"
- **URL:** `https://supercharge.design/blog/60-signs-of-ai-slop-in-design` (Andrija Prelec)
- **Core Thesis:** AI slop prioritizes surface decoration over hierarchy, brand specificity, and information architecture across seven categories.
- **Key Categories Distilled:**
  1. **Surface & Color Defaults:** Purple-to-blue/cyan gradients, aurora/glow blobs, ubiquitous `backdrop-blur` glassmorphism.
  2. **Typography & Hierarchy:** Unexamined safe fonts (Inter, Roboto, Arial) without intentional scale, low-contrast secondary gray text, uppercase eyebrow kickers.
  3. **Overdecoration & Meaningless Chrome:** Decorative hairlines, dots between words, pill badges, blinking status dots, bouncing CTAs.
  4. **Repetitive Layouts & Component Clichés:** Centered hero + 3 identical feature cards, colored side-stripes, sparkle (`✨`) and rocket (`🚀`) spam.
  5. **Disconnected Imagery:** Generic 3D blobs, floating geometric shapes, sterile stock portraits.
  6. **Generic UX & Marketing Copy:** SaaS buzzwords (*"Supercharge your workflow"*), *"It's not X, it's Y"* formulas, em-dash chains.
  7. **Interaction Overkill:** Scroll-triggered fade/unblur on every section and cursor-following spotlights.

## 3. UX Collective — "How to de-slopify your designs. Tips for anyone who vibecodes"
- **URL:** `https://uxdesign.cc/how-to-de-slopify-your-designs-4c40c57c1dc9` (Maya Brennan)
- **Core Thesis:** Prompting an AI "not to be sloppy" fails; treat raw AI output as Level 0 scaffolding and deliberately climb four levels of craft.
- **Four Levels of De-Slopifying:**
  - **Level 0 (One-Shot Prompt):** High visual density, centered everything, generic defaults.
  - **Level 1 (Clean Up the Slop):** Strip redundant wrappers, glows, competing dual-CTA clutter, emoji cards, and fake proof; left-align body copy and lists.
  - **Level 2 (Define the Aesthetic):** Supply concrete typefaces, curated color tokens, one consistent SVG icon family (never mixed with emojis), and real photography.
  - **Level 3 (Design It for Real):** Commit to layout hierarchy and user flow before generating surface code.

## 4. Noqode — "AI slop design: 10 signs your website was made by AI"
- **URL:** `https://www.noqode.fr/en/blog/design-ia-generique` (Amaury de Luca)
- **Key Tells:** Dark indigo/purple palettes with dot grids (#1); huge ultra-thin low-opacity headlines (#2); a Bento card for every datum (#3); identical page skeleton across industries (#4); equal visual weight on every section (#5); non-functional glowing borders (#6); zero real photos (#7); interchangeable copy (#8); invented figures/reviews (#9); zero brand specificity (#10).

## 5. Anthropic & BrainGrid — Distributional Convergence & Pre-Code Token Systems
- **URLs:**
  - Anthropic — `https://claude.com/resources/articles/improving-frontend-design-through-skills` (*Improving frontend design through Skills*)
  - BrainGrid — `https://www.braingrid.ai/blog/design-systems-for-ai-coding-stop-getting-purple-gradients` (*Design Systems for AI Coding: Stop Getting Purple Gradients*)
- **Core Thesis:** Without upfront token constraints, LLMs suffer from **distributional convergence**—sampling the high-probability median of Tailwind CSS documentation (`bg-indigo-500`) and boilerplate repos (`Inter`, purple gradients, uniform `rounded-xl shadow-md` cards).
- **Fix Discipline:** Before writing component markup on greenfield UI, commit explicitly to a token plan: surface + semantic accent palette, purposeful typography pair + step scale, spacing rhythm, and role-based radii.

## 6. Mania Design / HEY World — "Spot the Slop: A UI Designer's Guide to Fixing AI Defaults"
- **URL:** `https://www.mania.design/blog/spot-the-slop-a-ui-designers-guide-to-fixing-ai-defaults/` (Kosta Canatselis)
- **Core Thesis:** AI slop is *"design with no author"*—not broken CSS, but missing product judgment across typography, color semantics, user flows, and edge states.
- **UX & Product Tells Distilled:**
  - **Happy-path-only screens:** Generating only the populated ideal view while omitting loading, empty, zero-filter-match, validation, and actionable error states.
  - **Everything-at-once layouts:** Showing every stat, form, and option simultaneously instead of progressive disclosure structured around user journeys.
  - **Decorative over semantic color:** Using high-chroma gradients/accents as wallpaper rather than reserving color for status, hierarchy, and primary actions.

## 7. Sam Vllaco — App-Level Slop Patterns, Vibe-Coded Tells & 100-Launch Metrics
- **URLs:**
  - `https://samvllaco.com/writing/ai-slop-ui-examples` (*AI Slop UI Examples: 12 Patterns and Fixes*)
  - `https://samvllaco.com/writing/vibe-coded-app-design-fixes` (*Vibe Coded App Looks Bad? 12 Tells and How to Fix the Design*)
  - `https://samvllaco.com/writing/ai-slop-statistics` (*AI Slop Statistics 2026: 100 Launches, Measured*)
- **Key App-UI Tells Distilled:**
  - **Harsh pure-black (`#000000` / `bg-black`) backgrounds** instead of stepped off-black neutrals (`zinc-950` / `neutral-950` + `zinc-900`), causing halation and forcing heavy borders to separate layers.
  - **Spacing with no scale:** Arbitrary pixel gaps/padding (`13px`, `18px`, `19px`, `22px`) unbound to a coherent `4/8/12/16/24/32/48/64` spacing scale.
  - **Type without steps:** Near-identical sizes (`14px`, `15px`, `16px`, `17px`) that lack clear hierarchy leaps and fail the squint test.
  - **Competing primary filled buttons:** Multiple high-emphasis filled CTAs fighting for attention in the same header, toolbar, or card.
  - **Autopilot motion & lazy microcopy:** Arbitrary hover-lifts/pulses paired with object-less labels like `"Submit"`, `"Learn more"`, and vague `"Something went wrong"` errors.

## 8. Mateusz Sikora & TeneX Studio — Code, Token & Copy Fingerprints
- **URLs:**
  - Mateusz Sikora — `https://sikora.software/blog/top-10-signs-a-website-was-built-by-ai/` (*Top 10 Signs a Website Was Built by AI*)
  - TeneX Studio — `https://tenex.studio/blog/ai-slop-8-signs-a-website-was-generated-by-ai` (*AI slop: 8 signs a website was generated by AI*)
- **Key Fingerprints Distilled:**
  - **Exact default dark tokens:** Slate `#0f172b` paired with Indigo `#615fff` → Violet `#8e51ff` orbs and floating hero social-proof pills (`✨ AI-Powered`, `Trusted by 10,000+ teams`).
  - **Em-dash (`—`) clause-glue:** Overusing `—` in headlines, subheads, and cards (*"Ship faster — without guesswork — at scale"*) plus mixed curly/straight quote paste artifacts.
  - **Swap-test failure & training-data personas:** Copy that still fits if you swap in any competitor's name, paired with default persona names (*Sarah Johnson*, *John Smith*, *Alex Chen*) and uncanny glossy AI-generated stock portraits.

## 9. Pixel Anas, Illos.dev, The Crit, Design with Neha & SaaStr — Component-Kit Diagnostics
- **URLs:**
  - Pixel Anas — `https://www.pixelanas.com/blog/10-signs-of-ai-generated-website-design-and-how-to-fix-them`
  - Illos.dev — `https://illos.dev/guides/vibe-coded-websites`
  - The Crit — `https://thecrit.co/does-your-ai-built-app-look-vibe-coded/` & `https://thecrit.co/why-your-vibe-coded-app-looks-like-every-other-ai-app/` (Nikki Kipple)
  - Design with Neha — `https://www.designwithneha.in/writing/how-to-avoid-ai-slop-in-your-ai-generated-designs`
  - SaaStr — `https://www.saastr.com/gemini-3-solves-one-of-the-biggest-headaches-with-vibe-coding-now-your-site-doesnt-have-to-look-like-it-was-vibe-coded/`
- **Key Component Tells Distilled:**
  - **Glow halos around everything interactive:** Wrapping buttons, inputs, and cards in permanent outer `shadow-[0_0_...]` glows so every control shouts simultaneously.
  - **Icon-in-tinted-square monotony:** Wrapping every feature, stat, or homogeneous list row in a soft tinted rounded box (`rounded-lg bg-indigo-500/10 p-2`) with a default Lucide/Heroicon.
  - **Mechanical zero-rhythm spacing & Bento reflex:** Chopping every screen into uniform rounded Bento boxes with equal padding and zero focal contrast.

---

## 10. Incorporating Optional User-Supplied Sources
When the user provides additional URLs or local `.md` files containing team style bans or copy clichés:
1. Read/fetch the supplied source before generating or auditing UI.
2. Treat every user-supplied cliché rule as additive to [anti-patterns.md](anti-patterns.md), while still honoring the Functional Exceptions in `SKILL.md` unless the user explicitly overrides a specific exception.
3. Cite the custom source alongside any flagged finding in the Post-Generation Self-Audit.
