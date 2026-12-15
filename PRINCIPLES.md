# Chalkeia principles

Chalkeia is a family of small, composable tools for building software with agents. Every tool in the family is held to the commitments on this page.

Writing code has become cheap. Running it, maintaining it and understanding it have not. We are responsible for what our software costs and for being able to explain it. We call that stewardship.

## 1. Spend resources deliberately

CPU, memory, storage, network traffic, tokens and people's time all cost something. Each tool states budgets for its important operations, and tests enforce those budgets. Being easy to generate is not a reason for code to exist.

## 2. State the tradeoffs

A consequential decision names the problem, the alternatives we considered, the benefit we expect and the cost we accept. Lower memory use might mean more CPU time or more complex code. We justify the exchange and do not assume every measure can improve at once.

## 3. Make claims testable, then test them

"Fast" is not a claim. A claim names a workload, a threshold and a way to measure it, for example: "creating a ticket allocates at most N times". Our values are commitments. Our predictions can be wrong, and we build the means to find out.

We lean on observability to find out. Each tool reports what it does and what it costs: time, memory, and for work done by agents, the tokens spent and how much of the input was read from cache. A budget is only as good as the measurement behind it. Observability has a cost of its own, and we count that too.

## A person can explain it

- **Plain language first.** Every README and decision record opens with a few sentences a non-specialist can follow.
- **Diagrams for structure.** Anything with more than two moving parts gets a flowchart, written in Mermaid so it lives with the code.
- **No unexplained names.** A term or abbreviation is defined where it first appears.
- **A person writes the decision sentence.** See below.

## Decisions

A change is **consequential** when it does any of these:

- adds or removes a dependency
- changes a public contract: a command, an output format or a stored format
- changes a performance or memory budget
- adds a new tool to the family

Each consequential decision has a record that starts with one sentence:

> We chose **X** to achieve **Y**, accepting **Z**. We'll evaluate it using **M**, and reconsider if **C** occurs.

A person writes that sentence, in their own words, during planning and before implementation starts. An agent may draft the rest of the record from the planning conversation. If you cannot write the sentence yet, the decision is not ready to approve.

If implementation runs into a consequential decision that planning did not cover, the work goes back to planning. An agent does not make that decision alone.

Records live in `docs/decisions/` in each repo. Decisions that apply to the whole family live in [`decisions/`](decisions/) in this repo.

Keep the process proportional. A routine change needs one sentence saying what it is for.

## How each tool enforces this

- Budget tests run in continuous integration and fail the build when a budget is exceeded.
- A check fails the build when a consequential change does not link to a decision record.
- These gates live in continuous integration, not inside any one agent, so they apply to every agent and every person.
