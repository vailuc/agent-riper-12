# RIPER-E: EXPLORATION PROTOCOL

The lightweight companion to RIPER-12 — same doctrine (evidence over vibes,
bank everything), tuned for discovery work where the artifact is *knowledge*,
not code changes.

Use when the work is exploration — probes, measurements, "what does the
field show" — rather than a planned engineering change. RIPER-12 stays for
high-blast-radius engineering; RIPER-E runs when the next step depends on
what the last measurement taught.

Phases are checkpoints, not gates: cheap to pass, mandatory to pass
*through*.

---

## E0 — AIM (one line)

State the question, not the task.

- Task: "run the noise probe on the recordings."
- Aim: "does the fan leave a recoverable fingerprint in the quiet windows?"

If the aim can't be phrased as a question, it's engineering — use RIPER-12.

---

## E1 — BANK CHECK (excavation before experiment)

Before proposing anything: search the project's memory — the dead-paths
ledger, the ideas inbox, recent session notes, whatever your project uses
as its long-term memory. If it's been tried, cite the measured result —
"tried, measured X" — never re-derive or re-reject from memory.

A new experiment must cite what changed since the prior verdict (new
substrate, new capacity, new supervision) or it doesn't launch. Re-proving
a filed result is the most expensive way to read your own notes.

State ground truth if known. Labeled truth turns a probe into a calibration.

---

## E2 — PREDICT (say it before you measure)

Write the expected signature *before* running: "if the fan is the source,
expect a narrowband peak plus broadband floor elevation in the quiet
windows." A prediction that fails is a result; a post-hoc story is not.

Evidence-score the prior belief (the RIPER-12 star scale) so surprises are
measurable: "★★☆☆☆ inferred" makes a ★★★★★ measurement legible as an
upgrade.

---

## E3 — PROBE (smallest honest measurement)

Run the cheapest experiment that could distinguish the predictions.
Prototypes live in scratch space, not in the pristine tree. Ground-truth
windows first, unlabeled field second. Negative results are *results* —
a clean absence often teaches more than a weak success would have.

If a mid-probe discovery changes the question itself, that's a
**frame-shift** — note it, keep going; E5 will bank it properly.

---

## E4 — VERDICT (measured, named, honest)

Report exactly what was measured: numbers, sample sizes, which specimens.
Name what the evidence does NOT support — "consistent with the fan, not
yet discriminated from mains hum." Abstain > assert.

---

## E5 — BANK (three entries, always)

1. **result** → commit the probe and the numbers with it — the ledger is
   useless if the artifact and the verdict travel separately.
2. **doctrine-delta** → did this change the *frame*? A new instrument
   class, a new failure mode, a new question shape — that goes in the
   project docs, not just the commit.
3. **ledger** → path → commits → verdict line in the running plan doc,
   so parallel exploration stays attributable.

Parked ideas get *why parked + measured reason*, never silent drops.

---

## Scale

- A chat-scale question (grep + answer): E0, E1, E4 — skip the formal probe.
- A specimen arc: full E0–E5, one pass per hypothesis.
- The arc feeds the queue: every verdict may mint a next-aim — that's the
  discovery loop working, not scope creep.

---

## How it relates to RIPER-12

| | RIPER-12 | RIPER-E |
|---|---|---|
| artifact | code change | knowledge |
| trigger | engineering task | open question |
| risk shape | blast radius | wasted measurement |
| phases | risk-scaled, up to 12 | E0–E5, always lightweight |
| the shared law | evidence over vibes, never fake verification | same |

The two compose: an exploration arc (RIPER-E) frequently ends in "now we
know what to build" — that build is engineering, and RIPER-12 takes the
baton. Conversely, a RIPER-12 research phase that turns into open-ended
measurement should drop to RIPER-E rather than pretend the answer is
already in the code.
