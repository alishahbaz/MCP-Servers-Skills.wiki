# 🔌 MCP Servers

**MCP**, or **Model Context Protocol**, is a standardized way for an LLM or AI agent to talk to external systems.

Instead of pasting API documentation, tokens, and ad-hoc instructions into the prompt, you use an MCP server to expose clean, structured tools and data.

## What MCP does

- Abstracts external APIs into an LLM-friendly format
- Helps manage authentication and scoped permissions
- Allows the LLM to request specific data or actions
- Sends the result back into the LLM context window
- Works across many AI tools and IDEs

## Why not just paste API docs and tokens?

You could say:

> Here is our CRM API documentation, token, and schema. Update this customer. Do not make mistakes.

This is risky and brittle.

MCP gives the model a safer interface:

- The model does not need to know every raw API detail.
- The server can enforce permissions.
- The server can translate the request into the correct HTTP call.
- The response can be formatted consistently.

## How MCP works

```mermaid
sequenceDiagram
 participant U as User or Agent
 participant L as LLM
 participant M as MCP Server
 participant S as External Service
 U->>L: Request task
 L->>M: Structured tool call or JSON request
 M->>S: Authenticated API request
 S-->>M: API response
 M-->>L: Normalized data
 L-->>U: Final answer or action
```

## Example: CRM lookup

Suppose an agent needs customer information from a CRM.

The LLM may generate a structured request such as:

```json
{
  "tool": "crm.get_customer",
  "arguments": {
    "customer_id": "CUST-100"
  }
}
```

The MCP server then:

1. Validates the request
2. Checks permissions
3. Calls the CRM API, for example a `GET` or `POST` request
4. Returns the customer data in a usable format

## Permissions

MCP servers can help control access.

Examples:

- Read-only access to a database
- Read-write access to a CRM record
- Access only to a specific customer account
- Time-limited or scoped token

This is important when building agents that can take actions.

## When MCP is a good fit

Use MCP when the LLM needs:

- Real-time data
- Access to private systems
- The ability to call tools
- Controlled permissions
- Integration with external APIs

Examples:

- "What VMs am I currently running?"
- "What is the state of our cluster?"
- "What is the current status of this customer?"
- "Inspect this database and summarize the indexes."

## Limitations

MCP is powerful, but it is not always the simplest solution.

If you only need:

- A repeatable writing style
- A standard report format
- A set of instructions
- Small helper scripts

A skill may be lighter and easier to maintain.

## Next

[Go to Skills](Skills) | [Back to Home](Home)