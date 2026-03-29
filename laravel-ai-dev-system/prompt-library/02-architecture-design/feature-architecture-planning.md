# Feature Architecture Planning

## What This Does
Before you write code, AI designs the complete feature architecture — which files to create, database schema, models, services, controllers, events, and background jobs.

## How To Use
Copy the prompt below, describe your feature clearly, then paste it to your AI.

---

## Prompt

I'm building a new feature. Before I code anything, design the complete architecture so I know what to create.

**Feature description**
[[EXAMPLE: Users can create tasks, assign them to team members, set due dates, and track completion. Tasks belong to projects. Team members get notifications when assigned.]]

**Key requirements**
[[EXAMPLE:
- Users create/edit/delete tasks
- Assign to team members
- Track status (open, in progress, done)
- Due dates and reminders
- Notify assignees
- Show in dashboard
]]

**Existing features it connects to**
[[EXAMPLE: We already have User, Team, Project models. We have NotificationService. We use events for side effects decoupling.]]

**Constraints and scale**
[[EXAMPLE: Small app with 500 users max. Performance isn't critical yet. Follow our existing service layer pattern.]]

**How it integrates**
[[EXAMPLE: Needs to show in project dashboard. Needs to send notifications. Needs to audit log all changes.]]

Please design:
1. All new models and database tables
2. Model relationships and foreign keys
3. Service classes and their methods
4. Controller actions and routes
5. API endpoint design
6. FormRequest validation classes
7. Events that should fire
8. Background jobs to queue
9. Caching strategy (if needed)
10. Step-by-step implementation checklist

---

## Quick Example

I'm building a new feature. Before I code anything, design the complete architecture so I know what to create.

**Feature description**
Users can create tasks, assign them to team members, set due dates, and track completion. Tasks belong to projects. Team members get notifications when assigned.

**Key requirements**
- Users create/edit/delete tasks
- Assign to team members
- Track status (open, in progress, done)
- Due dates and reminders
- Notify assignees
- Show in dashboard

**Existing features it connects to**
We already have User, Team, Project models. We have NotificationService. We use events for side effects decoupling.

**Constraints and scale**
Small app with 500 users max. Performance isn't critical yet. Follow our existing service layer pattern.

**How it integrates**
Needs to show in project dashboard. Needs to send notifications. Needs to audit log all changes.

Please design:
1. All new models and database tables
2. Model relationships and foreign keys
3. Service classes and their methods
4. Controller actions and routes
5. API endpoint design
6. FormRequest validation classes
7. Events that should fire
8. Background jobs to queue
9. Caching strategy (if needed)
10. Step-by-step implementation checklist
