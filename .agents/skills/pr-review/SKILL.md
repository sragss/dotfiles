---
name: pr-review
description: "Deep PR review workflow for final-pass reviews of refactors and important pull requests. Use when the user invokes $pr-review, asks to review a PR from scratch, asks for a final pass on a refactor, or wants a review guided by PR description, architecture docs, intent, wiring, simplicity, maintainability, and broad integration-test coverage."
---

# PR Review

## Overview

Review the PR from first principles. Use the PR description and architecture docs as guides, then read the relevant code top to bottom to understand intent, data flow, control flow, and new wiring before judging individual lines.

Treat this as the final pass before a team builds on the refactor. Optimize for a robust system that is simple, reliable, concise, and maintainable.

## Review Workflow

1. Gather review context before evaluating code:
   - Read the PR title, description, linked issues, and review instructions when available.
   - Identify the base branch and changed files.
   - Read architecture docs, ADRs, design docs, `AGENTS.md`, README sections, or docs linked from the PR.
   - If PR metadata is unavailable, state that and reconstruct intent from commits, branch diff, docs, and surrounding code.

2. Read broadly enough to understand the system:
   - Read changed files top to bottom, not just diff hunks.
   - Read adjacent callers, callees, interfaces, config, migrations, tests, and runtime entry points needed to understand the new wiring.
   - Build a short mental model of what changed and why before listing findings.

3. Review against the design principle:
   - Prefer simple, reliable, concise, maintainable code.
   - Flag unnecessary indirection, duplicate concepts, defensive complexity, unclear ownership boundaries, fragile ordering, overly generic abstractions, and state that is hard to reason about.
   - Look for smells caused by repeated fix iteration where the system was patched around symptoms instead of reoriented around the fundamental constraint.
   - When a simplification is possible, describe the higher-level abstraction or architecture shift first, then drill down to concrete code.

4. Review tests through an integration-first lens:
   - Prefer broad integration tests that exercise end-to-end wiring with as many real binaries as practical.
   - Avoid recommending tiny unit tests or heavy mocking unless the code has a narrow pure function or a boundary that genuinely benefits from it.
   - Look for missing edge cases around real inputs, config, process boundaries, failure modes, ordering, persistence, concurrency, and compatibility with existing behavior.
   - Flag excessive test coupling, because it can overfit coverage to known errors while failing to exercise the unknown failures that broad wiring should expose.
   - Check whether the harness proves the refactor works as a system, not just that isolated pieces were called.

5. Verify where practical:
   - Run the most relevant tests or static checks when feasible.
   - If full verification is expensive or blocked, run a targeted subset and clearly state what remains unverified.
   - Do not let test execution substitute for code reading.

## Output

Lead with findings, ordered by severity. For each finding, include a concrete file and line reference, explain the user-visible or system-level impact, and describe the minimal corrective direction. Do not include speculative issues without grounding them in code.

After findings, include:

- **Simplification Opportunities**: notable code smells or architectural simplifications, even if not release-blocking.
- **Test Gaps**: missing integration or harness coverage that matters for confidence.
- **Open Questions**: assumptions or PR-context gaps that could affect the review.
- **Verification**: commands run and whether they passed, failed, or were skipped.

If no findings are found, say that clearly and still report residual test gaps or review limitations.
