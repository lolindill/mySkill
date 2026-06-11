---
name: init-create
description: Deeply scan the project architecture, dependencies, and configurations to generate a highly detailed cline.md memory file.
triggers:
  - /init-create
  - "create memory"
  - "generate cline.md"
---

# Skill: Deep Project Initialization (/init-create)

This skill is designed to thoroughly investigate the current project workspace and generate a highly detailed `cline.md` blueprint. 

## Workflow Execution Steps

### 1. Deep Environmental Scan
* **Analyze Manifests:** Read `package.json`, `composer.json`, or equivalent manifest files to identify the core framework, database engine, and major dependencies.
* **Analyze Configurations:** Inspect environment setup files (`.env.example`, `docker-compose.yml`, etc.) to understand the infrastructure.
* **Analyze Architecture:** List the contents of main directories (e.g., `app/`, `src/`, `config/`, `database/`) to deduce design patterns (e.g., MVC, Repository Pattern, specialized contexts).

### 2. Generate the Blueprint
* Create (or overwrite) the `cline.md` file at the root directory.
* You MUST populate it with deep, specific details discovered from your investigation. 

---

## Standardized `cline.md` Template

```markdown
# Project Memory Blueprint

## 🚀 Overview & Objectives
*[A 2-3 sentence description detailing the precise purpose of this project and its core domain.]*

## 🛠️ Technology Stack & Environment
- **Backend:** [Specific framework and version, e.g., Laravel 11.x]
- **Frontend:** [Specific stack, e.g., React + Inertia + Tailwind]
- **Database:** [Specific DB engine, e.g., PostgreSQL]
- **Key Dependencies/Tools:** [List 4-6 critical packages driving the logic]

## 📂 Core Architectural Patterns
- **Directory Structure:** [Note significant custom paths or structures]
- **Design Patterns in Use:** [e.g., Services, Repositories, FormRequests]

## 📌 Development Rules & Conventions
- **Naming Conventions:** [e.g., Database columns use snake_case, Controllers use PascalCase]
- **Typing/Validation:** [Note any strict typing rules or validation patterns observed]

## 🔄 Current Progress & Next Steps
- [x] Initial project deep-scan completed and mapped.
- [ ] [Infer the current state or leave a placeholder for the next active task]