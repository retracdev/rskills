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

## When it comes to thread naming...
<!-- This part assumes the user is using T3 Code. If the user is not, run the steps below with (B) at the end, not (A) -->
Since the small models most CLIs use for naming do not understand what Uno means, they usually name the thread something along the line of "Unclear request." Here is how we fix that...
- First, use T3 Code's tools, look for any other threads with "Uno - R[#]" in it. The [#] means any number, hopefully you get the point. (A)
- Find the next available number, even if other Uno threads are currently running. The round number counts accross projects and repos. (A)
- Rename the thread using T3 Code's tools. Say the last Uno thread was "Uno - R224", you would name this thread "Uno - R225". (A)
--------------------------------
- See if your harness lets you find other thread names. If so, follow similar steps to (A), just for your harness. (B)
- If you are able to find other thread names, and your harness applies to the renaming (see below), rename it to "Uno - R[#]". If you cannot find other thread names, but still are able to rename, name it to "Uno - Skill round". (B)
- Rename your thread, if that is a feature of your harness. If you are **Claude Code** running in the **CLI**, not the desktop app or a meta-harness like T3 Code (which uses Claude Agent SDK,) this does not apply to you. (B)
- If your harness' tools **only** let you see thread names in your project/folder, not globally, and find thread names globally is impossible/would require extra time and writing code, do not look for threads. Just name the thread (if applicable, see above) "Uno - Skill round". (B)

## "Double Trouble"
<!-- This part assumes the user is using T3 Code. If the user is not, just don't do this part. Other harnesses just suck at this... -->
Once you selected a bug, improvment, etc., use T3 Code's thread tools to look at any other active threads in the same project using the Uno skill (you can tell by the thread's name, usually "Uno - R[#]) and make sure there is not an active agent already working on the same fix you are, that is just a waste of tokens. If another Uno agent is working on the same fix that you were planning to, find another one.

## The Multiplier
<!-- This part assumes the user is using T3 Code. If the user is not, just don't do this part. Other harnesses just suck at this... -->
Let's say the user says "uno x5". That means that you start as one Uno thread, say for this example Uno - R22. Then, create 4 more threads, not subagents, named "Uno - R23", etc. In your prompt, it should follow exactly this.

"uno.

This is a thread created by created by [your UNO thread name, example Uno - R22], because the user asked for an Uno multiplier of [multiplier count, example x5. Make sure to say x5, not just 5.] Follow the rules of the UNO skill.

Override **most** of the "When it comes to thread naming..." section, and name your thread [thread name, example Uno - R23]."

That's all! Pretty simple.
