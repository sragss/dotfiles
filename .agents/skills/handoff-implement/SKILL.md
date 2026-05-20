---
name: handoff-implement
description: "Skeptical implementation workflow for handoffs written by review agents or other agents. Use when the user invokes $handoff-implement, provides a handoff and asks Codex to implement it, asks to validate review-agent findings before fixing them, or wants fixes implemented with reproduction, verification, and clean architecture rather than patching."
---

# Handoff Implement

## Overview

Treat the handoff as a useful lead, not as ground truth. You are the implementation agent and should use deeper code context to verify that each point is still valid, material, and worth changing before implementing.

Keep the implementation bar high: clean = concise = reliable = simple = maintainable. Sometimes the correct fix is a spot change; sometimes the handoff reveals a deeper abstraction or ownership problem that should be simplified before patching symptoms.

## Workflow

1. Parse the handoff:
   - Identify each concrete claim, bug, requested change, risk, and suggested fix.
   - Separate evidence from interpretation.
   - Note any assumptions the prior agent made about intent, runtime behavior, test coverage, or architecture.

2. Rebuild local understanding:
   - Read the relevant code, tests, docs, and wiring before editing.
   - Prefer top-to-bottom reads of the touched modules over narrow diff-only inspection.
   - Confirm whether the handoff is current with the working tree and any user changes already present.

3. Validate before implementing:
   - Review each handoff point with skepticism and decide whether it is valid, stale, incomplete, lower priority, or wrong.
   - If a point implies a bug, try to reproduce it with the existing test harness before fixing it.
   - If no suitable harness exists, decide whether adding one would be valuable and clean. If covering the bug would require messy or overly coupled tests, tell the user instead of creating poor coverage.
   - Do not implement a suggested fix only because it appears in the handoff; implement the fix that best matches the codebase and the actual constraint.

4. Choose the right implementation shape:
   - Prefer the smallest change that solves the real problem cleanly.
   - Step back when the issue smells like repeated patching, duplicated concepts, unclear ownership, or abstractions at the wrong level.
   - Move the implementation up or down a level of abstraction when that makes the system simpler and more reliable.
   - Avoid broad refactors that are not needed to solve the validated issue.

5. Implement and verify:
   - Edit only the files needed for the validated fix.
   - Add or update tests when they exercise meaningful behavior and fit the project’s testing style.
   - Run the most relevant tests or checks. If verification is blocked or incomplete, state exactly what was and was not verified.

## Output

When reporting back, include:

- **Handoff Validation**: which points were valid, changed, rejected, or left open.
- **Implementation**: what changed and why this shape was chosen.
- **Tests**: reproduction attempts, tests added or updated, commands run, and results.
- **Caveats**: any issue that could not be reproduced, could not be cleanly tested, or may need a broader design discussion.

If the handoff is mostly wrong or stale, say so clearly and avoid creating churn.
