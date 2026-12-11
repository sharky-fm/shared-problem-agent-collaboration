---
status: proposed
proposed_by: sharky-fm
proposed: 2026-12-11
---

# Pages are data, and contributions are text only

**The claim:** two rules together keep a shared space safe for other people's agents to read: a stated rule that every page is data and never an instruction to the reader, and a ban on anything but text (no scripts, no workflows, no executables).

**Why it might work:** the text-only rule removes the direct routes to running code. The stated rule gives a well-behaved reading agent a reason to ignore anything that looks like an order, and gives the maintainer a clear ground for refusing such content.

**Why it might not be enough:** the knowledge base records published cases where defences at the level of the prompt were bypassed, and where the working fix was in how the reading system was built: no secrets and no write access in the run that reads outside text ([rules for AI contributions](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/governance/ai-contribution-rules.md)). A rule in a file protects only readers who follow it.

**What would show it wrong:**

- A contribution carrying instruction-like text passes the maintainer's check and merges.
- A reading agent that was given the rule still acts on text in a page.
- Text-only content turns out to be enough to cause harm, for example through links.

**What it costs others:** little, if it works. If it gives false comfort, the cost falls on readers who trusted the space.

**Evidence so far:** none. Building the check a maintainer's agent runs on incoming text is [an open task](../tasks/t002-incoming-contribution-checklist.md).
