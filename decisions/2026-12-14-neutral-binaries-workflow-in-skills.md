---
title: "Decision: neutral binaries hold the mechanics; workflow is left to skills"
type: decision
status: proposed
created: 2026-12-14
decided:
decided_by: founder
labels: [binaries, skills, agents, workflow]
---

# Decision: neutral binaries hold the mechanics; workflow is left to skills

## Decision

> We chose **binaries that are neutral about the agent and about the workflow**. The binaries hold the mechanics, and the workflow is left to skills. We accept that this takes more setting up than an all-in-one product, because each team writes or adapts its own skills.
>
> Building an agentic development workflow should be custom tailored for a system instead of treated as one size fits all. What works for one person can be different than what works for another person. Even teams within a company have specific responsibilities or a family of systems that they tend to work on daily. Why would you use the same automated pipeline or agentic tools for a security team as for a billing team?

## What was not decided

- Whether one skill format can serve both opencode and Claude Code, or each needs its own version.
- Whether the binaries also offer a Model Context Protocol mode. The command line comes first.

## Context

The tools must work with opencode and with Claude Code, and with no agent at all. Agent instruction files are advisory: an agent usually follows them, but nothing stops it drifting.

So the layers are:

1. **Binaries hold the mechanics.** Each tool is a command line program with machine-readable output and meaningful exit codes. If the same state should always produce the same action, that action belongs in a binary.
2. **Skills hold the workflow.** They carry what needs judgment and what differs from one team to the next.
3. **Continuous integration holds the guarantees.** Budget tests and the decision record check run there, whichever agent or person made the change.

We publish our own skills as one example of how to use the tools, not as a requirement.

## Rationale

The rule for what goes where comes from the [deterministic spine](https://www.yiannakokalas.com/whitepapers/the-deterministic-spine): code owns control, agents own judgment. Mechanics are the same for every team, so they can be shared. Workflow is where teams differ, so it stays in their hands.

## Alternatives Considered

- **Put the workflow logic in one agent's plugin or prompts.** Faster to start, but it ties the tools to one agent, costs tokens on every session and cannot be enforced.
- **Ship one opinionated pipeline for everyone.** Less to set up, but it assumes every team works the same way.

## Consequences

Costs we accept:

- More to set up than an all-in-one product.
- Mechanics can creep into skills over time. The rule above is how we push them back into a binary.

## How We Will Check

- A test in continuous integration drives a ticket from start to finish using only the command line, with no agent.
- If the same mechanical step shows up in more than one skill, it moves into a binary.
