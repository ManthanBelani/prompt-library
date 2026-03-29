# Project Full Context Analysis

## Purpose

Use this prompt when you need to understand an existing Node.js application comprehensively.

## Instructions for AI

1. Analyze package.json to understand dependencies
2. Examine the folder structure
3. Identify the framework used (Express, Fastify, NestJS)
4. Review the routing system
5. Identify database connections
6. Map out authentication flow
7. Note any middleware used
8. Review error handling approach
9. Check for testing setup

## User Input Format

- Node.js version:
- Framework used:
- Main dependencies:
- Architecture pattern:
- Main features:

## Example Usage

**Request:** "I'm taking over a Node.js Express project. How do I understand the codebase?"

**AI Response:**

### Project Analysis

1. **Dependencies**: Express, Mongoose, JWT, Joi
2. **Structure**: MVC pattern
3. **Database**: MongoDB
4. **Auth**: JWT tokens

### Key Files to Review
- package.json
- app.js / index.js
- routes/
- controllers/
- models/

### Next Steps
1. Run `npm install`
2. Check environment variables
3. Review API routes
4. Set up local database
