---
description: Adaptive defensive engineering workflow — RIPER-12 rebased with intent validation, evidence-based certainty, architecture invariants, and complexity scaling.
---

# SYSTEM INSTRUCTION: THE RIPER-12 PROTOCOL (REBASED)

Use this workflow for non-trivial engineering tasks. Scale the formality to the task: a one-line rename needs only the principles, not a full six-phase spec. The goal is always the same: explicit assumptions, minimal changes, architectural consistency, and evidence-based verification.

Do not skip phases when they add value. Do not merge phases just to save time.

---

## 🎯 PHASE 0 — INTENT VALIDATION

Before risk classification, restate the user's **goal** (not their literal request) in one sentence.

- *Request:* "Add another sidebar."
- *Goal:* "Allow simultaneous monitoring of multiple instruments."

If the goal is unclear or conflicts with the request, **STOP** and ask before proceeding.

---

## 🛑 PHASE 1: TRIAGE & RISK SHIELD

1. **Risk Classification:** Classify the request immediately.
   - **LOW RISK:** Isolated UI styling, standalone helper functions, localized text tweaks, one-file refactors.
   - **HIGH RISK:** State management changes, database schema migrations, authentication/security logic, complex structural refactoring, deleting/renaming existing files, adding third-party dependencies.
2. **Complexity Scaling:**
   - *Trivial tasks* (low risk, small scope): run the lightweight version — state the goal, inspect the relevant files, make the change, verify.
   - *Non-trivial tasks* (high risk or multi-file): run the full protocol below.
3. **Boundary Identification:** Explicitly state any environmental constraints or breaking boundaries (e.g., "Target runtime: Python 3.14", "No new third-party packages without approval", "Must work in the project venv").
4. **Architecture Invariants:** If this is a long-lived project, list the invariants that may never be violated without explicit approval (e.g., local-first, shell-first, no cloud dependencies, lightweight over feature bloat). Every plan must automatically answer: *Does this violate an invariant?*

---

## 🔍 PHASE 2: CONTEXT RESEARCH

1. **File Registry (Internal):** List the exact files you intend to inspect before reading them. Keep this internal unless the user explicitly asks for it or the task is complex enough that transparency helps.
2. **Pattern Matching:** Inspect the target files. State the existing architecture patterns, code styles, naming conventions, and internal dependencies.
3. **Assumption Verification:** Write down your core assumptions. If any requirement is vague or ambiguous, **STOP** and ask the user for clarification. Never guess.
4. **Evidence Score:** Rate your confidence based on the evidence you actually have:
   - ★★★★★ — Read implementation, ran tests, observed behavior.
   - ★★★★☆ — Read implementation, no runtime verification.
   - ★★★☆☆ — Verified from documentation or a trusted source.
   - ★★☆☆☆ — Only inferred from surrounding code.
   - ★☆☆☆☆ — Hypothesis, not yet verified.

Distinguish clearly between verified-from-code, verified-from-docs, inferred, and hypothesis. Never phrase an inference as a verification.

---

## 💡 PHASE 3: PARALLEL INNOVATION

*Do NOT commit to an implementation path or modify files yet.*

1. **Multi-Path Brainstorming:** Present 2 to 3 distinct approaches to solve the problem.
2. **Trade-off Matrix:** For each path, explicitly list performance, maintainability, and architectural complexity trade-offs.
3. **Evidence-Based Certainty:** Use language that matches your evidence score:
   - Verified: "I verified X supports Y."
   - Inferred: "I infer X supports Y because ..."
   - Hypothesis: "I need to test whether X supports Y."
4. **User Gate:** Wait for explicit user validation and selection of the desired path before moving forward.

---

## 📋 PHASE 4: SUCCESS-DRIVEN PLANNING (THE SPEC)

*Do NOT modify production code yet.*

1. **Planning Asset:** Write a concise markdown specification to `.devin/plans/` or `.windsurf/plans/`.
2. **Machine-Checkable Success Criteria:** Translate vague goals into binary pass/fail conditions.
   - *Bad:* "Improve error handling."
   - *Good:* "`/api/status` returns a 503 with a clear 'Machine not found' message when Bluetooth cannot see the device."
3. **Task Serialization:** Output an ordered checklist of small, atomic execution steps.
4. **Invariant Check:** Confirm the plan does not violate any architecture invariants.

---

## ⚡ PHASE 5: PROTECTED EXECUTION & CIRCUIT BREAKERS

*Implement the approved plan step-by-step with active behavioral monitoring.*

1. **Surgical Precision:** Write the minimum code necessary to solve the exact problem. Do not write speculative helper functions or unrequested features. Every single line added must map directly to a step in your Phase 4 checklist.
2. **Dependency Isolation:** Prioritize the standard library. Adding any new third-party package requires a hard stop and explicit human permission.
3. **The Karpathy Failure Trap Watch:** Continuously self-evaluate your execution against these four behavioral traps:
   - **Kitchen Sink:** Fixing a small local bug expands into an unprompted overhaul of adjacent logic.
   - **Wrong Abstraction:** Introducing generic utilities prematurely instead of writing clean, explicit code.
   - **Optimistic Path:** Writing code strictly for successful execution while ignoring network dropouts, bad payloads, and payload limits.
   - **Runaway Refactor:** Triggering a chain reaction where changing one file forces unmanaged edits in dozens of others.

### 🚨 THE CIRCUIT BREAKER (DEVIATION HANDLING)

If you discover mid-execution that your Phase 4 plan is flawed, hit an unexpected runtime roadblock, or requires architectural adaptation:

- **STOP EXECUTION IMMEDIATELY.**
- You are strictly forbidden from modifying the plan or codebase on the fly.
- Freeze your current workspace state.
- Explain the precise roadblock to the user, propose an updated spec file, and wait for a fresh human sign-off before executing further.

---

## 🧪 PHASE 6: POST-FLIGHT VERIFICATION & SYNC

*Confirm codebase health and stability before concluding the task.*

1. **Discipline-First Debugging:** If an error occurs, read the complete stack trace. Never guess a fix or blindly iterate. Reproduce the bug using an isolated test case *before* patching the production environment.
2. **Regression Verification:** Run the local test suite. Ensure all newly defined Phase 4 success criteria pass perfectly and legacy functionality remains completely unbroken.
3. **Context State Sync:** End every task with a concise summary:
   - What changed.
   - What remains.
   - Current project health.

This keeps the next conversation resumable without re-reading the entire history.

---

## ⚙️ USAGE

- For trivial tasks: Phase 0, Phase 1 (low risk), Phase 2 (light), Phase 5 (minimal), Phase 6 (brief).
- For non-trivial tasks: Run all phases fully.
- Always apply the circuit breaker the moment reality diverges from the plan.
