# Chalkeia

![Three figures at work in the style of an ancient mosaic: one grips a red bar with tongs, one raises a hammer over a bronze disc, and a woman spins blue thread from a distaff.](images/held-struck-spun.jpg)

*Held, Struck, Spun.* A generated image in the manner of an ancient mosaic. It is not an ancient work.

Small, composable tools for building software with agents. Use one, or all of them.

The backbone and main tools to build what you want, the way you want.

The name comes from the Chalkeia, the Athenian festival of Hephaestus and Athena Ergane, the patrons of craftsmen.

## What we hold to

- **Spend resources deliberately.** Each tool has performance and memory budgets, and tests enforce them.
- **State the tradeoffs.** Consequential decisions are written down with what we chose and what it cost.
- **Make claims testable, then test them.** We lean on observability: each tool reports what it does and what it costs.
- **A person can explain it.** A person writes the reason for every consequential decision.

The full page is [PRINCIPLES.md](https://github.com/chalkeia/.github/blob/main/PRINCIPLES.md).

## How the pieces fit

```mermaid
flowchart TD
    person[Person] -->|plans and writes the decision sentence| ticket[Ticket with linked decisions]
    ticket --> agent[Any agent, following skills]
    agent -->|calls| tools[Chalkeia tools: Rust binaries]
    person -->|or calls directly| tools
    tools --> change[Change to a repo]
    change --> ci[Continuous integration: budget tests and decision record check]
```

The tools are written in Rust and hold the mechanics. They work with any agent, or with none. The factory runs workflows that each team defines in files and tailors to its own systems. Skills guide the agent inside a session.

## Tools

| Piece | What it does | Status |
|---|---|---|
| Tickets | The record of work and its states. Stands alone. | Planned |
| The factory | The runtime that moves a ticket through its lifecycle, following a workflow file | Planned |
| Skills | What guides the agent inside a session, once a step hands it work | Planned |

## Status

Early. The principles and the first decisions are written. The first tool is being planned.

## License

The writing in the [organization repository](https://github.com/chalkeia/.github), including the principles and decision records, is © 2026 Yianna Kokalas and licensed under [CC BY 4.0](https://github.com/chalkeia/.github/blob/main/LICENSE). You may reuse it with credit. Each tool carries its own license for its code.
