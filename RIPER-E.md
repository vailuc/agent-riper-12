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

- Task: "run the noise probe on the captures."
- Aim: "does the fan leave a recoverable fingerprint in the supply rail's quiet windows?"

If the aim can't be phrased as a question, it's engineering — use RIPER-12.

---

## E1 — BANK CHECK (excavation before experiment)

Before proposing anything: search the project's memory files (see
**The memory files** below — the protocol expects them to exist). If it's
been tried, cite the measured result — "tried, measured X" — never
re-derive or re-reject from memory.

A new experiment must cite what changed since the prior verdict (new
substrate, new capacity, new supervision) or it doesn't launch. Re-proving
a filed result is the most expensive way to read your own notes.

State ground truth if known. Labeled truth turns a probe into a calibration.

---

## E2 — PREDICT (say it before you measure)

Write the expected signature *before* running: "if the fan is the source,
expect a narrowband peak plus broadband floor elevation on the rail in the
quiet windows." A prediction that fails is a result; a post-hoc story is not.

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
3. **ledger** → path → commits → verdict line in the memory files, so
   parallel exploration stays attributable.

Parked ideas get *why parked + measured reason*, never silent drops.

---

## The memory files

RIPER-E's excavation habit needs somewhere to excavate. The convention is
three plain markdown files at the project root — plain text, greppable,
diffable, yours. No database, no tooling dependency: the files ARE the
memory, and any agent (or human) that can read a repo can use them.

### `DEAD_PATHS.md` — the negative-results ledger

The most valuable file in the system. Every failed or killed experiment
gets an entry: what was tried, what was measured, why it died or was
parked. Entries are one to five lines, newest at the top:

```markdown
# Dead paths

## 2026-11 — predictive auto-range descent
Tried: pre-switching to a lower range when the trend slope predicted
one. Measured: 300 ms of clipped readings on exactly the transients
that mattered — the prediction lagged the edge it tried to predict.
Died because: the information needed is inside the transient it is
trying to anticipate. Do not retry without analog comparators.

## 2026-10 — sub-sample trigger alignment by linear interpolation
Tried: interpolating the trigger crossing between samples. Measured:
jitter dropped 4x on clean sines but rose 2x on noisy edges — the
interpolation hallucinated crossings inside the noise band. Parked
because: beating it needs hysteresis-aware interpolation, which is a
different experiment.

## 2026-09 — strided decimation for zoomed-out rendering
Tried: plain stride decimation of captures for fast redraw. Measured:
a 40 kHz square aliased into a wandering 3 kHz ghost at 1:200 zoom —
a waveform that does not exist. Died because: stride decimation lies;
peak-preserving buckets cost the same cycles and tell the truth.
```

An entry without numbers is a rumor. An entry with numbers is a result
your future self never has to pay for again.

### `IDEAS.md` — the parked-ideas inbox

Every hypothesis, half-formed lane, or "what if we" gets dropped here at
the time it arises — tagged by provenance (user insight / agent proposal /
measured offshoot), one to three lines each. Cheap to write, priceless to
grep. When an idea gets promoted to an experiment, it leaves the inbox and
the experiment's verdict lands in `DEAD_PATHS.md` (if it fails) or the
project docs (if it lives).

### `PROGRESS.md` (or your running plan doc) — the attribution ledger

One line per verdict: date, experiment, path to artifacts, commit hash,
verdict in a sentence. This is what makes parallel exploration legible a
month later — which numbers belong to which question.

---

## Teaching your agents to keep the files

The files only work if they are maintained *as the work happens*, and the
maintainer should be the agent, not your memory. The mechanism is standing
instructions — wherever your agent reads persistent project rules
(`AGENTS.md`, `.cursorrules`, `.windsurfrules`, CLAUDE.md, or your tool's
equivalent). A minimal working set:

```markdown
## Excavation-before-experiment

Before proposing or launching any experiment, grep DEAD_PATHS.md and
IDEAS.md for the experiment's keywords. Quote prior measured results
BEFORE proposing. A new experiment must cite what changed since the
prior verdict or it doesn't launch.

## Banking at the time it arises

- When an experiment fails or is parked: append the entry (with measured
  numbers) to DEAD_PATHS.md immediately — don't wait for session end.
- When an idea surfaces: drop it in IDEAS.md, tagged by provenance.
- When a verdict lands: one line in PROGRESS.md — date, path, hash, verdict.
```

Then the division of labor, and it is worth stating to the agent
explicitly:

- **The agent proposes, the files dispose.** If the agent is excited about
  an experiment the files already convicted, the files win. That is the
  entire point — agents are persuasive and memoryless, so the memory lives
  outside the agent.
- **Entries are written for grep.** Keywords in plain words, one idea per
  entry, no nesting deeper than two levels. The reader six months from now
  is a search query, not a narrative.
- **The human reviews, prunes, and corrects.** Agents will write optimistic
  entries; the measured numbers are the audit. An entry whose numbers you
  can't reproduce from the linked artifacts gets fixed or deleted.

Scale honestly: a weekend script needs none of this; a months-long project
will not survive without it. Adopt the files when you first catch yourself
re-deriving something you already knew — that moment is the adoption
signal, and it is always earlier than you think.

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
