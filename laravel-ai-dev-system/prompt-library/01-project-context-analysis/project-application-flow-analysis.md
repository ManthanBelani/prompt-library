# Project Application Flow Analysis

## What This Does
AI traces a complete user action from start to finish — through routes, middleware, controllers, services, models, database, everything. Perfect for understanding complex features or finding performance problems.

## How To Use
Copy the prompt below, describe a user action you want to trace, then paste it to your AI.

---

## Prompt

Trace exactly what happens when a user does something in my app. Show me the complete flow from action to response.

**The user action to trace**
[[EXAMPLE: User logs in with email and password]]

**Starting HTTP request**
[[EXAMPLE: POST /api/auth/login with email and password in the body]]

**Expected result**
[[EXAMPLE: Response with user data and authentication token]]

**Related code locations**
[[EXAMPLE:
- AuthController@login
- AuthService::authenticate()
- LoginRequest validation
- Middleware: auth:sanctum, throttle:60,1
- Models: User
]]

**Performance concerns**
[[EXAMPLE: Is this endpoint slow? Are there N+1 queries? What could be cached?]]

**Side effects that should happen**
[[EXAMPLE: Update last_login_at timestamp, fire UserLoggedIn event, queue welcome email, log to audit trail]]

Please trace and show me:
1. Exact HTTP request format and headers
2. Every middleware that runs (in order)
3. Request validation — what's checked and how
4. Controller logic step by step
5. Services called and what they do
6. All database queries that execute
7. Any events fired and who listens to them
8. Any background jobs queued
9. Exact HTTP response with headers
10. Performance analysis — what's slow, what could be optimized

---

## Quick Example

Trace exactly what happens when a user does something in my app. Show me the complete flow from action to response.

**The user action to trace**
User logs in with email and password

**Starting HTTP request**
POST /api/auth/login with email and password in the body

**Expected result**
Response with user data and authentication token

**Related code locations**
- AuthController@login
- AuthService::authenticate()
- LoginRequest validation
- Middleware: auth:sanctum, throttle:60,1
- Models: User

**Performance concerns**
Is this endpoint slow? Are there N+1 queries? What could be cached?

**Side effects that should happen**
Update last_login_at timestamp, fire UserLoggedIn event, queue welcome email, log to audit trail.

Please trace and show me:
1. Exact HTTP request format and headers
2. Every middleware that runs (in order)
3. Request validation — what's checked and how
4. Controller logic step by step
5. Services called and what they do
6. All database queries that execute
7. Any events fired and who listens to them
8. Any background jobs queued
9. Exact HTTP response with headers
10. Performance analysis — what's slow, what could be optimized
