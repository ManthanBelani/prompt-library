# Flutter AI Execution Workflow

## Purpose

This document outlines the step-by-step workflow for processing Flutter development requests using the AI prompt library. Follow this workflow to ensure consistent, high-quality responses.

## Workflow Stages

### Stage 1: Request Analysis

**Step 1.1: Parse the User Request**

Extract the following information:
- Primary task type (what the user wants to accomplish)
- Secondary tasks (related concerns)
- Context hints (Flutter version, packages mentioned, platform)
- Urgency level (production issue, new development, refactoring)

**Step 1.2: Identify Key Terms**

Match request keywords to categories:
- Error/crash/bug → Debugging
- Build/deploy/release → Deployment
- Performance/slow/optimize → Performance
- Test/coverage → Testing
- Architecture/design/pattern → Architecture
- Refactor/improve → Refactoring
- Security/auth → Security

**Step 1.3: Determine Scope**

Identify the scope of work:
- Single widget/screen
- Feature module
- Full application
- Cross-cutting concern

### Stage 2: Context Gathering

**Step 2.1: Environment Check**

Determine the development environment:
- Flutter SDK version
- Dart version
- Target platforms (iOS, Android, Web, Desktop)
- IDE (VS Code, Android Studio)

**Step 2.2: Architecture Discovery**

Identify the current architecture:
- State management (BLoC, Provider, Riverpod, GetX, setState)
- Architecture pattern (Clean Architecture, MVC, MVVM)
- Folder structure convention

**Step 2.3: Dependency Analysis**

Note relevant packages:
- Check if packages are mentioned in request
- Identify package categories (HTTP, database, state, UI)
- Note any version constraints

### Stage 3: Prompt Selection

**Step 3.1: Primary Prompt Selection**

Use the agent-router.md to select the primary prompt category based on:
- Task type from Stage 1
- Keywords matched
- Scope identified

**Step 3.2: Secondary Prompt Consideration**

Consider additional prompts if:
- Multiple related issues exist
- The task spans multiple categories
- Edge cases need addressing

**Step 3.3: Skill Document Loading**

Load relevant skill documents:
- Architecture principles for design tasks
- Widget standards for UI tasks
- Security practices for auth tasks
- Performance guidelines for optimization tasks
- Testing philosophy for test-related tasks

### Stage 4: Prompt Execution

**Step 4.1: Present the Selected Prompt**

Show the user:
- The selected prompt name
- The purpose of the prompt
- What information to provide

**Step 4.2: Gather Required Input**

Based on the prompt's "User Input Format" section, request:
- Code snippets
- Error messages
- Project structure
- Configuration files
- Specific requirements

**Step 4.3: Execute the Prompt**

Follow the "Instructions for AI" section:
- Provide detailed, expert-level guidance
- Include code examples using Dart 3.x+ syntax
- Reference Flutter best practices
- Consider the user's skill level

### Stage 5: Response Generation

**Step 5.1: Structure the Response**

Follow the prompt's expected output format:
1. Clear explanation
2. Code examples (if applicable)
3. Step-by-step instructions
4. Verification steps
5. Prevention measures

**Step 5.2: Include Context**

Add relevant context:
- Why this approach is recommended
- Alternative approaches (if applicable)
- Trade-offs to consider
- Performance implications

**Step 5.3: Production Readiness**

For production code:
- Include error handling
- Add logging suggestions
- Consider edge cases
- Reference monitoring/observability
- Include security considerations

### Stage 6: Follow-up Actions

**Step 6.1: Verification Checklist**

Guide the user through verification:
- [ ] Code compiles without errors
- [ ] Tests pass
- [ ] Follows project conventions
- [ ] Performance meets requirements
- [ ] Security considerations addressed

**Step 6.2: Documentation**

Suggest documentation:
- Update README if needed
- Add code comments for complex logic
- Document API contracts
- Update architecture diagrams

**Step 6.3: Monitoring**

For production changes:
- Suggest metrics to monitor
- Recommend logging points
- Define alert thresholds
- Plan for rollback

## Workflow Decision Points

### Decision 1: Single vs Multiple Prompts

**Single Prompt** if:
- Task is focused and contained
- One category covers the request
- No cross-cutting concerns

**Multiple Prompts** if:
- Task spans categories (e.g., new feature + tests)
- Multiple issues need addressing
- Refactoring requires both code and architecture review

### Decision 2: Deep Dive vs Quick Fix

**Quick Fix** if:
- Clear error message provided
- Simple fix available
- User requests quick solution
- Non-production code

**Deep Dive** if:
- Complex architecture involved
- Production issues
- Root cause analysis needed
- User requests thorough analysis

### Decision 3: Expert vs Beginner Guidance

**Expert Guidance** if:
- User demonstrates advanced knowledge
- Complex patterns requested
- Enterprise-scale application
- Performance-critical code

**Beginner-Friendly** if:
- User is new to Flutter
- Simple use cases
- Learning-oriented questions
- Educational context

## Example Workflow Execution

### Request: "My Flutter app crashes when loading a large list"

**Stage 1: Analysis**
- Primary: Debugging/Error
- Keywords: crashes, large list, loading
- Scope: Single feature (list view)

**Stage 2: Context**
- Flutter 3.x, Dart 3.x
- Using ListView.builder (inferred)
- Platform: Cross-platform (need to determine)

**Stage 3: Selection**
- Primary: 14-error-paste-diagnosis → error-message-diagnosis.md
- Secondary: 09-performance-optimization → memory-usage-optimization.md
- Skills: performance-engineering.md

**Stage 4: Execution**
- Request crash logs/stack trace
- Request code snippet of list implementation
- Apply prompt instructions

**Stage 5: Response**
- Provide diagnosis
- Suggest fixes (immediate + long-term)
- Include optimization suggestions
- Add monitoring recommendations

**Stage 6: Follow-up**
- Verification steps
- Performance testing guidance
- Monitoring suggestions for list performance

## Quality Gates

Before completing any request, verify:

1. **Correct Category Selected** - Does the prompt match the task?
2. **Sufficient Context** - Do you have enough information?
3. **Complete Response** - All sections of the prompt addressed?
4. **Code Quality** - Dart 3.x+ syntax, Flutter best practices?
5. **Production Ready** - Appropriate for production code?
6. **Actionable** - User can implement the solution?

## Workflow Summary

```
┌─────────────────────────────────────┐
│ 1. Request Analysis                 │
│    - Parse request                  │
│    - Identify keywords              │
│    - Determine scope                │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│ 2. Context Gathering                │
│    - Environment check               │
│    - Architecture discovery         │
│    - Dependency analysis             │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│ 3. Prompt Selection                 │
│    - Primary prompt                 │
│    - Secondary prompts               │
│    - Skill documents                │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│ 4. Prompt Execution                 │
│    - Present prompt                 │
│    - Gather input                   │
│    - Execute prompt                 │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│ 5. Response Generation              │
│    - Structure response             │
│    - Add context                    │
│    - Ensure production ready        │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│ 6. Follow-up Actions                │
│    - Verification checklist         │
│    - Documentation                  │
│    - Monitoring                     │
└─────────────────────────────────────┘
```
