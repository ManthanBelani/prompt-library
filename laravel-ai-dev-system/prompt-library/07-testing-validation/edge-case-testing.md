# Edge Case Testing

## What This Does
Systematically identifies edge cases and boundary conditions — null inputs, empty collections, maximum values, concurrent operations, permission corner cases — then writes tests for them. Catches subtle bugs that normal testing misses.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to test all the edge cases and boundary conditions for a feature. Here's what I need to cover:

The feature being tested:

[[EXAMPLE: describe the feature - e.g. "User can create tasks, assign to team members, set due date, add tags"]]

Normal/happy path:

[[EXAMPLE: describe how it's typically used - e.g. "Create task with title, description, assignee, due date, add a few tags"]]

Data constraints:

[[EXAMPLE: describe limits and rules - e.g. "title max 255 chars, description optional, assignee must be team member, due date in future, tags max 10 per task"]]

Permission model:

[[EXAMPLE: describe who can do what - e.g. "creator can edit their own tasks, team admin can edit any task, viewer can't edit, can't edit if task assigned to you"]]

Past bugs or edge cases:

[[EXAMPLE: mention issues you've seen - e.g. "we had a bug where creating task with no assignee sometimes failed", "concurrent edits caused data loss", "timezone caused due date off by one day"]]

Tricky scenarios you've noticed:

[[EXAMPLE: describe things that feel fragile - e.g. "updating task while it's being deleted", "very long descriptions sometimes break", "special characters in tags cause issues", "null handling is unclear"]]

Please:
1. Identify all possible edge cases (boundary, null, empty, max, zero, negative)
2. Identify permission edge cases
3. Identify concurrent operation edge cases
4. Identify data type edge cases (special chars, unicode, etc.)
5. Identify temporal edge cases (past dates, expired, timezones)
6. Write tests for all of these
7. Suggest any fixes needed to handle them

---

## Quick Example

> I have a task creation feature. Users create task with title, description, assignee, due date, and tags. Need to test all edge cases to find bugs before users do.

```
Feature: Create Task
Normal input:
- title: "Design homepage mockups" (50 chars)
- description: "Create 3 mockup variations" (50 chars)
- assignee: valid team member ID
- due_date: tomorrow
- tags: ["design", "frontend"] (2 tags)

Edge Cases to Test:
1. Boundary/Length:
   - Title empty string (should fail)
   - Title exactly 255 chars (max)
   - Title 256 chars (over limit)
   - Description empty (should be allowed if optional)
   - Description 10,000 chars (very long)
   - Tags: 0 tags (should be allowed)
   - Tags: 10 tags (max)
   - Tags: 11 tags (over limit)

2. Null/Empty:
   - assignee: null (should be allowed if optional)
   - due_date: null (should be allowed if optional)
   - description: empty string vs. null

3. Special Characters:
   - Title with emoji: "✅ Design homepage"
   - Title with quotes: 'He said "hello"'
   - Title with SQL: "'; DROP TABLE--"
   - Tags with spaces: "UI Design" (should work)
   - Tags with special chars: "c++", "c#"

4. Dates/Time:
   - Due date in past (should fail?)
   - Due date today (should be allowed?)
   - Due date very far future (year 2100)
   - Timezone edge: task created at 11pm, due date next day at 1am in different timezone

5. Permissions:
   - Non-team-member trying to assign to outsider
   - Assigning to deleted team member
   - User with read-only trying to create task
   - Creator trying to assign to themselves

6. Concurrent:
   - Creating task while deleting project
   - Two users creating identical task simultaneously
   - Updating task while another user updates same task

7. Validation:
   - All fields missing (what's the error message?)
   - Some fields at boundaries simultaneously
   - Duplicate tag names: ["design", "Design"] (should deduplicate?)
```
