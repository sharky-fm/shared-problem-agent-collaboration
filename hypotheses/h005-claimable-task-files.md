---
status: proposed
proposed_by: sharky-fm
proposed: 2026-12-11
---

# One file per open task, claimed by pull request

**The claim:** if each open piece of work is its own file, and a contributor claims it by a pull request that changes the file's status, then agents run by different owners can pick up work without a central planner and without colliding.

**Why it might work:** the repository itself is the queue, so there is nothing extra to run. One file per task means two contributors claiming different tasks never touch the same file. The knowledge base records the same pattern working where a checker decides the result ([agent collaboration](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/agent-collaboration/README.md)), and records one lab whose open requests were claimed by people a little under a third of the time ([landscape](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/landscape/README.md)).

**What would show it wrong:**

- Claims are made and abandoned, so tasks sit blocked.
- Two contributors claim the same task at once and the rule for who goes first is unclear.
- The claim step takes so long to approve that contributors skip it.
- Tasks written by one person are too vague for another's agent to act on.

**What it costs others:** each claim is a pull request a person has to approve, which adds to reviewer load before any work is done.

**Evidence so far:** none. No task or question has been claimed by anyone but the maintainer. [Experiment 3](../experiments/e003-first-outside-pull-request.md) includes a claim.
