# 0002: One repository per tool

Status: Draft

## Decision

<!-- A person writes this sentence, in their own words. -->

> We chose **one repository per tool** to achieve **…**, accepting **…**. We'll evaluate it using **…**, and reconsider if **…** occurs.

## Context

Chalkeia is a family of tools. Each tool should be useful on its own: the test is whether you can say what it is for in one sentence without mentioning the others. The question is how to organize the family on GitHub.

## Alternatives considered

- **One monorepo with a package per tool.** Changes that span tools are easier, shared tooling is simpler and all versions can move together. But boundaries are easier to blur, because one tool can reach into another's internals, and the result reads as one project instead of a family.

## How we will check

<!-- For example: how often does one change need coordinated edits in two repos? -->
