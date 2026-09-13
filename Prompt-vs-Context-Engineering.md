# 🎯 Prompt Engineering vs Context Engineering

An LLM is like a very general-purpose prediction engine. It has seen many books, articles, code samples, and conversations, but it does not automatically know your private systems, preferences, or exact formatting rules.

The quality of the answer depends heavily on the context you provide.

## Prompt engineering

Prompt engineering is the practice of writing a clear task for the LLM.

Example prompt:

> What is the history of Red Hat?

This is useful, but it is only the starting point.

## Context engineering

Context engineering is the practice of giving the LLM all the information it needs to answer well.

For a question like:

> How do we inspect our specific database?

The right context may include:

- The database type and version
- The team's standard commands
- Required output format
- Access rules and permissions
- Data returned from a live inspection tool

## Diagram

```mermaid
flowchart LR
 P["Prompt<br/>Ask the question"] --> CW["Context Window"]
 F["Formatting rules"] --> CW
 D["Domain knowledge<br/>for example, a skill"] --> CW
 L["Live data or tool response<br/>for example, through MCP"] --> CW
 CW --> A["Better answer"]
```

## Why this matters

A simple prompt may produce a generic answer. A well-engineered context can produce an answer that matches your team's exact workflow.

| Prompt engineering | Context engineering |
|---|---|
| Focus: wording the task | Focus: supplying the right information |
| Example: "Summarize the customer." | Example: include customer format, CRM data, team rules, and scripts |
| Useful for: one-off questions | Useful for: agents, production workflows, repeatable tasks |

## Next

[Go to MCP Servers](MCP-Servers) | [Back to Home](Home)