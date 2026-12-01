# Impeccable — UI polish and quality audit note

**Upstream:** https://github.com/pbakaus/impeccable  
**Status:** Candidate; verify upstream licence and current instructions.

## Purpose

Use as a structured checklist for improving the quality and finish of an existing user interface.

## Audit sequence

1. Establish the target users, primary task, and design constraints.
2. Inspect layout, spacing, typography, colour, hierarchy, and consistency.
3. Review component states: default, hover, focus, active, disabled, loading, success, and error.
4. Check responsive behaviour and content overflow.
5. Review accessibility: semantic elements, keyboard operation, focus order, contrast, and readable text.
6. Check empty states, validation, error recovery, and confirmation feedback.
7. Prioritise issues by user impact and implementation risk.

## Improvement principles

- Preserve working functionality unless a change is required.
- Prefer consistent design tokens over one-off values.
- Avoid decorative complexity that harms clarity.
- Use real content lengths when testing layouts.
- Verify changes at relevant viewport sizes.

## Output

Provide an issue list with severity, evidence, recommended change, and verification method. Re-test the affected user journeys after implementation.
