---
title: "Decision: one repository per tool"
type: decision
status: accepted
created: 2026-12-13
decided: 2026-12-14
decided_by: founder
labels: [repositories, boundaries, structure]
---

# Decision: one repository per tool

## Decision

> We chose **one repository per tool** so that each tool stands on its own and the repository boundary keeps one tool's code out of another's, accepting that a change spanning two tools has to be coordinated across two repositories.
>
> If we have tickets that keep spanning multiple repositories, and we see a pattern starting to emerge that could be useful on its own, we will consider abstraction. If no such pattern emerges, that would be an argument that we took abstraction too far, and those tools may belong together.

## Context

Chalkeia is a family of tools. Each tool should be useful on its own: the test is whether you can say what it is for in one sentence without mentioning the others. The question is how to organize the family on GitHub.

We plan three pieces, and they depend on each other in one direction only:

- **The ticket system** is the record of work and its states. It depends on nothing and stands alone.
- **The factory** is the runtime that moves a ticket through its lifecycle. It runs outside any agent session and reads each workflow from a file. It depends only on the ticket contract.
- **Skills** guide the agent inside a session. They depend on both.

Those three are composable and practical, and we do not need more. If we are going to abstract further, we should have a great reason. Adding a tool to the family is a consequential decision and needs its own record.

## Rationale

A repository boundary keeps one tool from calling another's code directly, because that code is not there to reach into. It does not stop one tool from quietly relying on another's file layout, on fields nobody documented, or on releases that have to move together. Separate repositories are how we package the tools. Whether the tools are truly independent is something only tests can show, and those are listed below.

Each repository is also a self-contained thing with its own README, versions and releases.

## Alternatives Considered

- **One monorepo with a package per tool.** Changes that span tools are easier, shared tooling is simpler and all versions can move together. But boundaries are easier to blur, because one tool can reach into another's internals, and the result reads as one project instead of a family.

## Consequences

Costs we accept:

- A change that spans two tools has to be coordinated across two repositories.
- Shared setup, such as lint and test configuration, is repeated in each repository.
- Versions do not move together, so tools can fall out of step. Each tool has to state which versions of the ticket contract it works with, and keeping them compatible is work we budget for.

## How We Will Check

Tickets record which repositories they touch, so a ticket that needs changes in more than one is visible as soon as it is written. We will look at how many tickets span repositories when we add the second tool.

That is a scheduled look, not a gate.

The boundary itself does need checking. Each of these is a test that runs in continuous integration:

- **The ticket tool stands alone.** Its tests run with no other Chalkeia tool installed.
- **The factory uses only the published ticket contract.** Its tests also run against a second, minimal stand-in that implements the contract and nothing more. If the factory relies on anything the contract does not state, those tests fail.

## Amendments

- **2026-12-15:** An outside review pointed out that this record overstated what a repository boundary enforces. Separate repositories can still depend on each other in ways nobody wrote down. We narrowed the claim in the decision sentence and the rationale, added the cost of keeping versions compatible, and added substitution tests as the check. The decision itself is unchanged.
