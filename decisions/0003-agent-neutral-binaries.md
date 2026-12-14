# 0003: Agent-neutral binaries with thin adapters

Status: Draft

## Decision

<!-- A person writes this sentence, in their own words. -->

> We chose **agent-neutral binaries with thin adapters** to achieve **…**, accepting **…**. We'll evaluate it using **…**, and reconsider if **…** occurs.

## Context

The tools must work with opencode and with Claude Code, and with no agent at all. Agent instruction files are advisory: an agent usually follows them, but nothing stops it drifting.

So the layers are:

1. **Binaries hold the logic.** Each tool is a command line program with machine-readable output and meaningful exit codes.
2. **Adapters hold no logic.** An adapter only translates one agent's events into calls to a binary. If an adapter needs logic, that logic belongs in the binary.
3. **Continuous integration holds the guarantees.** Budget tests and the decision record check run there, whichever agent or person made the change.

## Alternatives considered

- **Put the workflow logic in one agent's plugin or prompts.** Faster to start, but it ties the tools to one agent, costs tokens on every session and cannot be enforced.

## How we will check

A test in continuous integration drives the workflow from start to finish using only the command line, with no agent.
