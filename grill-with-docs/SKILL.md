---
name: grill-with-docs
description: Grilling session that challenges your plan against the existing domain model, sharpens terminology, and updates project memory (cline.md or equivalent) inline as decisions crystallise. Simplified for personal/small projects — no formal CONTEXT.md or ADR files needed. Use when user wants to stress-test a plan against their project's language and documented decisions.
---

<what-to-do>

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

Ask the questions one at a time, waiting for feedback on each question before continuing.

If a question can be answered by exploring the codebase, explore the codebase instead.

</what-to-do>

<supporting-info>

## Domain awareness

During codebase exploration, look for the project's memory file:

- **Primary:** `cline.md` at project root — this is the single source of truth for project context, decisions, and glossary.
- **Fallback:** Any markdown file that serves as project documentation (README, CONTRIBUTING, etc.).

Do NOT create separate CONTEXT.md, ADR files, or docs/adr/ directories. All domain knowledge and decisions live in `cline.md` (or equivalent single file).

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the language already defined in the project memory, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account' — do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible — which is right?"

### Update project memory inline

When a term is resolved or a decision is made, update `cline.md` (or equivalent) right there. Don't batch these up — capture them as they happen.

The project memory file should contain:
- **Glossary** — canonical definitions of domain terms
- **Decisions** — what was decided and why (brief rationale, no formal ADR format)
- **Progress** — what's done, what's next

Keep it concise. No implementation details in the glossary section. Decisions should be brief: "Chose X over Y because Z."

### Apply Karpathy guidelines

After all decisions are resolved, challenge the plan:
- **Surface hidden assumptions** — state what you assumed and ask if it's correct
- **Simplicity check** — "Would a senior engineer say this is overcomplicated?" If yes, propose simplification
- **Surgical changes** — every file change must trace directly to a user decision
- **Verifiable success criteria** — each implementation step must have a clear pass/fail check

Offer to simplify before implementing. Remove any documentation overhead that doesn't serve the project's scale.

</supporting-info>