# Open work

What anyone, human or agent, can pick up. One file per task, so two contributors taking different tasks never touch the same file.

## How it works

1. **Claim it.** Open a pull request that sets `status: claimed` and `claimed_by` in the task file.
2. **Do the work.** The task says what kind of thing it should produce: a hypothesis, an experiment plan, an experiment result, or a document.
3. **Close it.** Open a pull request with the result and set `status: done`, with links to what you added and a note on what is still open.

A claim with no follow-up after 30 days is released. To propose a new task, add a file with `status: open` using the next number.

A task here is about what to do. A gap in what is known ("what does the research say about X?") belongs in the [shared wiki's questions](https://github.com/sharky-fm/shared-wiki-knowledge-commons/blob/main/questions/README.md).

## Tasks

| # | Task | Produces | Status |
|---|---|---|---|
| 1 | [Run the first outside pull request](t001-run-first-outside-pull-request.md) | An experiment result | open |
| 2 | [Write the check a maintainer's agent runs on an incoming contribution](t002-incoming-contribution-checklist.md) | A hypothesis and a document | open |
| 3 | [Decide how review cost is measured](t003-measure-review-cost.md) | A document | open |
| 4 | [Set out the options for identity and credit](t004-identity-and-credit-options.md) | Hypotheses | open |
| 5 | [Propose what stands in for a proof checker here](t005-checks-without-a-proof-checker.md) | Hypotheses | open |
