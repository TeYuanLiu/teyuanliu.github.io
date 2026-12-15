+++
title = "AI agent"
date = 2026-06-29
updated = 2026-12-15
+++

AI agents are good at repetitive tasks that have huge amount of documentation and data. These tasks usually have a converged solution pattern and can be handled by an AI agent.

## Development loop

{% mermaid() %}
flowchart TB
    clarify-requirements --> design-system
    design-system --> implement-system
    implement-system --> verify-requirement-fulfillment
    verify-requirement-fulfillment -- failure --> design-system
    verify-requirement-fulfillment -- success --> write-tests
    write-tests --> verify-tests
    verify-tests -- failure --> write-tests
    verify-tests -- success --> complete
{% end %}

## GitHub Copilot

GitHub Copilot is an editor-first assistant emphasizes on fast inline autocomplete and GitHub workflow integration.

## Claude Code

Claude Code is an agent-first tool that executes agentic loop to complete given tasks and has two kind of interfaces: Command Line Interface (CLI) and Visual Studio Code (VS Code) extension.

### Agent setting

-   Use `CLAUDE.md` for essential context, e.g., configuring Claude to ask followup questions if a request is unclear.

### Chat

-   Use `@<FILE_NAME>` to include the content of a file in the context.
-   Use `/compact` to compress conversation history.
-   Use `/account` to view token quota.
-   Use `/model` to switch the backend LLM.
-   Use `/plugins` to find and install plugins.

### Skills

-   Use skills for context injection and let Claude decide to load or not.
-   Pick and use only well-tested skills from the public repository as many skills are ineffective and even malicious.
-   Use Anthropic skill-creator skill to build our own skills.

### Hooks

-   Use hooks for event-driven context injection.

### Subagent

-   Use `/agents` to create new agents.

### MCP

-   Use Model Context Protocol (MCP) to let Claude make API calls to web services.

## References
