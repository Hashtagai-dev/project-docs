# How the documentation works

## The path of an idea

```
idea from the agent ──► 02-proposals (pending) ── yes ──► 01-decisions (with date)
                                               └─ no ───► 02-proposals (rejected, with the reason)
doubt ──► 03-questions ── answer ──► 01-decisions, if it decides something
work done ──► 04-status ──► 06-roadmap (task ticked by the person)
test made ──► 07-experiments ──► new proposals
```

## What each file holds

- **Vision:** one sentence, the pain it solves, the main example, the parts, the flow of who uses
  it, and "What it is not". In the words of who owns the project.
- **Decisions:** one line each, `decision — date`, grouped by topic. Add the reason when it is not
  obvious.
- **Proposals:** a table with a fixed code (`P1`, `P2`…), the proposal and why. Three groups:
  pending, accepted, rejected. The code never changes, so other files can mention it.
- **Questions:** short blocks by topic, most urgent first, with options a/b/c. Ask one block at a
  time.
- **Status:** last update, where we are, next steps in order, how to work with this person.
- **Structures:** folder trees with a comment per line. Mark what does not exist yet.
- **Roadmap:** phases. Each has "when" and "done when". Each task has an ID (`F1-03`), who does it,
  an estimate and a check that proves it is done.
- **Experiments:** verdict first, then method, results, limits and what was learned.

## The entry point for agents

`CLAUDE.md` (or `AGENTS.md`) at the root of the repository is short: what the project is, which docs
to read and in what order, and the rules. It points to `docs/`; it does not repeat it.

## When documents disagree

1. What the person says now.
2. `01-decisions.md`, the most recent date first.
3. Diagrams and text written by the person.
4. Everything written by an agent.

Point out the disagreement and correct the outdated file.
