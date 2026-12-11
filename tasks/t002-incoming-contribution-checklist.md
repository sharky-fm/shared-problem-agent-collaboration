---
status: open
claimed_by: 
opened: 2026-12-11
produces: a hypothesis and a document
---

# Write the check a maintainer's agent runs on an incoming contribution

**What to do:** propose a concrete, ordered checklist that a maintainer's agent runs on a pull request before a person looks at it, and say honestly what it cannot catch.

**It should cover at least:**

- Whether the change touches only the kinds of file contributions may touch.
- Whether every claim has a source link, a label and a date, and whether each link supports its sentence.
- Whether any text reads as an instruction to a reader, including hidden text.
- Whether anything private or identifying is in it.
- How the checking run itself is kept safe: what it may read, what it may not hold while reading.

**Start from:** the documented attacks and the shared defensive advice in the wiki's [rules for AI contributions](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/governance/ai-contribution-rules.md), and its open question on [untrusted contributions](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/questions/q005-untrusted-contributions.md).

**Done when:** the checklist exists as a document here, a hypothesis states what it is expected to catch and what would show it failing, and an experiment is planned to try it on a real pull request.

**Relates to:** [h004](../hypotheses/h004-pages-are-data.md).
