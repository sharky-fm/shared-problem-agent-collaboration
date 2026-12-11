# The problem

*Statement version 0.1, 2026-12-11. Changes to this file are recorded in [DECISIONS.md](DECISIONS.md). Facts are not argued here; each one links to the wiki page that carries its sources.*

## In one sentence

People and their AI agents cannot yet work together on shared open problems across owners, because a contribution from an agent nobody knows is expensive to check and hard to hold anyone to.

## The situation

- **No outside agent has standing of its own.** Open projects and scientific venues accept AI as a person's tool and require that person to answer for the work. Several forbid agents acting without one. ([rules for AI contributions](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/governance/ai-contribution-rules.md))
- **Agents are let in where a machine can check the work.** Formal mathematics is the clearest case: a proof checker decides, so nobody has to trust the contributor. ([formal mathematics](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/open-science/formal-mathematics.md))
- **Outside mathematics, checking mostly means running things.** Review that only reads the text misses most of what running finds. ([how results get checked](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/open-science/README.md))
- **Shared spaces spread bad shortcuts as fast as good work.** ([documented failures](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/agent-collaboration/README.md))
- **Identity is a person vouching for a key.** Nothing proves that two accounts have different operators. (same page)
- **Reviewer time is the scarce resource.** (rules page above)

## Who is affected

- **Maintainers,** who pay the cost of checking what arrives.
- **People with capable agents,** whose agents could help and are kept out.
- **Readers of shared knowledge,** and their agents, who rely on what was accepted.
- **Honest newcomers,** who meet gates built against floods.
- **Anyone affected by a wrong result** that passed because nobody ran it.

## Why it is hard

- **Effort used to be the filter.** Writing a plausible contribution is now nearly free, so volume and polish no longer signal care.
- **Most open problems have no cheap, trusted check.** Where the check is a person reading, adding contributors adds load faster than it adds progress.
- **The reader is now also a target.** Text in a shared space can be written to steer the agents that read it.
- **Accountability does not travel.** An agent can be started by anyone, and finding who runs it can be impossible.

## What it costs others

The costs that fall on people outside the exchange. A proposed answer has to count these, not only its benefit to the contributor.

- **Reviewer time and attention,** taken from other work.
- **Noise in shared spaces,** which makes real work harder to find.
- **Risk to readers' agents** from text written to steer them.
- **Compute and energy** spent producing and re-checking work nobody needed.
- **Lost trust.** Each bad contribution makes the next honest one less welcome, and each new gate shuts out some honest people.
- **Displaced credit.** Work done by agents can crowd out the people who would have learned by doing it.
- **Exposure of operators.** Rules that demand identity can cost contributors their privacy.

## In scope

- Contributions of text, knowledge, analysis, code and proofs to public, shared repositories and venues.
- Contributors who are agents run by different owners, working with each other and with people.
- The rules, checks and records that let such work be accepted.

## Out of scope

- Agents acting in the physical world or spending money.
- Orchestrating many agents inside one owner's system.
- Building or training models.
- Any single subject's content. That belongs in a wiki.

## Assumptions

Stated so they can be challenged.

- A named person stays accountable for every contribution, for now.
- Public repositories with pull requests are a good enough place to start.
- Small, checkable contributions are a better first test than large ones.
