# Missing Feature Detection

## What This Does
Analyzes your app type and current features, then identifies what you're missing compared to similar successful apps in that category. Prioritizes gaps by user value and implementation effort so you know what to build first.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to know what features my app is missing compared to similar apps. Here's the situation:

Type of app:

[[EXAMPLE: SaaS, marketplace, e-commerce, content platform, internal tool, etc.]]

What it does (one sentence):

[[EXAMPLE: "Project management tool for small teams to track tasks and collaborate"]]

Current features (what users can actually do):

[[EXAMPLE: "Create projects, add tasks, assign tasks to people, add comments on tasks, basic user authentication"]]

Who uses it:

[[EXAMPLE: "Small teams (5-20 people) managing projects, startup project managers, freelancers"]]

What problems it solves:

[[EXAMPLE: "gives teams a central place to track work instead of emails and spreadsheets"]]

Scale:

[[EXAMPLE: "50 users, 3 months old", or "10k users, growing 20% monthly"]]

User feedback or complaints:

[[EXAMPLE: "users asking for mobile support", "can't export data", "need better search", "want to see team activity"]]

Please:
1. List all the features that similar successful apps have
2. Mark which ones you already have
3. Identify what you're missing
4. Tier them by user importance (critical vs nice-to-have)
5. Suggest quick wins (high impact, low effort)
6. Provide a prioritized roadmap for the next 3-4 months

---

## Quick Example

> We built a project management SaaS with projects, tasks, comments, and assignment. We launched 3 months ago with 50 users. Users keep asking for features. What should we build?

```
App Type: Project Management SaaS
What it does: Helps small teams track tasks and collaborate

Current Features:
- Create/edit projects
- Add tasks to projects
- Assign tasks to team members
- Comment on tasks
- Basic user authentication
- Task CRUD operations

Who uses it: Small teams, startup managers, 5-20 person teams
Users: 50 paying customers after 3 months
Scale: Growing 15% monthly

User requests we hear a lot:
- "Where do I see what my whole team is working on?"
- "How do I remember what's due this week?"
- "Can't find tasks from 2 months ago — need search"
- "I want board view like Trello"
- "We need notifications when people comment"
- "Can we attach files to tasks?"
- "I want to work on mobile"

Compare us to Asana, Monday.com, Jira, and ClickUp. What are we missing?
```
