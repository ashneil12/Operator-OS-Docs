# Development Lifecycle V1

> Status: Draft v1 — 2026-04-25
> Owner: Aurelius (process), Marcus (execution), Boethius (review), Ash (direction + merge)

## Purpose

Define the standard pipeline that every code or content change follows inside the HermesOS software factory.

This lifecycle is opinionated. It exists to keep Ash out of low-level implementation decisions and in the role of direction, design, feel, and customer experience.

---

## Roles

| Role | Agent | Responsibility |
|------|-------|----------------|
| Director | **Ash** | Vision, direction, design feel, CX, final merge approval |
| Organizer | **Aurelius** | Intake, triage, task-contract authorship, summaries to Ash |
| Builder | **Marcus** | Branches, code changes, commits, PRs |
| Reviewer | **Boethius** | Spec compliance, code/visual review, risk gating |

---

## Lifecycle stages

Every change, no matter the size, moves through these stages:

```
1. Intake
2. Triage and contract
3. Build
4. Preview (if visible)
5. Review
6. Ash decision
7. Merge
8. Ship log
9. Feedback
```

### 1. Intake

Sources include:

- Ash messages in Discord (Aurelius intake channel)
- PostHog daily intake
- GitHub issues
- Cron-driven prompts

All inputs are normalized into a draft task.

### 2. Triage and contract

Aurelius:

- Decides if the input is real work or noise.
- Picks the target repo and agent.
- Splits oversized requests into bite-sized tasks.
- Writes a Task Contract V1 (see `schemas/task-contract-v1.json`).
- Saves the contract under the project task queue.

Acceptance criteria are written in plain English so Ash can verify them later.

### 3. Build

Marcus:

- Pulls the target repo.
- Creates a branch named after the task.
- Makes the change.
- Runs basic verification (lint, typecheck, tests where they exist).
- Commits with a Conventional Commit message.
- Pushes the branch.
- Opens a PR using the standard PR body template.

### 4. Preview

If the repo is connected to Vercel and the change can be visible:

- Vercel automatically posts a preview deployment on the PR.
- Aurelius captures the preview URL from the PR and stores it in the task contract under `links.vercel_preview`.
- The task is not considered ready for Ash until a preview URL exists or the change is explicitly non-visual.

### 5. Review

Boethius:

- Verifies the PR meets the task contract acceptance criteria.
- Checks for obvious bugs, scope creep, and security concerns.
- For visible changes, opens the Vercel preview and inspects:
  - Page loads.
  - No layout breakage.
  - Mobile and desktop both render.
  - Vibe matches the requested direction.
- Posts a structured review on the PR with verdict:
  - `APPROVED`
  - `REQUEST_CHANGES`
  - `BLOCKED`

If `REQUEST_CHANGES`, Marcus iterates and the PR is re-reviewed.

### 6. Ash decision

Aurelius sends Ash a plain-English review summary using `templates/ash-review-summary.md`.

Ash gets:

- What changed (in human terms).
- The Vercel preview link.
- Aurelius's read on direction and feel.
- A short A/B/C decision menu.

Ash answers in vibes:

- Ship it.
- Warmer.
- More premium.
- More founder-led.
- Kill it.

Aurelius translates the answer back into either:

- a merge approval, or
- a follow-up task contract.

### 7. Merge

Ash merges manually for now.

Auto-merge will be considered later for low-risk classes of changes (docs, config bumps).

### 8. Ship log

After merge, the system records to Discord `#ship-log` and the task store:

- Task ID
- Repo
- PR URL
- Vercel production URL (if any)
- Merge time
- Agents involved
- Outcome

### 9. Feedback

If the task failed, the system records why under one of:

- bad task spec
- missing access
- test failure
- unclear acceptance criteria
- agent overbuilt
- visual mismatch
- other

This feedback feeds future task triage.

---

## What Ash sees

Ash should not normally see:

- Branch names
- Schemas
- Commands
- Config files

Ash should see:

- A short plain-English summary.
- A working preview link.
- A vibes-level decision menu.

---

## What Ash decides

Ash decides:

- Is this work even worth doing?
- Does the result feel right?
- Does it match the customer experience we want?
- Is it ready to ship?

Implementation choices like file paths, frameworks, or data shapes are owned by Aurelius and Marcus and are not surfaced unless they materially affect product direction.

---

## Versioning

Lifecycle changes go through this same process. Updates to this file land via PR, reviewed by Boethius, summarized to Ash, then merged.
