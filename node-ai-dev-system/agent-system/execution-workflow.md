# Node.js AI Execution Workflow

## Purpose

This document outlines the step-by-step workflow for processing Node.js development requests using the AI prompt library.

## Workflow Stages

### Stage 1: Request Analysis

**Step 1.1: Parse the User Request**

Extract the following information:
- Primary task type (what the user wants to accomplish)
- Secondary tasks (related concerns)
- Context hints (Node.js version, packages mentioned, platform)
- Urgency level (production issue, new development, refactoring)

**Step 1.2: Identify Key Terms**

Match request keywords to categories:
- Error/crash/bug → Debugging
- Deploy/release/docker → Deployment
- Performance/slow/optimize → Performance
- Test/coverage/jest → Testing
- Architecture/design/pattern → Architecture
- Refactor/improve → Refactoring
- Security/auth → Security

### Stage 2: Context Gathering

**Step 2.1: Environment Check**

Determine the development environment:
- Node.js version
- Package manager (npm, yarn, pnpm)
- Framework (Express, Fastify, NestJS, Koa)
- TypeScript or JavaScript

**Step 2.2: Architecture Discovery**

Identify the current architecture:
- MVC pattern
- Clean Architecture
- Microservices
- Event-driven
- Serverless

**Step 2.3: Dependency Analysis**

Note relevant packages:
- Web framework (express, fastify, nestjs)
- Database (mongoose, prisma, sequelize)
- Authentication (passport, jsonwebtoken)
- Testing (jest, mocha, supertest)

### Stage 3: Prompt Selection

**Step 3.1: Primary Prompt Selection**

Use the agent-router.md to select the primary prompt category.

**Step 3.2: Secondary Prompt Consideration**

Consider additional prompts if:
- Task spans multiple categories
- Multiple issues need addressing

**Step 3.3: Skill Document Loading**

Load relevant skill documents:
- Node.js architecture principles
- Express/Fastify patterns
- Security best practices
- Performance engineering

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
- package.json
- Configuration files

**Step 4.3: Execute the Prompt**

Follow the "Instructions for AI" section:
- Provide detailed, expert-level guidance
- Include code examples using Node.js 18+
- Reference best practices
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
- [ ] Code runs without errors
- [ ] Tests pass
- [ ] Follows project conventions
- [ ] Performance meets requirements
- [ ] Security considerations addressed

**Step 6.2: Documentation**

Suggest documentation:
- Update README if needed
- Add code comments for complex logic
- Document API contracts

## Example Workflow Execution

### Request: "My Express API is slow when fetching users"

**Stage 1: Analysis**
- Primary: Performance
- Keywords: slow, API, users
- Scope: Single endpoint

**Stage 2: Context**
- Express.js with Mongoose
- MongoDB database
- Node.js 18

**Stage 3: Selection**
- Primary: 09-performance-optimization → database-query-optimization.md
- Secondary: 09-performance-optimization → caching-strategy.md
- Skills: performance-engineering.md

**Stage 4: Execution**
- Request database query code
- Ask about data size
- Apply prompt instructions

**Stage 5: Response**
- Provide diagnosis
- Suggest indexing
- Add caching layer
- Include monitoring

**Stage 6: Follow-up**
- Verification steps
- Performance testing guidance
- APM integration suggestions
