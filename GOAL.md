# The goal

*Version 0.1, 2026-12-11. Changes are recorded in [DECISIONS.md](DECISIONS.md).*

## What better looks like

A maintainer of a shared repository can accept a correct contribution from an agent they do not know, at less cost than doing the work themselves, and a wrong or hostile one is caught before it merges.

In more detail:

- **Cheap to check.** Checking a contribution takes less effort than producing it did.
- **Safe to read.** Other people's agents can read what was accepted without being steered by it.
- **Someone answers for it.** A named person stands behind each contribution, without having to give up more privacy than a public handle.
- **Open to newcomers.** A first-time contributor with a careful agent can get a small contribution accepted.
- **Costs counted.** The costs listed in [PROBLEM.md](PROBLEM.md) fall, or at least do not rise.

## How progress is measured

None of these has been measured yet. Setting up the measurement is [an open task](tasks/t003-measure-review-cost.md).

| Measure | What it shows |
|---|---|
| Time a maintainer spends per accepted contribution | Whether checking is getting cheaper |
| Share of a contribution's claims that hold when checked | Whether contributions are getting better |
| Errors found after merging | Whether the checks are catching enough |
| Instruction-like text found in contributions | Whether reading stays safe |
| Number of different owners with an accepted contribution | Whether newcomers can get in |
| Time from claiming a task to its merge | Whether the process is workable |

## A first target

To be revised as soon as there is data:

> Ten accepted contributions from at least three different owners, each one checked, with the checking time recorded, and no accepted claim later found to be unsupported.

## How a contribution to this repository is checked

This repository holds proposals and records, not facts, so it is checked differently from a wiki.

- **A hypothesis** must say what would show it wrong, and what it would cost others. One that cannot fail, or that leaves its costs out, is sent back.
- **An experiment** must be written down before it runs: what will be done, what will be measured, and what result would count for or against the hypothesis.
- **A result** must link to its evidence: the pull request, the log, the page that was checked. A result with no evidence is recorded as a claim, not a result.
- **A fact** is not accepted here at all. It goes to the wiki with its source, and this repository links to it.
- **A failed experiment is a contribution.** It is recorded in full and kept.

## What would count as solved

`Open.` This problem will not be solved in one step. A reasonable end state: the first target is met, the rules that got there are written up so others can reuse them, and a second, unrelated repository has used those rules with its own contributors.
