# 💼 Use Cases

Here are practical examples of when to use MCP, skills, or both.

| Scenario | What the LLM needs | Use | Why |
|---|---|---|---|
| Customer CRM update | Access to CRM, permissions, current data | MCP | Needs live external system access |
| Sales customer summary | CRM data + fixed output format | MCP + skill | Needs live data and repeatable format |
| Database inspection | Database connection, commands, results | MCP | Needs live data and tool execution |
| Code debugging | Team checklist, examples, output style | Skill | Needs repeatable process |
| Cluster state check | Live infrastructure data | MCP | Needs real-time system state |
| Compliance report | Rules, examples, fixed format | Skill | Needs consistent methodology |
| Investment analysis | Market data + analysis template | MCP + skill | Needs live data and structured analysis |
| Excel cleanup | Transformation rules and examples | Skill | Needs repeatable instructions |
| On-call incident summary | Incident data + report format | MCP + skill | Needs live data and standard summary |

## Example 1: CRM customer summary

**Prompt**

> Summarize customer `CUST-100` for the sales team.

**Without context engineering**

The LLM may ask for more information or invent a generic summary.

**With MCP**

The MCP server retrieves the customer record from the CRM.

**With a skill**

The skill tells the LLM to return:

1. Customer name
2. Contact information
3. Favorite cookie

**Result**

The LLM can produce a consistent, data-backed summary.

## Example 2: Database inspection

**Prompt**

> Inspect our production database and summarize indexing health.

**With MCP**

The MCP server can run approved read-only commands and return results.

**With a skill**

The skill can define:

- Which commands to run
- What thresholds are unhealthy
- How to format the summary

## Example 3: Code debugging

**Prompt**

> Debug this failing test.

**With a skill**

The skill can include:

- The team's debugging checklist
- Example output
- A script to collect logs
- Rules for what to include in the final answer

## Choosing the right approach

```mermaid
flowchart TD
 A["Identify the task"] --> B{"Does the model need external data?"}
 B -->|Yes| C["Add MCP"]
 B -->|No| D["No MCP needed"]
 C --> E{"Does the model need a repeatable procedure?"}
 D --> E
 E -->|Yes| F["Add skill"]
 E -->|No| G["Use prompt engineering"]
 F --> H["Test with examples"]
 G --> H
```

## Next

[Go to Getting Started](Getting-Started) | [Back to Home](Home)
