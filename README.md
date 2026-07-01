# RIPER-12

An adaptive defensive engineering workflow for long-lived software projects.

This is my personal take on the RIPER concept, refined for use inside the **Devin-next IDE** and shaped by the failure modes I keep hitting on real projects: silent assumptions, scope creep, fake verification, and autonomous agents quietly drifting away from the plan.

It is inspired by the Karpathy / CLAUDE.md ecosystem, but it is **not** an official Karpathy document. Think of it as a maintainer-focused adaptation.

---

## Why this exists

Most rigid workflows work fine for one-off tasks, but they break down on long-lived projects where **preserving architecture matters as much as shipping the immediate fix**. RIPER-12 tries to solve that by making the workflow itself adaptive and defensive.

---

## The ideas I think are most useful

### 1. Adaptive complexity scaling

A one-line rename should not go through six formal phases. RIPER-12 scales down to a lightweight path for trivial tasks while still running the full protocol for risky or multi-file work.

### 2. Phase 0 — Intent Validation

Before risk classification, restate the user's **goal** (not their literal request) in one sentence.

- *Request:* "Add another sidebar."
- *Goal:* "Allow simultaneous monitoring of multiple instruments."

If the goal and the request diverge, stop and ask.

### 3. Architecture Invariants

For long-lived projects, define things that may never be violated without explicit approval — e.g., local-first, shell-first, no cloud dependencies, lightweight over feature bloat. Every plan must answer: *does this violate an invariant?*

### 4. Evidence Score

Rate confidence honestly:

| Score | Meaning |
|-------|---------|
| ★★★★★ | Read implementation, ran tests, observed behavior |
| ★★★★☆ | Read implementation, no runtime verification |
| ★★★☆☆ | Verified from documentation or a trusted source |
| ★★☆☆☆ | Only inferred from surrounding code |
| ★☆☆☆☆ | Hypothesis, not yet verified |

The rule is simple: **distinguish verified-from-code, verified-from-docs, inferred, and hypothesis.** Never phrase an inference as a verification.

### 5. Circuit Breaker

If reality diverges from the plan mid-execution, stop immediately. No improvisation, no quiet plan changes. Freeze, explain the roadblock, and wait for a fresh sign-off.

### 6. Dependency isolation

Prefer the standard library and what the project already has. Adding a new third-party package requires a hard stop and explicit permission.

---

## Files

- [`RIPER-12.md`](RIPER-12.md) — the full workflow text.

---

## Acknowledgments

This workflow is a personal adaptation by **Jacek Sobieski**.

It is inspired by the observations Andrej Karpathy shared around the CLAUDE.md / 10-rule ideas — the community distillation lives at [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) — and by the earlier RIPER-5 structured workflow — see [claude-code-riper-5](https://github.com/tony/claude-code-riper-5).

Note: these links are to community adaptations, not official Karpathy publications.

---

## License

MIT. See [`LICENSE`](LICENSE).

Copyright (c) 2026 Jacek Sobieski.
