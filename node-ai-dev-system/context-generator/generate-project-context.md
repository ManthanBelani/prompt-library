# Node.js Project Context Generator

## Purpose

This document provides the framework for generating comprehensive context about a Node.js project.

## Context Generation Steps

### Step 1: Project Overview

**1.1 Basic Information**

- **Project Name**: From package.json
- **Node.js Version**: Check engines field
- **Package Manager**: npm, yarn, or pnpm
- **Framework**: Express, Fastify, NestJS, Koa

**1.2 Project Structure**

```
src/
├── controllers/
├── services/
├── models/
├── repositories/
├── middleware/
├── routes/
├── utils/
├── config/
└── index.js
```

### Step 2: Dependencies Analysis

**2.1 Key Dependencies**

- Web framework
- Database ORM
- Authentication
- Validation
- Logging
- Testing

**2.2 Dev Dependencies**

- Testing frameworks
- Linting (ESLint)
- Type checking (TypeScript)
- Build tools

### Step 3: Architecture Pattern

- MVC
- Clean Architecture
- Domain-Driven Design
- Microservices

### Step 4: API Structure

- RESTful
- GraphQL
- WebSocket

## Context Template

```markdown
## Project: [Project Name]

### Basic Info
- Node Version: [X.X.X]
- Package Manager: [npm/yarn/pnpm]
- Framework: [Express/Fastify/NestJS]
- TypeScript: [Yes/No]

### Dependencies
- Web: [express/fastify]
- Database: [mongoose/prisma/sequelize]
- Auth: [passport/jwt]

### Architecture
- Pattern: [MVC/Clean Architecture]
- API: [REST/GraphQL]

### Testing
- Framework: [Jest/Mocha]
- Coverage: [%]
```

## Generating Context

### Key Files to Analyze

1. package.json - Dependencies and scripts
2. index.js/app.js - Entry point
3. routes/ - API routes
4. config/ - Configuration

### Questions to Ask

1. What is the main framework?
2. What databases are used?
3. What is the authentication method?
4. What testing framework is used?
