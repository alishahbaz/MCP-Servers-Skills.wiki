# ⚖️ MCP vs Skills

MCP servers and skills solve different parts of the context engineering problem.

## Short answer

- Use **MCP** when the LLM needs **external data or actions**.
- Use **skills** when the LLM needs **repeatable instructions or domain knowledge**.
- Use **both** when the task needs live data and a repeatable process.

## Comparison table

| Question | MCP server | Skill |
|---|---|---|
| Main purpose | Connect model to external tools and data | Teach model a repeatable method |
| Provides | Live data, API calls, actions | Instructions, examples, scripts, formatting rules |
| Data freshness | Real-time or near real-time | Usually static or bundled knowledge |
| Best for | CRM, databases, VMs, cluster state, APIs | Reports, debug checklists, style, compliance, workflows |
| Complexity | Higher; requires server, auth, permissions | Lower; often just Markdown and optional scripts |
| Example question | "What is the current status of this customer?" | "Summarize this customer in our standard sales format." |

## Decision diagram

```mermaid
flowchart TD
 Start["What is missing from the LLM output?"] --> Q1{"Missing live data or tool access?"}
 Q1 -->|Yes| MCP["Add MCP server"]
 Q1 -->|No| Q2{"Missing repeatable instructions or format?"}
 Q2 -->|Yes| Skill["Add skill"]
 Q2 -->|No| Prompt["Improve prompt"]
 MCP --> Q3{"Still missing repeatable instructions?"}
 Skill --> Q3
 Q3 -->|Yes| Both["Add both MCP and skill"]
 Q3 -->|No| Done["Done"]
```

## Example: CRM task

Task:

> Summarize customer `CUST-100` in our sales format.

What the LLM needs:

| Need | Solution |
|---|---|
| Fetch customer record from CRM | MCP server |
| Return data in sales team format | Skill |
| Use authenticated access | MCP server |
| Follow the same steps every time | Skill |

In this case, the best solution is **MCP + skill**.

## When MCP alone is enough

Use MCP alone when:

- You just need to query a system
- The output format can be inferred
- You do not need a fixed procedure

Example:

> "Show me the current cluster state."

## When a skill alone is enough

Use a skill alone when:

- The data is already provided
- You only need the model to follow a method

Example:

> "Here is this incident log. Summarize it using our on-call report format."

## Key takeaway

MCP extends the LLM's **hands**.  
Skills extend the LLM's **playbook**.
