---
name: update
description: Wrap up the session by assessing completed work, analyzing changes, and synchronizing the current project state into cline.md.
triggers:
  - /update
  - "end session"
  - "update project state"
  - "session wrap up"
---

# Skill: Project State Synchronization (/update)

This skill executes a clean closing routine at the end of a session. It prevents context drift by capturing all changes made during the conversation and writing them as a persistent record into `cline.md`.

## Workflow Execution Steps

### 1. Activity & Artifact Review
* Analyze the chat history, executed commands, and modified files in this session.
* Use git commands (e.g., `git status`, `git diff --stat`) if available to identify precisely which components, migrations, controllers, or configurations were created or altered.

### 2. State Synchronization (`cline.md`)
* Read the current `cline.md` file from the project root.
* Update the relevant sections without destroying the foundational technical stack information:
  * **Architectural Decisions:** If new architectural patterns, database columns, or validation rules were established during this session, log them under the rules/conventions section.
  * **Current Progress & Next Steps:** 
    * Mark completed tasks from the previous list as checked `[x]`.
    * Append newly discovered issues, technical debt, or planned features as unchecked `[ ]` next steps.

### 3. Verification
* Write the updated content back to `cline.md`.
* Ensure the formatting remains clean, readable, and highly structured.

---

## Response Output Protocol
Upon executing the `/update` process, provide a structured confirmation containing:
1. **Summary of Work:** A concise list of what was achieved or modified during this session.
2. **File State:** Confirmation that `cline.md` has been updated and saved.
3. **Next Session Handover:** A 1-2 sentence brief outlining exactly where the next session should pick up, so Master can hand this off smoothly.