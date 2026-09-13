# 🧠 MCP Servers & Skills Wiki

This wiki explains how to add **custom data** and **repeatable capabilities** to an LLM using **MCP servers** and **skills**.

## The one-paragraph version

An LLM is powerful, but it only answers well when it has the right context. **MCP servers** give the LLM access to live external data and actions. **Skills** give the LLM reusable instructions, formatting rules, examples, and scripts. Together, they turn a general-purpose LLM into a more reliable assistant or agent for your specific workflow.

## Wiki map

| Page | What you will learn |
|---|---|
| [Home](Home) | Start here: the big picture and quick navigation |
| [Prompt vs Context Engineering](Prompt-vs-Context-Engineering) | Why "right context" matters more than just a good prompt |
| [MCP Servers](MCP-Servers) | How MCP connects LLMs and agents to external systems |
| [Skills](Skills) | How skills package repeatable instructions and domain knowledge |
| [MCP vs Skills](MCP-vs-Skills) | How to decide which one to use, or both |
| [Use Cases](Use-Cases) | Practical examples: CRM, databases, code debugging, compliance |
| [Getting Started](Getting-Started) | A simple step-by-step way to build your first MCP or skill |
| [FAQ](FAQ) | Common questions |
| [Glossary](Glossary) | Quick definitions |

## Setup instructions for GitHub Wiki

1. In your GitHub repository, open **Wiki**.
2. Create a page named **Home** and paste the contents of `Home.md`.
3. Create each content page with the exact name shown above.
4. Create the custom files:
   - `_Sidebar.md`
   - `_Footer.md`
   - `_Header.md` _(optional, if your GitHub Wiki version supports it)_
5. Save each file.
6. Check that the sidebar links work. Links should use the page name without `.md`.

## File naming notes

- GitHub Wiki links use the page filename without the `.md` extension.
  - Example: a file named `MCP-Servers.md` is linked as `[MCP Servers](MCP-Servers)`.
- Custom sidebar/footer files are most reliably recognized with the capitalized names shown above.
- If your interface only accepts lowercase custom files, you can rename them to `_sidebar.md`, `_footer.md`, and `_header.md`, but the links to content pages should remain unchanged.

## Diagram support

This wiki uses **Mermaid** diagrams. GitHub Markdown generally renders Mermaid code blocks. If a diagram does not render in your environment, the code is still included for reference.