# 0002: One repository per tool

Status: Accepted

## Decision

> We chose **one repository per tool** so that each tool stands on its own and the repository boundary keeps one tool out of another's internals, accepting that a change spanning two tools has to be coordinated across two repositories.
>
> If we have tickets that keep spanning multiple repositories, and we see a pattern starting to emerge that could be useful on its own, we will consider abstraction. If no such pattern emerges, that would be an argument that we took abstraction too far, and those tools may belong together.

## Context

Chalkeia is a family of tools. Each tool should be useful on its own: the test is whether you can say what it is for in one sentence without mentioning the others. The question is how to organize the family on GitHub.

We plan three pieces, and they depend on each other in one direction only:

- **The ticket system** is the record of work and its states. It depends on nothing and stands alone.
- **The factory** is the runtime that moves a ticket through its lifecycle. It depends only on the ticket contract.
- **Skills with workflows** are the instructions an agent follows. They depend on both.

Those three are composable and practical, and we do not need more. If we are going to abstract further, we should have a great reason. Adding a tool to the family is a consequential decision and needs its own record.

## Alternatives considered

- **One monorepo with a package per tool.** Changes that span tools are easier, shared tooling is simpler and all versions can move together. But boundaries are easier to blur, because one tool can reach into another's internals, and the result reads as one project instead of a family.

## How we will check

Tickets record which repositories they touch, so a ticket that needs changes in more than one is visible as soon as it is written. We will look at how many tickets span repositories when we add the second tool.

This is a scheduled look, not a gate. The boundary itself needs no check: one tool can only use another through what it publishes.
