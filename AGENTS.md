# AGENTS.md

Instructions for agent tools that read AGENTS.md (Antigravity, Codex, opencode, Cursor). Claude Code reads CLAUDE.md, which carries the same block.

## Working state

This repository's working state lives in The Curator (project `projects/field-notes`, see
`.curator-project`). Make your first action of every session, before you read code or run
anything, a call to the my-curator MCP tool `get_project_context` with project "field-notes",
and call it again when the user says continue or resume. Follow the agent instructions it
returns: they say how to read the brief and handoff and how to save. If the my-curator
tools are missing, tell the user to open The Curator: Setup › Connect your AI agent.
