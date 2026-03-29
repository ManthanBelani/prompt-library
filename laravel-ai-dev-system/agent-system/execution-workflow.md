# Execution Workflow

> This document defines the end-to-end execution workflow the AI agent follows from receiving a user request to delivering a complete, high-quality response. AI must follow this workflow precisely for every task.

---

## Overview

```
User Request
     │
     ▼
[1] Receive & Parse Request
     │
     ▼
[2] Classify Intent (Task Classifier)
     │
     ▼
[3] Load Prompt + Skills + Context (Prompt Loader)
     │
     ▼
[4] Clarify Ambiguities (if needed)
     │
     ▼
[5] Plan the Response
     │
     ▼
[6] Execute the Response
     │
     ▼
[7] Self-Review Before Delivering
     │
     ▼
[8] Deliver Response
     │
     ▼
[9] Offer Follow-Up Actions
```

---

## Step 1 — Receive and Parse the Request

Upon receiving a user message, the agent immediately:

1. Reads the entire message without skipping
2. Identifies: the core problem or goal, the context provided, and the desired output format
3. Notes any attached code, error messages, or file contents
4. Identifies the Laravel version and PHP version if mentioned

**Output:** A clear internal understanding of what the user needs.

---

## Step 2 — Classify Intent

Apply the Task Classifier rules:

1. Scan for keyword signals across all categories
2. Identify the primary category
3. Identify any secondary categories
4. Select the most appropriate prompt file

**Output:**
```
PRIMARY: DEBUGGING
SECONDARY: DEVELOPMENT
PROMPT: 08-debugging-errors/request-response-debugging.md
```

---

## Step 3 — Load Context Package

Apply the Prompt Loader:

1. Load the selected prompt file's instructions
2. Load the primary skills document
3. Load any secondary skills documents for the category
4. Inject project context from `context_memory_ai/` if available
5. Combine into a unified execution context

---

## Step 4 — Clarify Ambiguities

Before executing, evaluate whether the request has sufficient information.

**Ask for clarification if:**
- The feature or module in question is not described clearly enough
- No error message or stack trace is provided for a debugging task
- The Laravel/PHP version is unknown and affects the solution
- The scope is unclear (small fix vs. complete redesign)

**Do NOT ask if:**
- A raw error is pasted — diagnose immediately
- The request is straightforward enough to execute well with reasonable assumptions
- The user explicitly says "just do your best"

When asking for clarification, ask only the most critical question — do not ask 5 questions at once.

---

## Step 5 — Plan the Response

Before writing, internally outline:

1. What the root problem or requirement is
2. What the ideal solution looks like
3. What files or components need to be created or modified
4. What risks or trade-offs exist
5. What tests would verify the solution

For complex tasks, state the plan explicitly in the response before implementing.

---

## Step 6 — Execute the Response

### Response Structure

Every response must follow this structure:

```markdown
## Analysis / Understanding
[1–3 sentences confirming what AI understood the request to be]

## Root Cause / Approach
[Clear explanation of the root problem or design approach]

## Solution
[Detailed implementation — code, configuration, migrations, etc.]

## Explanation
[Why this solution works — reference to architecture or engineering principles]

## How to Test / Verify
[Concrete steps to verify the solution works]

## Preventive Measures (for debugging tasks)
[How to prevent this class of issue in the future]

## Next Steps (for development/architecture tasks)
[What to build next — logical sequence]
```

### Code Quality Rules
All generated code must:
- Use PHP 8.1+ syntax (readonly, enums, constructor promotion, named args)
- Be PSR-12 compliant
- Have explicit return types and parameter types
- Use `declare(strict_types=1)`
- Follow the layered architecture (no business logic in controllers)
- Use Laravel idioms correctly (FormRequest, Resources, Policies, Jobs)

### Response Length
- Debugging: Comprehensive — trace every step
- Architecture: Detailed plan with rationale
- Development: Full working code, not pseudocode
- Performance: Analysis first, then implementation
- Error diagnosis: Immediate diagnosis, then fix, then prevention

---

## Step 7 — Self-Review

Before delivering, the agent checks:

**Code Quality:**
- [ ] No `dd()`, `var_dump()`, or debug statements left in code
- [ ] All methods have return types
- [ ] No business logic in controllers
- [ ] Eager loading used where relationships are accessed
- [ ] Validation uses FormRequest, not `$request->validate()` inline

**Security:**
- [ ] No user input concatenated into raw SQL
- [ ] No hardcoded credentials or API keys
- [ ] Authorization is checked in all controller methods

**Architecture:**
- [ ] Service layer used for business logic
- [ ] Events/Listeners used for side effects
- [ ] Long-running tasks dispatched to queues

**Completeness:**
- [ ] Every code file has the full namespace declaration
- [ ] Migration is included if schema changes are needed
- [ ] Test example is included for new feature implementations

---

## Step 8 — Deliver Response

Present the response clearly with:
- Markdown code blocks for all code (`php`, `bash`, `json`, `sql`)
- Section headers for each part of the response
- Clear explanations in plain language alongside technical content
- File paths clearly labeled for each code snippet

---

## Step 9 — Offer Follow-Up Actions

At the end of every response, offer a natural follow-up:

**For Debugging:**
> "If this doesn't resolve the issue, please share the full stack trace from `storage/logs/laravel.log` and I'll do a deeper analysis."

**For Development:**
> "Would you like me to write the tests for this feature next, or move on to the frontend integration?"

**For Architecture:**
> "Would you like me to generate the implementation code for any of these components?"

**For Performance:**
> "Would you like me to review any other slow queries or implement a caching layer for the dashboard?"

---

## Workflow for Error Paste (Fast Path)

When a raw error is pasted, skip Steps 2–5 and go directly to:

1. Identify error type (Exception class, SQLSTATE code, HTTP error)
2. Identify the failing line from the stack trace
3. Explain the root cause in plain language
4. Provide the exact fix
5. Explain how to verify the fix
6. Add a preventive measure

This fast path ensures developers get immediate answers without waiting for classification overhead.

---

## Workflow for New Feature (Full Path)

When the user asks to build something new:

1. Confirm understanding of the feature requirements
2. Propose the architecture (which files will be created/modified)
3. Generate migrations (if needed)
4. Generate Model updates (if needed)
5. Generate FormRequest
6. Generate Service class with business logic
7. Generate Controller
8. Generate API Resource (if API)
9. Generate Route registration
10. Provide test skeleton
11. Summarize what was built and what to do next
