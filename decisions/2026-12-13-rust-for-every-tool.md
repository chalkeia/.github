---
title: "Decision: write every tool in Rust"
type: decision
status: accepted
created: 2026-12-13
decided: 2026-12-14
decided_by: founder
labels: [language, rust, tech-stack]
---

# Decision: write every tool in Rust

## Decision

> We are going with **Rust** for the type safety and efficiency. We no longer have the developer churn of fighting a compiler, because we can rely on AI for that. That does add friction to the agent's review-and-fix loop, but it is offset by catching locally the bugs that would otherwise surface in production. The agent also won't have to review for things like missing values, since the compiler catches them before the tests run.
>
> We'll evaluate it using each tool's own performance and memory budgets, and the loop's own trend over time. We'll reconsider if the fix cycle is grossly worse, meaning tickets routinely fail to converge within the fix-cycle limit.

## What was not decided

- Rust for anything outside Chalkeia. Our existing Ruby applications stay in Ruby.
- Whether any tool uses asynchronous Rust.
- How and when binaries are published.
- The conventions for the agent's review-and-fix loop in Rust. That gets its own record.

## Context

We are typically a Ruby house. Two things changed the trade for us.

First, performance and memory efficiency are a key tenet of Chalkeia. Every tool is a standalone binary that has to be cheap to run and easy to install. A Rust binary runs without a language runtime installed on the machine.

Second, working with a strict compiler used to cost a developer a lot of time. An agent now absorbs most of that cost, so we get the safety and the efficiency for much less effort.

## Rationale

- **We already write Ruby as if some of Rust's rules existed.** We return a `Result` value from functions as the contract between them. In Ruby that is a convention a caller can forget. In Rust the compiler enforces it.
- **We prefer guarantees that are native to the language** over abstractions and dependencies added on top.
- **A compiler fits how we build with agents.** We use a [deterministic spine](https://www.yiannakokalas.com/whitepapers/the-deterministic-spine): code owns control, agents own judgment. A compiler is a deterministic check, so it moves a class of mistakes out of what an agent has to review.

## Alternatives Considered

- **Ruby.** It is the language we typically use, so it would be the fastest to write and the easiest to maintain today. But a Ruby tool needs a Ruby runtime installed wherever it runs. We also expect a compiled binary to start faster and use less memory, though we have not measured that.
- **Ruby with a type checker and linters added.** These can catch some of the same mistakes. But each one is a dependency to choose, configure and keep current, and coverage is partial.

## Why this differs from our earlier decision

In November 2026 we approved adding Rust to an existing Ruby application and reversed that the same day. The reasons for reversing were:

- a second language inside a repository maintained by one person
- two implementations of the same logic that could drift apart
- working Ruby code that would have to be ported
- the main compiler benefit was already enforced in Ruby by a contract test

Here the situation is different. Each Chalkeia tool is written only in Rust, so there are no bindings between languages and no second implementation to drift. A standalone binary that anyone can install was a side benefit then. Here it is the requirement.

Two of those earlier costs still apply, and they are listed below.

## Consequences

Costs we accept:

- **Rust is new to us.** Review is slower and there is a learning curve. We read every line that merges and keep early code plain.
- **We are rewriting a working system.** The Ruby version has run thousands of tickets. The rewrite has to earn its place, and until it does the Ruby version keeps running.
- **One person now maintains two languages:** Ruby for existing applications and Rust for Chalkeia.
- **Agents can burn tokens looping on compile errors.** We treat the review-and-fix cycle as a workflow design problem, and we have solved it once already for Ruby.

## How We Will Check

- **The product:** each tool states its own performance and memory budgets, and tests enforce them. We do not rebuild and measure a Ruby version of each tool for comparison. Speed is not why we chose Rust. The reasons are a binary that anyone can install without a language runtime, and rules that the compiler enforces. We have not measured Rust against our own Ruby code, and we make no claim about how much faster or lighter it is.
- **The loop:** its own trend over time, in median cost, shell calls and cache-read tokens per ticket. We do not compare the Rust loop with the Ruby loop. A slower loop that ships fewer bugs can cost less overall, and that cannot be measured fairly side by side.

## Amendments

- **2026-12-15:** An outside review pointed out that this record leaned on published benchmarks we had not checked, which sits badly with our principle that claims are tested. We removed that appeal and the unmeasured comparison under Alternatives Considered, and said plainly that speed is not the reason for the choice. The decision itself is unchanged.
