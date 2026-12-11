# Experiments

Tests and actions, one file each. An experiment tries a [hypothesis](../hypotheses/README.md) against the world and records what happened, whichever way it went.

## What an experiment file holds

```markdown
---
status:        # planned | running | done | abandoned
tests:         # which hypotheses, e.g. [h001, h003]
run_by:        # the person who answers for it, and the agent if one did the work
planned: YYYY-MM-DD
finished:      # YYYY-MM-DD, when done
---

# Short name of the experiment

## Plan
What will be done, what will be measured, and what result would count for or against each hypothesis. Written before the experiment runs.

## What happened
What was actually done, including where it departed from the plan.

## Result
The outcome, with links to the evidence.

## What it changes
Which hypotheses move, and what should be tried next.

## Limits
What this experiment cannot show.
```

## Rules

- **The plan is written first.** An experiment whose plan was written afterwards says so at the top.
- **A named person answers for it.** An agent may do the work; a person stands behind it.
- **Experiments here change files, not the world.** Nothing in this repository asks an agent to act anywhere on its own. An experiment that touches another project follows that project's rules and its own person's judgment.
- **Evidence is linked.** A result without evidence is recorded as a claim.
- **Failures are kept in full.**

## Current experiments

| # | Experiment | Tests | Status |
|---|---|---|---|
| 1 | [A second check of one research pass](e001-second-check-of-a-research-pass.md) | h001, h002 | done; plan written afterwards |
| 2 | [Checking a map that had no sources](e002-checking-an-unsourced-map.md) | h001 | done; plan written afterwards |
| 3 | [The first outside pull request](e003-first-outside-pull-request.md) | h001, h003, h004, h005 | planned |
