# Designing Evaluation Tasks That Stump Frontier Coding Agents

A case study in adversarial AI evaluation: what I learned building a hard,
containerized software-engineering benchmark task and watching a frontier model
solve it in three minutes — three times in a row.

> **On scope:** this repository is a write-up, not the task itself. The task was
> authored for a private benchmark program, and publishing its contents would
> leak evaluation material and contaminate the benchmark it feeds. Everything
> here describes methodology and findings; code snippets are generic
> illustrations written for this write-up.

---

## Context

The goal was to author a task for a benchmark that measures how well AI coding
agents handle genuinely difficult engineering work. A submission has three parts:

1. **A broken environment** — a self-contained Docker image the agent works in.
2. **A reference solution** — proof the task is actually solvable.
3. **A verifier** — an automated, deterministic pass/fail grader.

The acceptance bar is unusual: the task must be hard enough that a frontier model
**genuinely fails at least 3 out of 5 honest attempts**. A task the model solves
is rejected as too easy. A task that fails the model for the *wrong* reason —
an over-strict verifier, ambiguity, a timeout — is rejected as broken.

That two-sided constraint is the whole problem. It is easy to build something an
agent fails. It is hard to build something an agent fails *fairly*.

## The task I built

An ARM cross-compilation build repair problem:

- A CMake project targeting `arm-linux-gnueabihf`, cross-compiled and executed
  under QEMU user-mode emulation.
- A toolchain file with a float-ABI misconfiguration that breaks compilation.
- Several prebuilt vendored static libraries, only one of which was both
  ABI-compatible and behaviorally correct.
- A generated header wired into the build incorrectly, so it silently went stale.

The verifier built the artifact, ran it under QEMU, and checked its runtime
output against independently computed expected values.

## Verifier design: making the answer unfakeable

The hardest engineering problem was not making the task difficult — it was making
it **impossible to fake**. Each iteration of the verifier was defeated by a
different shortcut.

**Attempt 1 — check the output values.** Broken immediately: the expected values
were derivable from information the agent could read, so a program that simply
printed the right constants passed every check without doing any real work.

**Attempt 2 — fingerprint the compiled binary.** I compared the disassembled
bytes of a key function against a known-good reference. This failed in the
opposite direction: it rejected a *legitimate* solution that compiled the same
source with different-but-valid compiler flags, producing different machine code.
An over-strict verifier is as much a defect as a permissive one.

**Attempt 3 — grade over hidden inputs.** The approach that finally held:

- The graded computation uses a **proprietary algorithm**, not a public standard,
  so it cannot be reimplemented from general knowledge.
- The artifact is exercised with **inputs the agent never sees**, and expected
  results are recomputed at verification time from an independent reference
  implementation kept outside the agent's environment.
- A single input/output pair is disclosed so the agent can self-check its work,
  but it is useless for predicting the hidden inputs.

```python
# Illustrative shape of the final approach.
HIDDEN_VECTORS = [b"...", b"...", b"..."]   # never visible to the agent

def test_artifact_computes_correctly():
    for vector in HIDDEN_VECTORS:
        expected = reference_implementation(vector)   # independent ground truth
        actual = run_artifact_under_emulation(vector)
        assert actual == expected
```

The principle generalizes: **never grade against a value you disclosed.** Grade
behavior over inputs the solver cannot enumerate.

## The finding: why the task kept being too easy

Three structurally different attempts to make the task harder, three clean
solves in about three minutes each. The traps I built were:

| Trap | Assumption it relied on | Outcome |
|---|---|---|
| A plausible-but-wrong default algorithm | Agent assumes the obvious standard | Rejected it by testing |
| A decoy library identical on common inputs, divergent on edge cases | Agent won't test the edge case | Tested it |
| A subtly buggy code generator the project itself ships | Agent trusts the provided tool | Read its source and fixed the bug |

Every trap assumed the agent would behave like a **hurried human**: trust its
tools, spot-check the thing it just changed, and generalize from the visible
sample. The transcripts showed the opposite. On a small codebase the agent
performed a complete static read of *every* file — including the source of the
tools it was handed — enumerated all defects before compiling anything, and
fixed them in a single batch. In one run it shipped a wrong intermediate result,
noticed the discrepancy in its own output, and corrected it.

**The conclusion:** on a codebase small enough to read entirely, a "hidden" bug
is not hidden. There is no unread surface for it to hide in. Latent-defect
difficulty only works when the solver cannot or will not examine everything —
and this solver examines everything.

Difficulty that survives full comprehension has to come from somewhere else:
depth, scale, or reasoning that cannot be shortcut by understanding alone. That
is a different class of problem, not a cleverer bug.

## What transferred

- **Adversarial verifier design.** Assume the solver is trying to satisfy your
  checks by the cheapest available path, then close each path. This is the same
  discipline as writing tests that fail for the right reasons.
- **Both failure directions matter.** A verifier that accepts a fake answer and
  one that rejects a real answer are equally broken, and the second is easier to
  ship by accident.
- **Read the transcripts.** Every real insight came from reading what the agent
  actually did, step by step — not from theorizing about what it might do.
- **Calibrate empirically.** Difficulty cannot be established by inspection. I
  could verify correctness, reproducibility, and anti-cheat properties locally;
  whether it was *hard* was only ever answered by running the agent against it.

## Techniques used

`Docker` · `ARM cross-compilation (CMake, arm-linux-gnueabihf)` · `QEMU user-mode
emulation` · `Python / pytest` · `Reproducible container builds` · `Adversarial
test design`
