# Provider & Model Routing Comparison (`SE-M7`)

- **Module:** Provider & Model Routing for AI-Native Engineering Workflows (`SE-M7`)
- **Tracker:** AC-26
- **Harness:** OpenCode (v2.4.3) in VS Code terminal
- **Repo:** [AnishChaurasiaCel/Bug-Tracker](https://github.com/AnishChaurasiaCel/Bug-Tracker)
- **Models Compared:**
  - **Claude Opus 5.5** (`Anthropic` · `medium` effort) — Commit: `14c4abdc447bff4c15295f7bcdf650c3d4483695`
  - **DeepSeek V4.1 Flash Free** (`Personal / OpenCode` · `low` effort) — Commit: `735459b86299c80551b336ef0d5a03ff7a748452`

---

## Prompt Used

> Upgrade the Bug Tracking System dashboard UI to a clean, modern enterprise design (like Linear or Jira) while keeping all existing functionality, routing, and data intact. Implement a cohesive color system that supports both Light mode and a deep slate Dark mode wired to the existing theme toggle, ensuring cards, borders, sidebar, header, and charts adapt smoothly without unstyled white backgrounds. Polish the 6 top KPI cards with soft semantic icon badges and clear typography, improve the status and priority bar charts with distinct accessible colors and theme-aware gridlines/labels, and style the Recently created and Recently updated lists into clean interactive rows with status pills.

---

## What Happened in Each Run

### Run 1: Claude Opus 5.5 (`Anthropic`)
**Commit:** [14c4abdc447bff4c15295f7bcdf650c3d4483695](https://github.com/AnishChaurasiaCel/Bug-Tracker/commit/14c4abdc447bff4c15295f7bcdf650c3d4483695) (13 files changed)
- **Usage & Cost:** 110,392 tokens (11% context) · 6m 39s · $2.28
- **Observations:**
  - Before changing any styles, Opus read through the existing test files (`themeTokens.test.ts`, `StatusBadge.test.tsx`, `DashboardPage.test.tsx`, and `bugDisplay.test.ts`). Because it checked those first, it updated the test assertions for the new dark-mode hex colors and added tests for contrast and status pills.
  - It fixed the left sidebar so it actually responds to the light/dark theme toggle instead of staying stuck in dark navy in light mode.
  - On the priority chart, it replaced the all-purple bars with a distinct grey -> amber -> orange -> red scale so P1–P4 are easy to tell apart and pass contrast checks.
  - It also noticed that the "Critical / high priority" KPI card actually queries `severity` in the backend and added a small subtitle explaining that, plus loading skeletons and an error box.
  - One minor downside visually: giving all 6 KPI cards full pastel backgrounds in light mode looks a bit loud compared to plain white cards.

### Run 2: DeepSeek V4.1 Flash Free (`OpenCode`)
- **Commit:** [15b2cdd73a5d0916e184a8fe64b688c057dd84ee](https://github.com/AnishChaurasiaCel/Bug-Tracker/commit/15b2cdd73a5d0916e184a8fe64b688c057dd84ee) (7 files changed)
- **Usage & Cost:** 80,387 tokens (40% context) · fast turnaround · $0.00 (Free)
- **Observations:**
  - DeepSeek stayed strictly inside the UI and Tailwind config files (`tailwind.config.js`, `index.css`, `AppLayout.tsx`, `DashboardPage.tsx`, `StatTile.tsx`, `DistributionBarChart.tsx`, `StatusBadge.tsx`).
  - Visually, its light-mode KPI cards actually looked cleaner and closer to Linear—white backgrounds with subtle borders and colored icon boxes. It also added helpful `1 total` badges on the chart headers and counts inside the legend pills (`Open 1`).
  - However, it missed two requirements from the prompt: the left sidebar stayed dark navy even when Light mode was selected, and the priority chart bars stayed in shades of indigo/purple instead of distinct colors.
  - Most importantly, it did not touch any of the existing unit test files, which means changing the theme colors could break existing theme-token assertions in CI.

---

## Evidence Screenshots

### 1. Mid-Session Model Switch in OpenCode (`/models`)
![OpenCode Command Menu](./assets/Screenshot%202026-12-01%20131411.png)
![Model Picker Selection](./assets/Screenshot%202026-12-01%20131551.png)
![Active Model Switched to Claude Opus 5.5](./assets/Screenshot%202026-12-01%20131602.png)

### 2. Baseline Dashboard (Before Refactor)
![Baseline Dashboard](./assets/Screenshot%202026-12-01%20155102.png)

### 3. Run 1 — Claude Opus 5.5 (`Anthropic`)
![Claude Opus 5.5 Prompt Execution](./assets/Screenshot%202026-12-01%20161251.png)
![Claude Opus 5.5 Summary Output](./assets/Screenshot%202026-12-01%20161311.png)
![Claude Opus 5.5 Dashboard Result](./assets/Screenshot%202026-12-01%20161231.png)

### 4. Run 2 — DeepSeek V4.1 Flash Free (`OpenCode`)
![DeepSeek Summary Output](./assets/Screenshot%202026-12-01%20163116.png)
![DeepSeek Dashboard Result](./assets/Screenshot%202026-12-01%20163032.png)

---

## Routing Recommendation

### Quality vs. Cost & Speed
For a multi-file UI refactor inside a repo that already has unit tests, **Claude Opus 5.5** clearly did the safer, more complete engineering job. It caught existing test dependencies on theme tokens, fixed color contrast on the charts, and wired the theme toggle across the whole layout shell. That said, it took over 6.5 minutes and cost $2.28 for a single pass. **DeepSeek V4.1 Flash Free** got about 85% of the visual polish done in a fraction of the time for $0.00, but it cut corners on test updates and missed finer theme/chart details.

### Context Handling & Failure Modes
- **Context Handling:** Opus used 11% of its context window to map out downstream test files and shared components (`StatusBadge` received a `variant="pill"` prop so the `/bugs` table wouldn't unexpectedly change). DeepSeek used 40% of its window and focused only on direct presentation files.
- **Failure / Friction Points:**
  - *DeepSeek V4.1 Flash Free* skipped updating unit tests after modifying theme values and left the sidebar un-themed in light mode.
  - *Claude Opus 5.5* has too much latency and token cost for quick visual iteration when you are still experimenting with spacing or card colors.

### When to Route to Which Model
- **Use Claude Opus 5.5** when modifying shared design tokens or refactoring UI components in a tested codebase where breaking existing assertions, accessibility contrast, or cross-page styles is a risk.
- **Use DeepSeek V4.1 Flash Free** during early UI prototyping, layout exploration, or quick CSS tweaks where speed and zero token cost matter more than test-suite maintenance—then switch mid-session via `/models` to a stronger reasoning model before committing final production code.
