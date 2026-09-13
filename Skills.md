# 📦 Skills

A **skill** is a lightweight package that teaches an LLM how to perform a specific task in a repeatable way.

A skill is not an external API connector. It is more like a reusable instruction manual that the model can load when needed.

## Why skills exist

LLMs are non-deterministic. If you ask for the same thing twice, the output may vary.

If your team needs the same format or process every time, a skill helps.

Example:

> The sales team always wants CRM summaries in this format:
> - Customer name
> - Contact information
> - Favorite cookie

A skill can enforce that pattern.

## What a skill can contain

A skill is usually a folder with a main Markdown file plus optional resources.

```mermaid
flowchart TD
 Root["my-skill/"] --> SKILL["SKILL.md"]
 Root --> Refs["references/"]
 Root --> Scripts["scripts/"]
 Root --> Examples["examples/"]
 SKILL --> Meta["name and description"]
 SKILL --> Prompt["step-by-step instructions"]
```

Common contents:

- A name
- A description of when to use it
- The prompt or instructions
- Examples
- Scripts
- Reference files

## Example skill

```markdown
---
name: crm-customer-summary
description: Use when asked to summarize a CRM customer in the sales team's standard format.
---

# CRM Customer Summary

Return exactly these fields in this order:

1. Customer name
2. Contact information
3. Favorite cookie

If a field is missing, write "Unknown".
Do not add extra sections unless explicitly asked.
```

## How skills help

- They can be loaded automatically when relevant
- They keep prompts consistent
- They package domain knowledge
- They can include scripts for deterministic steps
- They are easier to share than long one-off prompts

## When skills are a good fit

Use a skill when you need:

- A repeatable output format
- A standard debugging process
- Compliance checks
- A specific report style
- Reusable instructions with examples or scripts

Examples:

- Clean up Excel documents consistently
- Debug code using the team's checklist
- Format investment data in a standard way
- Run a compliance review using known rules

## Limitations

A skill does not by itself give the LLM live access to external systems.

If the task needs real-time data, you may still need MCP.

## Next

[Go to MCP vs Skills](MCP-vs-Skills) | [Back to Home](Home)
