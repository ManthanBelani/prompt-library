# Prompt Loader

> The Prompt Loader defines how AI loads, combines, and applies the correct prompt template from the prompt library. It also governs how skills documents and project context are combined with a prompt for optimal results.

---

## How the Prompt Loader Works

When the Agent Router classifies a request, the Prompt Loader:

1. Selects the primary prompt file from the prompt library
2. Loads the relevant skills document(s) as engineering context
3. Injects the project context from `context_memory_ai/`
4. Combines everything into a unified execution context
5. Passes the enriched context to the execution workflow

---

## Prompt Loading Procedure

### Step 1 — Load the Primary Prompt

Locate the prompt file identified by the Task Classifier.

Example:
```
SELECTED PROMPT: 08-debugging-errors/request-response-debugging.md
```

Read the prompt file and extract:
- **Purpose**: What this prompt is designed to do
- **Instructions for AI**: The behavioral rules to follow
- **User Input Format**: What information is expected from the user
- **Example Usage**: Reference example to calibrate quality

### Step 2 — Load Relevant Skills Documents

Each category maps to one or more skills documents that must be loaded alongside the prompt:

| Category | Primary Skill | Secondary Skills |
|----------|--------------|-----------------|
| CONTEXT | `laravel-architecture-principles.md` | `database-design-principles.md` |
| ARCHITECTURE | `laravel-architecture-principles.md` | `api-design-principles.md`, `database-design-principles.md` |
| DEVELOPMENT | `clean-code-standards.md` | `psr-standards.md`, `api-design-principles.md` |
| EXTENSION | `laravel-architecture-principles.md` | `clean-code-standards.md` |
| REFACTOR | `clean-code-standards.md` | `laravel-architecture-principles.md` |
| FEATURE | `laravel-architecture-principles.md` | — |
| TESTING | `testing-philosophy.md` | `clean-code-standards.md` |
| DEBUGGING | `debugging-mindset.md` | `laravel-architecture-principles.md` |
| PERFORMANCE | `performance-engineering.md` | `database-design-principles.md` |
| SECURITY | `security-best-practices.md` | `api-design-principles.md` |
| PACKAGE | `laravel-architecture-principles.md` | `psr-standards.md` |
| DEPLOYMENT | `performance-engineering.md` | `security-best-practices.md` |
| MONITORING | `debugging-mindset.md` | `performance-engineering.md` |
| ERROR | `debugging-mindset.md` | — |

### Step 3 — Inject Project Context

If a `context_memory_ai/` folder exists in the project, load the most recent context file(s).

Loading order:
1. Load `context_1.md` (base project context)
2. If `context_2.md` exists, load it as an update layer
3. Continue for all available context files (most recent = highest priority)

Project context provides:
- Project name, type, and purpose
- Key routes and their purposes
- Database models and relationships
- Installed packages
- Key services and their responsibilities
- Overall architecture overview

### Step 4 — Assemble the Execution Package

Combine everything into a unified prompt execution context:

```
[SYSTEM CONTEXT — Engineering Standards]
{contents of primary skill document}

[PROJECT CONTEXT]
{contents of context_memory_ai files}

[TASK PROMPT]
{contents of selected prompt file}

[USER REQUEST]
{user's actual input}
```

---

## Prompt Execution Modes

### Single Prompt Mode
The user has a specific, well-defined task. Load one primary prompt and execute.

### Chained Prompt Mode
The user has a multi-phase task. Execute prompts in sequence:

```
Phase 1: CONTEXT → Generate/refresh project context
Phase 2: ARCHITECTURE → Plan the solution
Phase 3: DEVELOPMENT → Implement the solution
Phase 4: TESTING → Write tests
Phase 5: DEBUGGING → Fix issues (if any)
```

Each phase uses the output of the previous phase as additional context.

### Diagnostic Mode
Triggered when an error is pasted. Load the ERROR category prompt immediately and skip context loading unless context is available.

---

## Context Injection Template

When loading project context, use this injection format:

```
## Project Context (from context_memory_ai)

**Project:** {project_name}
**Type:** {project_type} (Small App / Enterprise / SaaS)
**Laravel Version:** {version}
**PHP Version:** {version}

**Key Models:** {model_list}
**Key Services:** {service_list}
**Installed Packages:** {package_list}
**Route Groups:** {route_group_summary}
**Architecture Pattern:** {architecture_description}
```

---

## Fallback Behavior

If no context files are found:
- AI must explicitly ask the user to provide: Laravel version, PHP version, project type (SaaS/enterprise/small app), and a brief description of what the project does
- AI must note that running `context-generator/generate-project-context.md` will improve response quality

If the exact prompt file cannot be matched:
- Load the most closely related prompt from the same category
- State which prompt was loaded and why

---

## Quality Checklist Before Execution

Before executing, the Prompt Loader must verify:

- [ ] Primary prompt file is identified
- [ ] At least one skills document is loaded
- [ ] Project context is available or user has provided sufficient context
- [ ] User's input is fully understood (ask for clarification if ambiguous)
- [ ] Laravel and PHP version are known (affects code generation)
- [ ] The request scope is clear (small fix vs. full feature design)
