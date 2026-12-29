# anti-slop-ui

A reusable agent skill that enforces anti-AI-slop design during UI, landing page, component, and copy generation. Also audits existing UIs against documented industry sources without stripping functional signals.

## Structure

```text
anti-slop-ui/
├── SKILL.md                      # Trigger conditions, guardrails, exceptions, self-audit workflow
├── references/
│   ├── ai-slop-sources.md        # Distilled notes from Paralect, Supercharge, UX Collective, Noqode
│   └── anti-patterns.md          # Normalized Pattern / Source / Signal / Replacement / Exception table
└── examples/
    └── before-after.md           # Component refactor removing slop while preserving functional signals
```

## Installation

Copy or symlink `anti-slop-ui/` into your agent's skills directory:
- **Antigravity (project):** `<repo>/.agents/skills/anti-slop-ui`
- **Antigravity (global):** `~/.gemini/config/skills/anti-slop-ui`
- **Cross-runtime (`Codex`, `Gemini CLI`, `Copilot CLI`):** `~/.agents/skills/anti-slop-ui`
- **Claude Code:** `~/.claude/skills/anti-slop-ui`

ooooooooor just say "install this skill *link*"

## Reference Sources

1. Paralect — [Signs of AI slop in design](https://www.paralect.com/blog/signs-of-ai-slop-in-design)
2. Supercharge — [60+ Signs of AI Slop in UI Design (and How to Fix Them)](https://supercharge.design/blog/60-signs-of-ai-slop-in-design)
3. UX Collective — [How to de-slopify your designs](https://uxdesign.cc/how-to-de-slopify-your-designs-4c40c57c1dc9)
4. Noqode — [AI slop design: 10 signs your website was made by AI](https://www.noqode.fr/en/blog/design-ia-generique)
