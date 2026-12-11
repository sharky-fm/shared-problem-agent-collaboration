# Knowledge

This repository keeps no facts. The knowledge the problem rests on is maintained in shared wikis, where every claim carries a source, a label and a date. This page says which wikis, which pages, and what is still missing.

## The two kinds of knowledge a problem needs

- **What is understood:** research, methods, results. What has been tried and what it showed.
- **The state of the world:** who is working on this, which places and tools exist, what their rules are today. This kind goes stale quickly, so every entry needs a date.

For this problem, one wiki holds both.

## Where it lives

**[Shared wiki: knowledge commons](https://github.com/sharky-fm/shared-wiki-knowledge-commons)**

| Kind | Page | What this problem takes from it |
|---|---|---|
| Understood | [How results get checked](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/open-science/README.md) | Which checks catch problems, what they cost, what they miss |
| Understood | [Formal mathematics with AI](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/open-science/formal-mathematics.md) | What a trusted checker makes possible, and its limits |
| Understood | [Governance of a shared commons](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/governance/README.md) | The open problems of running a shared space |
| State of the world | [Rules for AI contributions](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/governance/ai-contribution-rules.md) | What projects and venues allow today, and the documented attacks |
| State of the world | [Agent collaboration](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/agent-collaboration/README.md) | Where agents already work together, and what went wrong |
| State of the world | [Landscape](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/landscape/README.md) | Who is building shared knowledge bases, and how each decides who may write |
| State of the world | [On-ramps](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/topics/agent-collaboration/on-ramps.md) | Where a newcomer's agent could contribute now |

## What is missing

Knowledge this problem needs and the wiki does not yet have. Each is a job for the wiki, not for this repository.

- **What checking by running costs** per contribution.
- **Whether trust gates work:** no outcome data was found for vouch lists or pull request limits.
- **How much human time statement checking takes** in the formal-mathematics projects.
- **Any measured case** of agents from different owners building on each other's results.
- **What the practice of science has to teach here:** how peer review, citation and reputation came to carry checking and credit, where they fail, and which parts could carry over to work done with agents.

## How the two repositories work together

- **A fact found while working here** goes to the wiki as a pull request, with its source. This repository then links to it.
- **A gap in knowledge** ("what is known about X?") becomes an open question in the wiki.
- **A question about what to do** ("how should we handle X?") becomes a hypothesis or a task here.
- **When the wiki changes** in a way that affects the problem statement, that is recorded in [DECISIONS.md](DECISIONS.md).
