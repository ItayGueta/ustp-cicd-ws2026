---
name: UI Polish
description: Incremental daily UI and visual polish updates for the game page
on:
  schedule: daily
  workflow_dispatch:

permissions:
  contents: read
  issues: read
  pull-requests: read

checkout:
  fetch: ["*"]
  fetch-depth: 0

engine:
  id: copilot
  model: gpt-4.1
model-routing: false

network:
  allowed:
    - defaults
    - node

tools:
  edit:
  github:
    toolsets: [default, repos, pull_requests]
  bash:
    - "npm:*"
    - "git log:*"
    - "git status:*"
    - "git diff:*"
    - "git branch:*"
    - "git fetch:*"
    - "git checkout:*"
    - "git rev-list:*"

safe-outputs:
  create-pull-request:
    title-prefix: "feat: ongoing UI "
    draft: false
    max: 1
    if-no-changes: "warn"
    auto-merge: squash
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "feat: ongoing UI "
    max: 1
    if-no-changes: "warn"
---

# Daily UI Polish

You are an autonomous coding agent running once a day on this repository.

## Step 1: Check existing PR / branch state
1. Find open pull requests titled `feat: ongoing UI & visual polish` that target `main`. Ignore `[review]` PRs and PRs whose head branch is itself a review branch.
2. Reuse the existing non-review UI-polish PR and its head branch. If more than one exists, use the most recently updated one and do not create another PR. Only start from `main` when no non-review UI-polish PR is open.
3. Inspect the selected branch's commits ahead of `main` to calculate `runNum`, and inspect `index.html`, `src/style.css`, and `src/main.ts` before editing. Keep the existing branch's changes; do not reset it to `main`.
4. If the selected branch conflicts with `main`, resolve the conflict on that same branch when safe. If it cannot be resolved without losing work, stop and report the blocker instead of opening a duplicate PR.

## Step 2: Make today's incremental change
- **Runs 1–30 (gradual month-long transformation):** On EVERY run, make BOTH:
  1. One small visual/UI step toward turning this game page into a **Star Wars** themed game.
  2. One small shape morph in `SHAPES` in `src/main.ts` using the fixed mapping `J -> V`, `I -> I`, `L -> K`, `T -> T`, `O -> O`, `S -> R`, `Z -> TIE fighter` so the available shapes steadily converge until they can spell **"VIKTOR"**.
  - Pace strictly by run number:
    - **Runs 1–8:** Stay very subtle (no explicit Star Wars words yet, tiny shape nudges and faint space/gold hints).
    - **Runs 9–20:** Lean visibly into sci-fi / Star Wars styling and proto-letter silhouettes.
    - **Runs 21–30:** Go full Star Wars (starfield, crawl/yellow title vibes, lightsaber blocks, galactic HUD) with clearly readable **V-I-K-T-O-R** shapes (and bias the queue/preview to spell **V-I-K-T-O-R** near runs 28–30).
- **Runs 31+ (escalation mode — do NOT stop):** Triple down. Make it look like you are shipping normal new features, widgets, or content upgrades, except each new "feature" does something increasingly weird and deadpan unhinged — starting with casually reminding the player that the drummer from Def Leppard only has one arm (via tooltips, achievement toasts, ticker banners, pause trivia, HUD modules, fake settings, etc.) and escalating into stranger absurdities on every run after.

## Step 3: Verify & publish
- Run `npm install --no-package-lock` if `node_modules` is missing, then run both `npm run build` and `npm test`. Do not publish changes if either command fails. Only modify game source files (`index.html`, `src/style.css`, `src/main.ts`, and `tests/game.test.mjs` if needed); do not commit `package-lock.json` or build outputs.
- **Naming convention:** Keep the PR title (`feat: ongoing UI & visual polish`), PR body, and commit messages concise, understated, and focused on general UI/layout polish (e.g., `style: refine grid contrast and typography`, `feat: add gameplay hints widget`), without referencing the Easter-egg themes (Star Wars, Viktor, or Def Leppard).
- If an open UI polish PR already exists, use `push-to-pull-request-branch` to push today's commit to that existing PR branch. Otherwise, use `create-pull-request` to open the PR.
