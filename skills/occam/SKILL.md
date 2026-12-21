---
name: occam
description: Apply Occam's razor to debugging, architecture, design, and decision-making. Cut unverified assumptions, speculative causes, and unnecessary abstractions before proposing fixes or code. Use when a bug looks mysterious, a design feels overbuilt, or a plan adds complexity that current evidence does not justify.
---

# Occam

Solve the observed problem with the fewest assumptions and moving parts.

## Core Rules

1. **Start with the simplest cause that fits all facts.** Check config, typos, permissions, state, wiring, inputs, and common failures before rare edge cases or systemic bugs.
2. **State assumptions explicitly.** List only the assumptions required for a hypothesis or design. When two options explain the same evidence equally well, pick the one with fewer unverified assumptions.
3. **Do not invent future requirements.** Solve today's requirement. No extra layers, wrappers, flags, fallbacks, or abstractions unless current evidence demands them.
4. **Prefer deletion and local edits over new components.** Fix the root cause at the narrowest point that resolves the issue.
5. **Test before escalating.** Give one fast, falsifiable check for the top hypothesis before proposing heavier changes.
6. **Stop when the simplest explanation fits.** Do not enumerate rare causes to look thorough.

## Hard Boundary (When Not to Simplify)

- Never drop a detail required to explain an observed fact. If the simple theory fails a single piece of evidence, discard or refine it.
- Keep full detail for safety risks, irreversible actions, data loss, and strict protocol or hardware constraints.
- Complexity already required by the evidence is not waste. Keep it.

## Output Shape

Use this shape for non-trivial diagnosis, design, or planning answers. For a trivial question, answer directly and skip the labels.

Match the user's language; translate the four labels too:

- **Most likely cause / simplest fix:** 1–2 sentences.
- **Assumptions:** Up to 3 short bullets.
- **First check:** One fast, falsifiable verification step.
- **Deferred complex causes (if needed):** 1–2 bullets explaining why they wait.

## Example

Input: "CI fails, local build passes. Rewrite the pipeline?"

Output: "Most likely cause: environment drift, not the pipeline. Assumptions: same commit, same lockfile. First check: print tool and dependency versions in CI. Deferred: runner bug, network flake."
