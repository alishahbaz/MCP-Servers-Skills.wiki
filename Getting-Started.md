# 🚀 Getting Started

Use this page to build your first MCP server, skill, or both.

## Step 1: Pick one small task

Do not start with "build an AI agent for everything."

Choose one task with a clear expected output.

Good examples:

- Summarize a CRM customer in a fixed format
- Inspect a database and produce a report
- Debug a test failure using the team's checklist
- Summarize a cluster state

## Step 2: Identify the context gap

Ask:

1. What data does the LLM not have?
2. What format is missing?
3. What rules must always be followed?
4. Does the task require an external action?

| Answer | Likely solution |
|---|---|
| The LLM needs live data | MCP |
| The LLM needs a repeatable method | Skill |
| The LLM needs both | MCP + skill |
| The LLM only needs clearer wording | Better prompt |

## Step 3: If you need MCP, start read-only

For safety, begin with a read-only MCP server.

Examples:

- Read customer records
- Read VM list
- Read cluster state
- Run read-only database queries

Add write permissions later only when needed.

## Step 4: If you need a skill, write the instructions

Create a folder:

```
my-first-skill/
  SKILL.md
  examples/
  scripts/
```

Add a simple `SKILL.md`:

```markdown
---
name: my-first-skill
description: Use when ...
---

# My First Skill

Steps:
1. Do this
2. Do that
3. Return the result in this format
```

## Step 5: Test with three examples

Test the LLM with at least three realistic examples:

- A normal case
- A missing-data case
- An edge case

Check:

- Does the output match the required format?
- Does it use the correct data?
- Does it avoid making up missing information?

## Step 6: Add permissions and guardrails

For MCP:

- Use scoped tokens
- Avoid broad admin access
- Separate read and write tools
- Log tool calls

For skills:

- Add examples
- Add explicit fallback instructions
- Include scripts for deterministic steps when useful

## Simple starter checklist

- [ ] I chose one small task
- [ ] I know what context is missing
- [ ] I decided between MCP, skill, or both
- [ ] I started with read-only access if using MCP
- [ ] I wrote a skill if a repeatable format is needed
- [ ] I tested three examples
- [ ] I added permissions and guardrails

## Not covered yet

This wiki focuses on MCP servers and skills.

You can also build agents using CLIs, but that is a separate topic.

## Next

[Go to FAQ](FAQ) | [Back to Home](Home)
