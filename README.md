# Cube Skills

A curated collection of **Claude Code / AI agent skills** focused on one thing:
building **high-quality, well-designed frontends and the tooling around them**.

Every skill here is a self-contained folder with a `SKILL.md` (YAML frontmatter +
markdown instructions). Point your AI tool at the folder — or drop it into your
project's `.claude/skills/` — and the model reads the rules and follows them.

These skills were gathered from several open skill collections (see
[Attribution](#attribution)) and organised into a single, coherent library so you
don't have to dig through thousands of unrelated skills to find the good
design-and-frontend ones.

## How to use

**With Claude Code:** copy the skill folder you want into your project's
`.claude/skills/` directory (or your user-level `~/.claude/skills/`). Claude Code
discovers it automatically and invokes it when the task matches its `description`.

```bash
mkdir -p .claude/skills
cp -r skills/design-taste-frontend .claude/skills/
```

Copy as many as you like, or the whole set:

```bash
cp -r skills/* .claude/skills/
```

**With Cursor / other editors:** reference the file directly, e.g. `@SKILL.md`,
and tell the AI to read and follow it.

## Skills

**43 skills**, grouped by focus. Each links to its folder; every folder holds a `SKILL.md` (plus optional `resources/` support files).

### Design & visual quality

| Skill | Source | What it does |
| --- | --- | --- |
| [`design-taste-frontend`](skills/design-taste-frontend/) | taste-skill | Senior UI/UX Engineer. Architect digital interfaces overriding default LLM biases. Enforces metric-based rules, strict component architecture, CSS hardware a… |
| [`high-end-visual-design`](skills/high-end-visual-design/) | taste-skill | Teaches the AI to design like a high-end agency. Defines the exact fonts, spacing, shadows, card structures, and animations that make a website feel expensiv… |
| [`minimalist-ui`](skills/minimalist-ui/) | taste-skill | Clean editorial-style interfaces. Warm monochrome palette, typographic contrast, flat bento grids, muted pastels. No gradients, no heavy shadows. |
| [`industrial-brutalist-ui`](skills/industrial-brutalist-ui/) | taste-skill | Raw mechanical interfaces fusing Swiss typographic print with military terminal aesthetics. Rigid grids, extreme type scale contrast, utilitarian color, anal… |
| [`antigravity-design-expert`](skills/antigravity-design-expert/) | antigravity-awesome-skills | Core UI/UX engineering skill for building highly interactive, spatial, weightless, and glassmorphism-based web interfaces using GSAP and 3D CSS. |
| [`redesign-existing-projects`](skills/redesign-existing-projects/) | taste-skill | Upgrades existing websites and apps to premium quality. Audits current design, identifies generic AI patterns, and applies high-end design standards without… |
| [`frontend-design`](skills/frontend-design/) | antigravity-awesome-skills | Create distinctive, production-grade frontend interfaces with intentional aesthetics, high craft, and non-generic visual identity. Use when building or styli… |
| [`mobile-design`](skills/mobile-design/) | antigravity-awesome-skills | Mobile-first design and engineering doctrine for iOS and Android apps. Covers touch interaction, performance, platform conventions, offline behavior, and mob… |
| [`ui-ux-designer`](skills/ui-ux-designer/) | antigravity-awesome-skills | Create interface designs, wireframes, and design systems. Masters user research, accessibility standards, and modern design tools. |
| [`ui-ux-pro-max`](skills/ui-ux-pro-max/) | antigravity-awesome-skills | UI/UX design intelligence. 50 styles, 21 palettes, 50 font pairings, 20 charts, 9 stacks (React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwi… |
| [`ui-skills`](skills/ui-skills/) | antigravity-awesome-skills | Opinionated, evolving constraints to guide agents when building interfaces |
| [`design-orchestration`](skills/design-orchestration/) | antigravity-awesome-skills | Orchestrates design workflows by routing work through brainstorming, multi-agent review, and execution readiness in the correct order. |
| [`design-spells`](skills/design-spells/) | antigravity-awesome-skills | Curated micro-interactions and design details that add "magic" and personality to websites and apps. |
| [`kpi-dashboard-design`](skills/kpi-dashboard-design/) | antigravity-awesome-skills | Design effective KPI dashboards with metrics selection, visualization best practices, and real-time monitoring patterns. Use when building business dashboard… |
| [`hig-components-layout`](skills/hig-components-layout/) | antigravity-awesome-skills | Apple Human Interface Guidelines for layout and navigation components. |

### Design systems & styling

| Skill | Source | What it does |
| --- | --- | --- |
| [`tailwind-design-system`](skills/tailwind-design-system/) | antigravity-awesome-skills | Build scalable design systems with Tailwind CSS, design tokens, component libraries, and responsive patterns. Use when creating component libraries, implemen… |
| [`tailwind-patterns`](skills/tailwind-patterns/) | antigravity-awesome-skills | Tailwind CSS v4 principles. CSS-first configuration, container queries, modern patterns, design token architecture. |
| [`radix-ui-design-system`](skills/radix-ui-design-system/) | antigravity-awesome-skills | Build accessible design systems with Radix UI primitives. Headless component customization, theming strategies, and compound component patterns for productio… |
| [`shadcn`](skills/shadcn/) | antigravity-awesome-skills | Manages shadcn/ui components and projects, providing context, documentation, and usage patterns for building modern design systems. |
| [`theme-factory`](skills/theme-factory/) | antigravity-awesome-skills | Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing pages, etc. There are 10 pre-set themes with colors… |
| [`baseline-ui`](skills/baseline-ui/) | antigravity-awesome-skills | Validates animation durations, enforces typography scale, checks component accessibility, and prevents layout anti-patterns in Tailwind CSS projects. Use whe… |

### Motion & interaction

| Skill | Source | What it does |
| --- | --- | --- |
| [`animejs-animation`](skills/animejs-animation/) | antigravity-awesome-skills | Advanced JavaScript animation library skill for creating complex, high-performance web animations. |
| [`threejs-animation`](skills/threejs-animation/) | antigravity-awesome-skills | Three.js animation - keyframe animation, skeletal animation, morph targets, animation mixing. Use when animating objects, playing GLTF animations, creating p… |
| [`fixing-motion-performance`](skills/fixing-motion-performance/) | antigravity-awesome-skills | Audit and fix animation performance issues including layout thrashing, compositor properties, scroll-linked motion, and blur effects. Use when animations stu… |

### Frontend engineering (React / Next.js)

| Skill | Source | What it does |
| --- | --- | --- |
| [`cc-skill-frontend-patterns`](skills/cc-skill-frontend-patterns/) | antigravity-awesome-skills | Frontend development patterns for React, Next.js, state management, performance optimization, and UI best practices. |
| [`frontend-dev-guidelines`](skills/frontend-dev-guidelines/) | antigravity-awesome-skills | Opinionated frontend development standards for modern React + TypeScript applications. Covers Suspense-first data fetching, lazy loading, feature-based archi… |
| [`senior-frontend`](skills/senior-frontend/) | antigravity-awesome-skills | Frontend development skill for React, Next.js, TypeScript, and Tailwind CSS applications. Use when building React components, optimizing Next.js performance,… |
| [`frontend-developer`](skills/frontend-developer/) | antigravity-awesome-skills | Build React components, implement responsive layouts, and handle client-side state management. Masters React 19, Next.js 15, and modern frontend architecture. |
| [`react-best-practices`](skills/react-best-practices/) | antigravity-awesome-skills | React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be used when writing, reviewing, or refactoring React/Next.j… |
| [`react-patterns`](skills/react-patterns/) | antigravity-awesome-skills | Modern React patterns and principles. Hooks, composition, performance, TypeScript best practices. |
| [`react-ui-patterns`](skills/react-ui-patterns/) | antigravity-awesome-skills | Modern React UI patterns for loading states, error handling, and data fetching. Use when building UI components, handling async data, or managing UI states. |
| [`react-state-management`](skills/react-state-management/) | antigravity-awesome-skills | Master modern React state management with Redux Toolkit, Zustand, Jotai, and React Query. Use when setting up global state, managing server state, or choosin… |
| [`nextjs-best-practices`](skills/nextjs-best-practices/) | antigravity-awesome-skills | Next.js App Router principles. Server Components, data fetching, routing patterns. |
| [`nextjs-app-router-patterns`](skills/nextjs-app-router-patterns/) | antigravity-awesome-skills | Master Next.js 14+ App Router with Server Components, streaming, parallel routes, and advanced data fetching. Use when building Next.js applications, impleme… |

### Accessibility & UI review

| Skill | Source | What it does |
| --- | --- | --- |
| [`accessibility-compliance-accessibility-audit`](skills/accessibility-compliance-accessibility-audit/) | antigravity-awesome-skills | You are an accessibility expert specializing in WCAG compliance, inclusive design, and assistive technology compatibility. Conduct audits, identify barriers,… |
| [`wcag-audit-patterns`](skills/wcag-audit-patterns/) | antigravity-awesome-skills | Conduct WCAG 2.2 accessibility audits with automated testing, manual verification, and remediation guidance. Use when auditing websites for accessibility, fi… |
| [`web-design-guidelines`](skills/web-design-guidelines/) | antigravity-awesome-skills | Review UI code for Web Interface Guidelines compliance. Use when asked to review my UI, check accessibility, audit design, review UX, or check my site agains… |
| [`ui-visual-validator`](skills/ui-visual-validator/) | antigravity-awesome-skills | Rigorous visual validation expert specializing in UI testing, design system compliance, and accessibility verification. |

### Testing

| Skill | Source | What it does |
| --- | --- | --- |
| [`e2e-testing-patterns`](skills/e2e-testing-patterns/) | antigravity-awesome-skills | Master end-to-end testing with Playwright and Cypress to build reliable test suites that catch bugs, improve confidence, and enable fast deployment. Use when… |
| [`e2e-testing`](skills/e2e-testing/) | antigravity-awesome-skills | End-to-end testing workflow with Playwright for browser automation, visual regression, cross-browser testing, and CI/CD integration. |
| [`playwright-skill`](skills/playwright-skill/) | antigravity-awesome-skills | Complete browser automation with Playwright. Auto-detects dev servers, writes clean test scripts to /tmp. Test pages, fill forms, take screenshots, check res… |

### API design

| Skill | Source | What it does |
| --- | --- | --- |
| [`api-design-principles`](skills/api-design-principles/) | antigravity-awesome-skills | Master REST and GraphQL API design principles to build intuitive, scalable, and maintainable APIs that delight developers. Use when designing new APIs, revie… |

### Output discipline

| Skill | Source | What it does |
| --- | --- | --- |
| [`full-output-enforcement`](skills/full-output-enforcement/) | taste-skill | Overrides default LLM truncation behavior. Enforces complete code generation, bans placeholder patterns, and handles token-limit splits cleanly. Apply to any… |

## Repository layout

```
cube-skills/
├── README.md
├── LICENSE
└── skills/
    └── <skill-name>/
        ├── SKILL.md          # frontmatter (name, description) + instructions
        └── resources/…       # optional supporting files, if the skill ships any
```

## Curation notes

This is a *curated* pull, not a mirror. From the source collections we included
every skill relevant to **design, frontend engineering, styling, motion,
accessibility, UI review, and frontend testing**. We deliberately left out:

- **Agents** (e.g. the `agency-agents` collection) — those are `.claude/agents/`
  definitions with a different schema, not `SKILL.md` skills.
- **Org- or tool-specific skills** — e.g. brand kits tied to a single company, or
  skills that only drive a specific external product.
- **Off-theme skills** — backend/devops/infra, marketing, and non-web output.

Frontmatter was normalised where needed so every `SKILL.md` parses as valid YAML.

### Local modifications

A few skills carried pre-existing defects or references that don't resolve inside
this curated subset. These were patched for correctness and self-consistency (the
skills otherwise remain their authors' work):

- **Dangling references removed** — `react-state-management`, `kpi-dashboard-design`,
  `ui-ux-designer`, and `ui-visual-validator` pointed at a
  `resources/implementation-playbook.md` that never existed upstream; the broken
  directive was removed.
- **`e2e-testing`** — its workflow prompts referenced skills not bundled here
  (`browser-automation`, `github-actions-templates`, …); the actionable prompts now
  use the bundled `playwright-skill` / `e2e-testing-patterns`, and a note lists the
  optional external references.
- **`senior-frontend`** helper scripts — the component generator now exports the
  `*Props` interface it re-exports and emits a correct barrel for hooks; the
  scaffolder emits a Vite-compatible ESLint config (instead of `next/core-web-vitals`)
  for the React/Vite template, with matching devDependencies.
- **`api-design-principles`** — the REST template's 404 handler returned `details`
  in a shape its own `ErrorResponse` model rejected (500 instead of 404); fixed.
- **`playwright-skill`** — `createContext` no longer drops env-injected HTTP headers
  when a caller passes their own `extraHTTPHeaders`.

## Attribution

Cube Skills is a curation, not an original authoring effort. The skills here remain the
work of their original authors, sourced from these open collections:

- **[taste-skill](https://github.com/ThisIsGravy/taste-skill)** — by
  [@lexnlin](https://x.com/lexnlin). Source of the six `taste-skill`-tagged skills
  above.
- **[antigravity-awesome-skills](https://github.com/ThisIsGravy/antigravity-awesome-skills)**
  — a community skill collection. Source of every `antigravity-awesome-skills`-tagged
  skill above; individual skills carry their own `source` metadata in their
  frontmatter.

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
