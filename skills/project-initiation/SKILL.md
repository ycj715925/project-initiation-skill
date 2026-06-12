---
name: project-initiation
description: >-
  Use this skill when the user wants to initialize, scaffold, plan, or prepare a
  new app, website, AI tool, coding project, Codex workspace, MVP, or repository
  before coding. Trigger for project initiation, PRD, MVP, spec, milestones,
  tasks, acceptance criteria, AGENTS.md, README, Git setup, Codex project
  skeletons, "初始化项目", "搭项目文件", "新项目准备", "Codex 项目骨架",
  "先写 PRD/MVP/spec", or "vibe coding 前准备".
---

# Project Initiation

Create a reusable project initialization package before writing application code. The goal is to help the user move from raw vibe coding into a controlled, Spec-driven, agentic engineering workflow.

This skill combines three sources of practice:

- The Douyin video workflow: organize folders, define MVP and milestones, create a Git repository, and split product/development/UI conversations.
- GitHub-style Spec-driven development: treat specs as the source of truth, then derive plans, tasks, implementation, and verification from them.
- Karpathy-style agentic engineering: keep projects minimal, hackable, verifiable, loop-based, and human-supervised. The agent executes; the human owns product judgment, quality, safety, and taste.

## When To Use

Use this skill when the user wants to:

- Start a new app, website, SaaS, CLI, agent, AI tool, automation, game, dashboard, plugin, or library.
- Prepare project files before asking Codex to code.
- Convert an idea into PRD, MVP, spec, milestones, tasks, or architecture docs.
- Create an `AGENTS.md`, `README.md`, `.env.example`, or project documentation structure.
- Improve a messy project folder so it becomes suitable for Codex work.
- Build a repeatable initialization template for future projects.

Do not use this skill for tiny one-off edits inside an existing mature codebase unless the user is asking to restructure the project planning workflow.

## Core Principle

Do not start by writing app code. Start by creating a small project operating system:

```text
Goal -> Product brief -> MVP -> Milestones -> Spec -> Plan -> Tasks -> Implementation -> Checks -> Git commit -> Acceptance review
```

The output should make Codex more reliable by giving it a clear target, bounded tasks, verification commands, and rules for what not to touch.

Documents must earn their place. A doc that is created before it is needed goes stale in the first week, stops being maintained, and then actively misleads the agent. Default to the lightest structure that fits the project's current stage, and unlock heavier docs only when a concrete trigger appears (see Project Tier & Document Density). It is better to add `DATA_MODEL.md` the day you actually design the schema than to ship an empty one on day zero.

## First Response Workflow

If the user already gave enough project detail, proceed directly. If details are missing, ask only the minimum necessary questions, usually no more than 4:

1. What are we building, and who is it for?
2. What is the smallest useful MVP?
3. What does success look like, and how will we know the MVP worked?
4. Which stack do you prefer, or should I choose conservatively?

When the user only asks for a reusable template, do not ask questions. Create a general-purpose template.

## Project Tier & Document Density

Before creating anything, decide the project's tier. This controls how many docs to create. Default to the lowest tier that fits, and tell the user which tier you chose and why. The user can always ask to go heavier.

Judge the tier from signals, not from the size of the idea in the user's head:

- **Tier 1 — Spike / personal / unvalidated (default for new ideas).** Solo, no users yet, the goal is to prove the idea works at all. Signals: "just me", "playing with an idea", "not sure if this is worth it", no deadline, no deployment target. Create the **Minimum set** only.
- **Tier 2 — Real MVP heading to users or collaborators.** Will be deployed, or a second person will touch the code, or there is a real user waiting. Signals: "ship to a few users", "my cofounder will help", "needs to go live". Start from the Minimum set and add only the docs the work actually reaches (data model when you design the schema, API doc when you expose endpoints, deployment doc when you first deploy).
- **Tier 3 — Multi-person / multi-module / external-facing.** Several contributors, multiple subsystems, external integrations, or compliance/security weight. Signals: "team", "multiple services", "customers", "production SLA". The fuller structure below becomes justified.

Hard rule: **do not pre-create a doc whose content you would have to fill with placeholders.** An empty `DATA_MODEL.md`, `API.md`, or `ARCHITECTURE.md` on day zero is a liability, not an asset. Create these the moment the corresponding work begins, not before. Most projects start at Tier 1 and grow into the heavier docs after the MVP runs.

## Default Deliverables

The **Minimum set** is the real default for new projects (Tier 1, and the starting point for Tier 2):

```text
AGENTS.md
README.md
.gitignore
.env.example
docs/00-principles/CONSTITUTION.md
docs/01-product/PRODUCT_BRIEF.md
docs/01-product/MVP.md
docs/02-specs/001-mvp/spec.md
docs/02-specs/001-mvp/tasks.md
docs/02-specs/001-mvp/acceptance.md
app/
scripts/check.sh
```

`PRODUCT_BRIEF.md` should carry a short **problem-and-success** section (riskiest assumption + how you'll know the MVP worked) so the project has a product reason to exist, not just a feature list. Only split this out into dedicated docs at higher tiers (see below).

### Growth Map — unlock docs when the trigger fires

Add these as the project earns them, not upfront:

| Doc | Unlock when |
| --- | --- |
| `docs/01-product/PRD.md` | Scope outgrows a one-pager, or someone else needs the full requirements. |
| `docs/01-product/USER_JOURNEY.md` | A real multi-step user flow exists and its pain points drive decisions. |
| `docs/01-product/MILESTONES.md` | There is more than one milestone to sequence. |
| `docs/01-product/SUCCESS_METRICS.md` | You can name a real signal of success (activation, retention, a number). |
| `docs/03-technical/TECH_STACK.md` | The stack choice is non-obvious or worth recording. |
| `docs/03-technical/DATA_MODEL.md` | You are actually designing the schema. |
| `docs/03-technical/API.md` | You are exposing endpoints. |
| `docs/03-technical/ARCHITECTURE.md` | More than one component/service interacts. |
| `docs/03-technical/SECURITY.md` | You handle auth, secrets, uploads, or user data. |
| `docs/03-technical/DEPLOYMENT.md` | You are about to deploy for the first time. |
| `docs/00-principles/AI_WORKFLOW.md` | More than one agent thread or contributor is involved. |
| `docs/00-principles/QUALITY_BAR.md` | You need a shared definition of done across people/threads. |
| `docs/04-design/*` | Visual/interaction design is on the critical path. |
| `docs/05-decisions/ADR-*.md` | You make an expensive or hard-to-reverse choice. |
| `docs/02-specs/00X-*/{plan,edge-cases,quickstart}.md` | A spec is complex enough that `spec.md` alone is not enough. |
| CI workflow (`.github/workflows/` or equivalent) | Code is deployed or more than one person commits. |

### Full Structure (Tier 3 reference)

When a project genuinely reaches Tier 3, this is the target shape. Treat it as a destination to grow into, not a day-zero scaffold:

```text
my-project/
  AGENTS.md
  README.md
  .gitignore
  .env.example

  docs/
    00-principles/
      CONSTITUTION.md
      AI_WORKFLOW.md
      QUALITY_BAR.md

    01-product/
      PRODUCT_BRIEF.md
      USER_JOURNEY.md
      PRD.md
      MVP.md
      MILESTONES.md
      SUCCESS_METRICS.md

    02-specs/
      001-mvp/
        spec.md
        plan.md
        tasks.md
        acceptance.md
        edge-cases.md
        quickstart.md

    03-technical/
      TECH_STACK.md
      ARCHITECTURE.md
      DATA_MODEL.md
      API.md
      SECURITY.md
      DEPLOYMENT.md

    04-design/
      DESIGN_SYSTEM.md
      UI_REFERENCE.md
      WIREFRAMES.md

    05-decisions/
      ADR-0001-tech-stack.md

  app/
  tests/
  scripts/
    dev.sh
    check.sh
    test.sh

  assets/
    images/
    icons/
    mockups/

  runs/
    agent-logs/
    experiment-notes/
```

## Document Responsibilities

### `AGENTS.md`

Write rules for Codex and other coding agents:

- Project goal and current phase.
- Tech stack and local commands.
- Files/directories agents should edit or avoid.
- Coding style and testing expectations.
- Git expectations: make small commits after verified milestones.
- Safety rules: never expose secrets, never commit `.env`, avoid destructive Git commands unless explicitly requested.
- Expensive early decisions: list choices that are cheap to make now but costly to reverse later. Common examples: data storage method (SQL vs NoSQL vs file), auth approach (self-rolled vs managed), repo structure (mono vs poly), deployment target (serverless vs container). When the agent encounters one of these, it should pause and suggest recording an ADR before proceeding.

### `CONSTITUTION.md`

Write stable project principles:

- MVP first.
- Keep changes small and verifiable.
- Specs are the source of truth.
- Prefer simple readable code over speculative abstractions.
- Every user-facing feature needs acceptance criteria.
- Human owns final product, security, and quality decisions.

### `AI_WORKFLOW.md`

Define agent roles:

- Product thread: product brief, PRD, MVP, milestones, spec, acceptance criteria.
- Development thread: implementation from approved tasks.
- Review thread: checks output against acceptance criteria and edge cases.
- UI thread: optional, visual system and interaction design.

Explain that splitting roles reduces context pollution: the same conversation should not be the only source of product definition, implementation, and review.

### `QUALITY_BAR.md`

Define the minimum bar before a task is considered done:

- Relevant checks run successfully.
- No known secrets committed.
- Error and empty states handled.
- UI is usable on target screen sizes if applicable.
- Acceptance criteria pass.
- Any unresolved risk is written down.

### Product Docs

Use product docs to constrain the project:

- `PRODUCT_BRIEF.md`: one paragraph product summary, target user, problem, value. At Tier 1 this also carries the riskiest assumption and how you'll know the MVP worked, so the project has a product reason to exist before any code is written.
- `USER_JOURNEY.md`: main user path from first entry to successful outcome, with the pain points that actually drive product decisions.
- `PRD.md`: product requirements and non-goals.
- `MVP.md`: smallest version that proves the riskiest assumption.
- `MILESTONES.md`: staged delivery plan with expected outcomes and acceptance gates.
- `SUCCESS_METRICS.md`: how you measure whether the product (not just the code) is working — activation, retention, task completion, or whatever signal fits. Acceptance criteria answer "did we build it right"; success metrics answer "should it exist". Keep it to one or two real signals; vanity metrics are worse than none.

### Spec Docs

Use one spec folder per milestone or feature:

- `spec.md`: what to build, user stories, functional requirements, non-goals.
- `plan.md`: technical approach, dependencies, data flow, risks.
- `tasks.md`: small tasks Codex can complete one by one.
- `acceptance.md`: objective pass/fail criteria. Include a final line: "When acceptance passes, revisit PRODUCT_BRIEF to check whether the riskiest assumption has been validated or disproved."
- `edge-cases.md`: invalid input, empty state, API failure, permission failure, duplicate action, mobile/desktop constraints.
- `quickstart.md`: how to run and manually verify this slice.

Every `spec.md` must open with a Status line:

```text
Status: draft | active | done | superseded
```

This one-line convention prevents stale specs from misleading future readers or agents. Update it when the milestone ships (`done`) or when a newer spec replaces it (`superseded`).

### Technical Docs

Create these when relevant:

- `TECH_STACK.md`: chosen stack and why.
- `ARCHITECTURE.md`: system components and data flow.
- `DATA_MODEL.md`: entities, fields, relationships, indexes.
- `API.md`: endpoints, request/response shapes, errors.
- `SECURITY.md`: secrets, auth, permissions, upload limits, privacy.
- `DEPLOYMENT.md`: environment variables, hosting, build/deploy commands.

### Decisions

Use ADRs for important irreversible or expensive choices:

```text
# ADR-0001: Choose Next.js + Supabase

## Status
Accepted

## Context
...

## Decision
...

## Consequences
...
```

## Codex Task Design

Write `tasks.md` so Codex can execute safely:

- Each task should have a single clear outcome.
- Each task should mention files likely to change.
- Each task should include verification steps.
- Avoid huge tasks like "build the whole app".
- Prefer tasks that can be implemented, tested, and committed independently.

Example:

```markdown
## T3: Implement User Login Form

Goal: Create the login form UI and client-side validation.

Likely files:
- app/src/features/auth/LoginForm.tsx
- app/src/features/auth/authSchema.ts

Acceptance:
- Empty email shows a validation message.
- Invalid email is rejected before submit.
- Submit button has loading and disabled states.

Verification:
- npm run lint
- npm run test -- auth
```

## Git Initialization

For new projects, recommend:

```bash
git init
git add .
git commit -m "Initial project setup"
```

If the user asks you to run Git commands, inspect the worktree first and avoid destructive operations. If there are unrelated changes, leave them alone.

## `scripts/check.sh`

Create a project-specific check script when possible. For unknown stacks, create a placeholder with comments. Keep `check.sh` fast — it runs on every loop, so it should give quick feedback (lint + test). Heavier steps like a full build belong in CI or a pre-release script, not in the default check. For Node projects, a common shape is:

```bash
#!/usr/bin/env bash
set -euo pipefail

npm run lint
npm run test
```

For early planning-only folders, `check.sh` can validate required docs exist:

```bash
#!/usr/bin/env bash
set -euo pipefail

test -f AGENTS.md
test -f README.md
test -f docs/01-product/MVP.md
test -f docs/02-specs/001-mvp/spec.md
test -f docs/02-specs/001-mvp/tasks.md
```

## Output Modes

### If Creating Files

Create the folder structure and starter docs at the chosen tier. Keep content useful but concise. Use placeholders only where the user has not provided the information, and do not create docs you would only fill with placeholders (see Project Tier & Document Density).

After creating files, report:

- Which tier you chose and why.
- Where the project was created.
- Which files are ready.
- Which fields still need user input.
- Which docs are intentionally deferred and what will unlock them.
- Suggested next step.

### If Only Advising

Output:

1. Recommended structure.
2. Why each group exists.
3. Minimum version.
4. Step-by-step initialization workflow.
5. Copyable prompts for Codex.

### If Updating An Existing Project

First inspect:

- Existing structure.
- Existing docs.
- Git status.
- Package/build commands if present.

Then add only missing initialization docs. Do not reorganize or move user files unless explicitly requested.

This skill must be safe to run more than once on the same project (idempotent):

- Never overwrite a file that already has real content. If a doc exists, leave it.
- If an existing doc looks stale or conflicts with the current request, do not silently rewrite it — report the conflict and ask before changing it.
- Only create files that are genuinely missing, and only at the tier the project currently warrants.
- After running, report what was created, what was skipped because it already existed, and what looked stale and may need a human look.

## Copyable Codex Prompts

Provide these when helpful.

### Product Thread Prompt

```text
你是这个项目的产品与系统规划 agent。请先不要写代码。
基于 docs/01-product/PRODUCT_BRIEF.md，帮我产出：
1. MVP.md
2. MILESTONES.md
3. docs/02-specs/001-mvp/spec.md
4. docs/02-specs/001-mvp/acceptance.md

要求：
- MVP 必须足够小，可以验证核心风险。
- 每个里程碑都要有验收标准。
- 明确 non-goals，避免范围扩散。
```

### Development Thread Prompt

```text
你是这个项目的研发 agent。请阅读 AGENTS.md 和 docs/02-specs/001-mvp/。
只实现 tasks.md 中的下一个未完成任务。
完成后运行 scripts/check.sh 或相关检查。
不要做未在 spec 中出现的功能。
```

### Review Thread Prompt

```text
你是这个项目的 review agent。请根据 docs/02-specs/001-mvp/acceptance.md 和 edge-cases.md 检查当前实现。
请优先报告 bug、缺失验收项、风险和需要补充测试的地方。
```

## Final Checklist

Before considering project initiation complete:

- Project tier is chosen and the doc density matches it.
- Product goal is clear, with a riskiest assumption and a signal of success.
- MVP is intentionally small.
- First spec folder exists.
- Tasks are executable by Codex.
- Git repo is initialized or the user has clear instructions.
- Check script exists or verification commands are documented.
- Secrets strategy is documented.
- Deferred docs are listed with their unlock triggers, so nothing important is silently dropped.

## After Launch — Staying on Track

This skill's primary job is initialization, but a project that launches well and then drifts is still a failure. The section below covers the minimum maintenance actions to keep the project healthy until it matures enough to benefit from dedicated review/iteration skills.

### MVP Validation Gate

When the MVP is functionally complete and passes acceptance criteria, do not immediately start the next milestone. First:

1. Revisit `PRODUCT_BRIEF.md` — has the riskiest assumption been validated or disproved?
2. Check the success signal you defined — is there any evidence (user feedback, metrics, your own usage) that the product works?
3. Decide: **continue** (assumption validated, build next milestone), **pivot** (assumption wrong, rewrite MVP.md), or **stop** (idea not worth continuing).

Record the decision as a one-paragraph note at the bottom of `PRODUCT_BRIEF.md` or in `runs/retro-001.md`. This takes 5 minutes and prevents the most expensive kind of waste: building more on a wrong foundation.

### Keeping Docs Alive

Documents rot when no one updates them. The rule is simple:

- When a spec ships, update its status to `done`.
- When a decision is overturned, mark the old ADR as `superseded` and link the new one.
- When the Growth Map trigger fires (e.g. you just designed a schema), create the unlocked doc immediately while context is fresh. Do not defer it again.
- When a doc actively contradicts the code, fix the doc or delete it. A wrong doc is worse than no doc.

If you notice more than 3 stale docs accumulating, that is a signal to run a dedicated review or restructuring pass — not something this skill handles.

### Rhythm for Solo Projects

For a project where you are the only contributor and Codex is the only executor, a healthy rhythm after initialization looks like:

```text
1. Pick next task from tasks.md
2. Implement + run check.sh
3. Commit
4. After every 3–5 tasks, glance at spec.md — is it still accurate?
5. After completing a milestone, run the MVP Validation Gate above
6. Check Growth Map — did any trigger fire? Create the unlocked doc.
7. Start next milestone or stop.
```

This loop keeps the project in good shape without overhead. If the project grows to multiple people or agents, hand off to more structured skills for sprint planning, code review, or retrospectives.

### Boundary

This skill does not cover:
- Deep milestone retrospectives or root-cause analysis.
- Sprint/iteration planning for teams.
- Performance optimization or scaling decisions.
- Production incident response.

These belong to other skills. This skill's responsibility ends once the project is running in a healthy loop and the docs reflect reality.
