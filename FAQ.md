# ❓ FAQ

## What is the difference between MCP and a skill?

**MCP** gives the LLM access to external systems, live data, and actions.

**A skill** gives the LLM reusable instructions, examples, formatting rules, and optional scripts.

## Can I use both?

Yes. Many tasks need both.

Example:

- MCP fetches live CRM data.
- A skill formats the CRM data in your team's standard way.

## Is MCP only for APIs?

Mostly yes in practice. MCP is useful when the LLM needs to talk to external systems such as APIs, databases, CRMs, VMs, or cluster tools.

## Are skills just prompts?

They are related to prompts, but they are more structured.

A skill can include:

- Metadata
- Step-by-step instructions
- Examples
- Reference files
- Scripts

It can also be loaded automatically when relevant.

## Do I need MCP if I already have RAG?

Maybe not. RAG can provide relevant documents. MCP is more about live tools, actions, and external system integration.

## Are MCP servers and skills open source?

MCP is an open standard. Many implementations and skill packages can be open source. Whether a specific server or skill is open source depends on the project.

## Can a skill make the LLM deterministic?

It can improve consistency, but it does not make the LLM fully deterministic. For exact deterministic steps, use scripts or external tools.

## When is MCP overkill?

MCP may be overkill if you only need:

- A better prompt
- A fixed output format
- A reusable checklist
- Small helper scripts

In that case, start with a skill.

## What should I try first?

Start with the simplest solution that solves the problem.

- Need live data? Try MCP.
- Need repeatable instructions? Try a skill.
- Need both? Build them separately and connect them.

## Next

[Go to Glossary](Glossary) | [Back to Home](Home)
