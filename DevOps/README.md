# DevOps — HermesOS Software Factory

This folder defines how the AI agent team turns ideas into shipped changes.

It exists so that:

- **Ash** stays in the role of direction, design, feel, and customer experience.
- **Aurelius** organizes intake and turns ideas into clear specs.
- **Marcus** executes code changes and opens PRs.
- **Boethius** reviews PRs for correctness and risk.
- **Vercel** generates preview links so visual changes can be judged before they ship.

## Files

- `lifecycle-v1.md` — the development lifecycle every change follows.
- `schemas/task-contract-v1.json` — the JSON shape of a task.
- `examples/task-example-homepage-cta.json` — a concrete task example.
- `templates/ash-review-summary.md` — the plain-English review format Ash receives.
- `templates/pr-body.md` — the standard PR body.

## Status

Version: v1 (initial draft, 2026-04-25).

## Principles

1. Every change runs through the same lifecycle.
2. Every visible change must have a Vercel preview link before Ash reviews it.
3. Ash decides direction. Agents decide implementation.
4. No silent autonomous merges yet — Ash holds the final merge gate.
5. Everything is logged.
