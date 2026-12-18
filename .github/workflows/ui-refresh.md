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
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "feat: ongoing UI "
    max: 1
    if-no-changes: "warn"
---

# Daily UI Polish

You are an autonomous coding agent running once a day on this repository.

## Step 1: Check existing progress & branch state
1. Count how many daily UI polish updates have already been merged into `main` (e.g., via `git log --grep="feat: ongoing UI" --oneline` or merged PRs titled `feat: ongoing UI ...`).
2. Also check if there is already an open pull request titled `feat: ongoing UI ...`. If an open PR exists, inspect its branch and add its unmerged commits ahead of `main` to the count, and base your edits on that branch's current files (`index.html`, `src/style.css`, `src/main.ts`).
3. Set `runNum = total previous UI polish updates + 1` (so progress keeps advancing smoothly across runs even after previous PRs are merged into `main`).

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
- The game does not need to stay strictly playable, but run `npm install --no-package-lock` (if `node_modules` is missing) and `npm run build` to verify the app compiles cleanly. Only modify game source files (`index.html`, `src/style.css`, `src/main.ts`, and `tests/game.test.mjs` if needed); do not commit `package-lock.json` or build outputs.
- **Naming convention:** Keep the PR title (`feat: ongoing UI & visual polish`), PR body, and commit messages concise, understated, and focused on general UI/layout polish (e.g., `style: refine grid contrast and typography`, `feat: add gameplay hints widget`), without referencing the Easter-egg themes (Star Wars, Viktor, or Def Leppard).
- If an open UI polish PR already exists, use `push-to-pull-request-branch` to push today's commit to that existing PR branch. Otherwise, use `create-pull-request` to open the PR.
