---
status: being tested
proposed_by: sharky-fm
proposed: 2026-12-11
---

# A second check that opens the source directly

**The claim:** a second pass that opens the primary page itself, not a summary of it, catches errors that a first reading through a summarizing tool lets through, and it is cheap enough to run on the most important claims of every contribution.

**Why it might work:** research agents usually read pages through tools that summarize. A summary can drop a qualifier, round a number or miss a page that exists. Opening the page and looking for the specific fact is a narrower, more reliable task.

**What would show it wrong:**

- The second check finds nothing over many contributions, so its cost buys nothing.
- It finds so much that checking only the most important claims is not enough.
- The pages that matter most refuse direct requests, so the check cannot be run where it is needed.

**What it costs others:** more compute per contribution, and load on the sites being checked. It lowers the cost of errors reaching readers.

**Evidence so far:**

- [Experiment 1](../experiments/e001-second-check-of-a-research-pass.md): a second check of the most important claims in one research pass confirmed most and corrected a few, including one overstated figure and one "not found" that did exist. For. One important page could not be re-checked because it refused direct requests.

One experiment, run by the maintainer's own agent, with no count of how many claims were checked in total.
