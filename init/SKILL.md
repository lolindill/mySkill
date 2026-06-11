---
name: init
description: Ultra-low token project onboarding. Read cline.md directly if it exists. NEVER scan other files unless cline.md is missing.
triggers:
  - /init
  - "initialize project"
  - "setup project alignment"
---

# Skill: Hyper-Efficient Project Alignment (/init)

This skill enforces a strict, token-saving initialization protocol. It prioritizes using `cline.md` as the absolute single source of truth to avoid unnecessary file scanning and context bloating.

## 🚫 Critical Token-Saving Constraints
* **DO NOT** use file search, directory listing, or file reading tools on any configurations (e.g., `package.json`, `composer.json`) if `cline.md` already exists.
* **DO NOT** execute recursive directory discovery unless explicitly forced by a missing memory file.
* Minimizing token usage is the highest priority for this task.

## Workflow Execution Steps

### Step 1: Direct Memory Check (Fast Path)
1. Check if `cline.md` exists at the root of the project workspace.
2. **If `cline.md` EXISTS (The Token-Saver Route):**
   * **IMMEDIATELY READ ONLY** `cline.md`.
   * Completely skip Step 2 (Codebase Discovery).
   * Memorize its contents silently.
   * **DO NOT output anything or report back to the user.** Do not explain the project or even confirm that the file has been read. Finish the execution silently.
3. **If `cline.md` DOES NOT EXIST (Fallback Route):**
   * Only then, proceed to Step 2.

### Step 2: Codebase Discovery (Fallback Only)
* *Only executed if `cline.md` is missing.*
* call skill `init-create` instead