---
title: "Decision: neutral binaries; the runtime runs workflows, skills guide the agent in a session"
type: decision
status: accepted
created: 2026-12-14
decided: 2026-12-15
decided_by: founder
labels: [binaries, runtime, workflows, skills, agents]
---

# Decision: neutral binaries; the runtime runs workflows, skills guide the agent in a session

## Decision

> We chose **binaries that are neutral about the agent and about the workflow**. Workflows are part of the runtime: it runs outside any agent session and reads each workflow from a file. Skills still have a place, for what the agent delegates and decides inside a session. They go hand in hand but work separately. We accept that this takes more setting up than an all-in-one product, because each team writes or adapts its own workflows and skills.
>
> Building an agentic development workflow should be custom tailored for a system instead of treated as one size fits all. What works for one person can be different than what works for another person. Even teams within a company have specific responsibilities or a family of systems that they tend to work on daily. Why would you use the same automated pipeline or agentic tools for a security team as for a billing team?

## What was not decided

- The format of a workflow file.
- How a step declares whether it continues an agent session or starts a fresh one.
- Whether one skill format can serve both opencode and Claude Code, or each needs its own version.
- Whether the binaries also offer a Model Context Protocol mode. The command line comes first.
- **Who is allowed to do what.** Running outside the agent session fixes the order of steps. It does not stop an agent that holds merge credentials, or that can change a ticket's status, from skipping a step. The ticket contract and the factory have to say who may claim a ticket, approve a change, merge it and mark the work complete, and how the other actions are kept out of an agent's reach.
- **What happens after a crash.** A command can succeed outside the runtime, such as a merge, and the runtime can stop before it records that. On restart it has to be able to tell what really happened before it acts again.

## Context

The tools must work with opencode and with Claude Code, and with no agent at all. Agent instruction files are advisory: an agent usually follows them, but nothing stops it drifting.

So the layers are:

1. **Binaries hold the mechanics.** Each tool is a command line program with machine-readable output and meaningful exit codes. If the same state should always produce the same action, that action belongs in a binary.
2. **The runtime owns the order of steps.** It reads a workflow file that a team can edit. Each step is either a command or a call to an agent. Running outside the agent session is what gives us the most flexibility: the order does not depend on an agent following instructions, it can be tested with no agent, and it is not tied to one agent.
3. **Skills guide the agent inside a session.** They carry what needs judgment once a step has handed work to an agent.
4. **Continuous integration holds the guarantees.** Budget tests and the decision record check run there, whichever agent or person made the change.

We publish our own workflows and skills as one example of how to use the tools, not as a requirement.

## Rationale

The rule for what goes where comes from the [deterministic spine](https://www.yiannakokalas.com/whitepapers/the-deterministic-spine): code owns control, agents own judgment. The order of steps is the same every time, so it belongs to the runtime. Mechanics are the same for every team, so they can be shared. Workflow is where teams differ, so it lives in files they own.

## Alternatives Considered

- **Keep the whole workflow in skills.** This is how we have always done it. It is cheap to write and the agent keeps its context across steps. But the order is advisory, the agent rereads the procedure every session, and the format is specific to each agent.
- **Put the workflow logic in one agent's plugin or prompts.** Faster to start, but it ties the tools to one agent and cannot be enforced.
- **Ship one opinionated pipeline for everyone.** Less to set up, but it assumes every team works the same way.

## Consequences

Costs we accept:

- More to set up than an all-in-one product.
- Context no longer carries between steps for free. A step has to continue an existing agent session, or state has to be passed through the ticket or files.
- Token cache use can get worse if steps start fresh sessions carelessly, or if a gap between steps outlasts the cache lifetime. This was the main reason the workflow stayed in one session before.
- Mechanics can creep into skills over time. The rule above is how we push them back into a binary.
- The runtime's order only holds if an agent cannot perform the gated actions itself. That is not designed yet. See "What was not decided".

## How We Will Check

- A test in continuous integration drives a ticket from start to finish using only the command line, with no agent.
- The runtime records, for every step, the input tokens that were uncached, written to cache and read from cache. We want to make optimal use of the token cache, so the fix loop gets a budget for the share of its input read from cache.
- If the same mechanical step shows up in more than one skill, it moves into a binary.
- The same workflow file runs under opencode and under Claude Code without changes.
- A test stops the runtime at the boundary of each step and checks that it recovers to a correct state.
- Once authority is designed, a test shows that an agent step cannot perform an action reserved for the runtime.

## Amendments

- **2026-12-15:** An outside review pointed out that moving the order of steps out of the agent session does not, by itself, enforce that order: an agent with the right credentials can still merge or close a ticket. Our own Ruby factory hit this in July 2026, when agents merged their own changes and skipped review. We added authority and crash recovery to what is not yet decided, replaced "the order is guaranteed" with a narrower claim, and added three checks. The decision itself is unchanged.
