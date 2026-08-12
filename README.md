# Cubey

A curated collection of **Claude Code / AI agent skills** focused on one thing:
building **high-quality, well-designed frontends and the tooling around them**.

Every skill here is a self-contained folder with a `SKILL.md` (YAML frontmatter +
markdown instructions). Point your AI tool at the folder — or drop it into your
project's `.claude/skills/` — and the model reads the rules and follows them.

These skills were gathered from several open skill collections (see
[Attribution](#attribution)) and organised into a single, coherent library so you
don't have to dig through thousands of unrelated skills to find the good design
ones.

## How to use

**With Claude Code:** copy the skill folder you want into your project's
`.claude/skills/` directory (or your user-level `~/.claude/skills/`). Claude Code
discovers it automatically and invokes it when the task matches its `description`.

```bash
mkdir -p .claude/skills
cp -r skills/design-taste-frontend .claude/skills/
```

**With Cursor / other editors:** reference the file directly, e.g. `@SKILL.md`,
and tell the AI to read and follow it.

## Skills

### Design & visual quality

| Skill | What it does |
| --- | --- |
| [`design-taste-frontend`](skills/design-taste-frontend/) | The flagship design skill. Senior UI/UX rules that override default LLM biases — metric-based layout, strict component architecture, hardware-accelerated CSS. |
| [`high-end-visual-design`](skills/high-end-visual-design/) | Make interfaces look *expensive*: premium fonts, generous whitespace, layered depth, spring animations. Bans the generic defaults that make AI output look cheap. |
| [`minimalist-ui`](skills/minimalist-ui/) | Clean, editorial interfaces (Notion/Linear vibe). Warm monochrome palettes, typographic contrast, flat bento grids, muted pastels. No gradients or heavy shadows. |
| [`industrial-brutalist-ui`](skills/industrial-brutalist-ui/) | Raw mechanical interfaces — Swiss print meets terminal aesthetics. Rigid grids, extreme type contrast, analog degradation. For data-heavy dashboards and editorial sites. |
| [`antigravity-design-expert`](skills/antigravity-design-expert/) | Highly interactive, spatial, glassmorphism interfaces using GSAP and 3D CSS. |
| [`redesign-existing-projects`](skills/redesign-existing-projects/) | Upgrades an *existing* site/app to premium quality without a rewrite. Audits the current design, finds generic patterns, applies targeted fixes. Framework-agnostic. |

### Motion & interaction

| Skill | What it does |
| --- | --- |
| [`animejs-animation`](skills/animejs-animation/) | Build complex, high-performance web animations with Anime.js. |

### Review & compliance

| Skill | What it does |
| --- | --- |
| [`baseline-ui`](skills/baseline-ui/) | Validates animation durations, enforces a typography scale, checks component accessibility, and prevents layout anti-patterns in Tailwind CSS projects. |
| [`web-design-guidelines`](skills/web-design-guidelines/) | Reviews UI code against Web Interface Guidelines — "review my UI", "audit design", "check UX". |
| [`accessibility-compliance-accessibility-audit`](skills/accessibility-compliance-accessibility-audit/) | WCAG compliance and inclusive-design auditing: identify barriers, provide remediation guidance. |

### Frontend & API engineering

| Skill | What it does |
| --- | --- |
| [`cc-skill-frontend-patterns`](skills/cc-skill-frontend-patterns/) | Frontend patterns for React, Next.js, state management, performance, and UI best practices. |
| [`api-design-principles`](skills/api-design-principles/) | REST and GraphQL API design principles for intuitive, scalable, maintainable APIs. |
| [`e2e-testing-patterns`](skills/e2e-testing-patterns/) | Reliable end-to-end testing with Playwright and Cypress — build suites that catch bugs and cut flakiness. |

### Output discipline

| Skill | What it does |
| --- | --- |
| [`full-output-enforcement`](skills/full-output-enforcement/) | Stops the model from being lazy — bans placeholder comments and truncated code, forces complete output. |

## Repository layout

```
Cubey/
├── README.md
├── LICENSE
└── skills/
    └── <skill-name>/
        ├── SKILL.md          # frontmatter (name, description) + instructions
        └── resources/…       # optional supporting files, if the skill ships any
```

## Attribution

Cubey is a curation, not an original authoring effort. The skills here were sourced
from these open collections and remain the work of their original authors:

- **[taste-skill](https://github.com/ThisIsGravy/taste-skill)** — by
  [@lexnlin](https://x.com/lexnlin). Source of `design-taste-frontend`,
  `high-end-visual-design`, `minimalist-ui`, `industrial-brutalist-ui`,
  `redesign-existing-projects`, and `full-output-enforcement`.
- **[antigravity-awesome-skills](https://github.com/ThisIsGravy/antigravity-awesome-skills)**
  (community collection). Source of `antigravity-design-expert`, `baseline-ui`,
  `cc-skill-frontend-patterns`, `accessibility-compliance-accessibility-audit`,
  `animejs-animation`, `web-design-guidelines`, `e2e-testing-patterns`, and
  `api-design-principles`.

If you're an author and want a skill credited differently or removed, open an issue.

## Contributing

Add a skill by creating `skills/<name>/SKILL.md` with valid frontmatter:

```markdown
---
name: my-skill
description: One clear sentence on what it does and when to use it.
---

# My Skill

Instructions the model should follow…
```

Then add a row to the appropriate table above. Keep the collection focused on
design and frontend quality.
