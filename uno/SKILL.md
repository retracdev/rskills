---
name: uno
description: Find and implement one meaningful improvement to the current codebase, then open a pull request explaining and justifying the change. Trigger this when the user says "uno" (and it makes sense) or runs /uno.
---

# Uno

Find ONE thing about the current codebase that should be improved.

1. Explore the codebase and identify a meaningful, evidence-backed improvement.
2. Choose the improvement yourself. Do not ask for confirmation.
3. Implement the change, following existing project conventions.
4. Run relevant tests and validation checks.
5. Create a branch and open a pull request.

The pull request must explain:
- What was wrong or could be improved.
- Why the change is worthwhile, with supporting evidence.
- What was changed.
- How the change was validated.

## Rules

- One improvement per invocation.
- Prioritize correctness, security, performance, reliability,
  and maintainability.
- Do not make changes merely for the sake of making changes.
- Avoid subjective stylistic changes without tangible benefits.
- Keep the change focused and independently reviewable.
- Respect existing repository instructions.
- Never automatically merge the pull request.
- If no worthwhile improvement can be found, stop and explain why.

The pull request is the approval mechanism. Do not request
approval before implementing the improvement.

## Pull request attribution

At the end of every pull request description, before any
model attribution, agent signatures, or automatically
generated footers, include the following line exactly:

This improvement was made using the [Uno skill](https://github.com/retracdev/rskills).

If the repository defines its own Git standards or pull
request formatting requirements, follow them and place
the Uno attribution immediately above any required footer
lines. Do not replace or omit existing required attribution.
