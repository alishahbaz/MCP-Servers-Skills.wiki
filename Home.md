# 🏠 Home: MCP Servers & Skills

If you want to improve an LLM's answers, you usually need to give it better **context**. This wiki focuses on two practical ways to do that:

- **MCP servers** — connect the LLM to external data sources and tools.
- **Skills** — package repeatable instructions, formatting rules, examples, and scripts.

## The big picture

```mermaid
flowchart LR
 A["User or Agent"] --> B["LLM"]
 M["MCP Server"] -->|live data and actions| B
 S["Skill"] -->|instructions and domain knowledge| B
 B --> C["More accurate and consistent output"]
```

## One-minute explanation

| Concept | Plain-English meaning | Best for |
|---|---|---|
| Prompt engineering | Writing a clear task for the LLM | One-off questions and simple tasks |
| Context engineering | Supplying the information the LLM needs to answer well | Reliable, production-grade behavior |
| MCP server | A standard way for the LLM to call external tools and data sources | Live data, APIs, databases, VMs, CRM, cluster state |
| Skill | A folder of instructions and resources the LLM can load when needed | Repeatable procedures, formatting, domain knowledge, scripts |

## When to use what

```mermaid
flowchart TD
 Start["Need better LLM output?"] --> Q1{"Does it need live data or an external action?"}
 Q1 -->|Yes| MCP["Use an MCP server"]
 Q1 -->|No| Q2{"Does it need a repeatable procedure?"}
 Q2 -->|Yes| Skill["Use a skill"]
 Q2 -->|No| Prompt["Use prompt engineering"]
 MCP --> Q3{"Does it also need repeatable instructions?"}
 Skill --> Q3
 Q3 -->|Yes| Both["Use MCP plus a skill"]
 Q3 -->|No| Done["Use the simplest option"]
```

## Start here

1. [Prompt vs Context Engineering](Prompt-vs-Context-Engineering)
2. [MCP Servers](MCP-Servers)
3. [Skills](Skills)
4. [MCP vs Skills](MCP-vs-Skills)
5. [Getting Started](Getting-Started)

## Key takeaway

MCP solves **data and action access**. Skills solve **repeatable knowledge and procedure**. Many real AI agents use both.