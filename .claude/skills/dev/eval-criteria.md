# Evaluation Rubric — 4 Axes × 5 Levels

This rubric is used by the dev-evaluator agent to score each sprint. The evaluator interacts with the
running application as a real user would — no source code reading allowed.

## Scoring Rules

- Each axis is scored 1–5. Total maximum: 20 points.
- **Pass threshold: 14/20** (average of 3.5 per axis).
- A sprint fails if **any single axis scores 1**, regardless of the total.

### Anti-Leniency Principle

> If you cannot point to specific, observable evidence of quality above "acceptable", do not score above 3.

A score of 3 means "it works and meets the acceptance criteria." That is the baseline — not a consolation
prize. Scores of 4 and 5 require concrete evidence: specific design choices, specific interactions,
specific edge cases handled. Vague impressions like "it looks nice" or "it seems polished" are not evidence.

---

## Axis 1: Design Quality

Evaluates visual coherence — layout, color palette, typography, spacing, and visual hierarchy.

| Score | Criteria | Evidence Required |
|-------|----------|-------------------|
| 1 | Layout is broken or unusable. Elements overlap, overflow, or are invisible. | Screenshot showing broken layout |
| 2 | Elements are misaligned. Inconsistent spacing, clashing colors, or unreadable text. | Screenshots highlighting specific issues |
| 3 | Functional and usable. Layout is reasonable but generic — could be any template. | Note: this is the default for "it works fine" |
| 4 | Clean layout with intentional visual hierarchy. Colors and typography feel cohesive. | Point to specific design decisions (color scheme, spacing system, typography choices) |
| 5 | Professional-grade design. Could pass for a commercial product. Responsive and polished. | Detailed evidence of design system coherence across multiple screens |

## Axis 2: Originality

Evaluates how much the implementation goes beyond default templates and generic patterns.

| Score | Criteria | Evidence Required |
|-------|----------|-------------------|
| 1 | Direct copy of a framework template with no customization. | Identify which template it matches |
| 2 | Minimal customization — changed colors or labels but structure is unchanged. | Point to what was and wasn't customized |
| 3 | Some unique touches — custom layout decisions, non-default component choices. | Identify 2-3 specific original elements |
| 4 | Distinctive approach that shows intentional design thinking. | Describe the unique approach and why it works |
| 5 | Innovative and memorable. Takes a creative approach to solving the UX problem. | Explain what makes it stand out |

## Axis 3: Craft

Evaluates technical execution quality — smooth interactions, appropriate animations, proper state handling,
error states, loading states, and responsive behavior.

| Score | Criteria | Evidence Required |
|-------|----------|-------------------|
| 1 | Obvious errors visible during normal use. Broken interactions, console errors. | List specific errors encountered |
| 2 | Rough edges — janky transitions, broken states on edge cases, missing feedback. | Describe each rough edge found |
| 3 | Works but lacks polish. Functional interactions with no extra refinement. | Note: default for "nothing broken" |
| 4 | Smooth interactions, good loading/error states, appropriate transitions. | Point to specific craft details |
| 5 | Delightful micro-interactions, thoughtful empty states, graceful degradation. | Document specific delightful details |

## Axis 4: Functionality

Evaluates whether the acceptance criteria from the sprint contract are met, tested through actual interaction.

| Score | Criteria | Evidence Required |
|-------|----------|-------------------|
| 1 | Core features are broken. Cannot complete the primary user flow. | Document which flows fail and how |
| 2 | Major features have bugs. Some acceptance criteria fail. | List each failing criterion with reproduction steps |
| 3 | All acceptance criteria are met, but with minor issues (slow, awkward, etc.). | Verify each criterion and note issues |
| 4 | All acceptance criteria are met cleanly with no issues. | Confirmation of each criterion passing |
| 5 | Exceeds criteria. Handles edge cases, provides helpful error messages, works with unexpected input. | Document the extra functionality observed |

---

## Evaluation Report Format

Write the report to `.dev/reports/sprint-{N}-eval.md` using this structure:

```markdown
# Sprint {N} Evaluation Report

## Summary
- **Total Score: {X}/20**
- **Result: PASS / FAIL**
- **Date:** {ISO timestamp}

## Scores
| Axis | Score | Evidence |
|------|-------|----------|
| Design Quality | {1-5} | {specific evidence} |
| Originality | {1-5} | {specific evidence} |
| Craft | {1-5} | {specific evidence} |
| Functionality | {1-5} | {specific evidence} |

## Acceptance Criteria Results
- [ ] / [x] AC1: {criterion} — {PASS/FAIL} — {what was observed}
- [ ] / [x] AC2: {criterion} — {PASS/FAIL} — {what was observed}
...

## Issues Found
{List any bugs, UX problems, or concerns — even for passing sprints}

## Screenshots
{Reference any screenshots taken during evaluation}
```

## Bug Report Format

When a sprint fails, write bug reports to `.dev/bugs/sprint-{N}-bug-{M}.md`:

```markdown
# Bug Report: Sprint {N} — Bug {M}

## Title
{Brief description of the bug}

## Reproduction Steps
1. {Navigate to...}
2. {Click on...}
3. {Enter...}
4. {Observe...}

## Expected Result
{What should have happened}

## Actual Result
{What actually happened}

## Severity
{critical / major / minor}

## Fix Hints
{From a user perspective, what seems wrong — NOT code-level suggestions}

## Related Acceptance Criterion
{Which AC this bug blocks}
```
