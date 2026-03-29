# Event & Listener Architecture

## What This Does
AI designs an event-driven system so side effects stay decoupled from core logic. You'll know which events to fire, which listeners to create, whether to queue them, and how to handle failures.

## How To Use
Copy the prompt below, describe a feature and its side effects, then paste it to your AI.

---

## Prompt

Design an event-driven system for a feature. I want side effects decoupled and handled cleanly with listeners.

**Feature that triggers events**
[[EXAMPLE: User registration. When a user signs up, many things need to happen.]]

**All side effects that should occur**
[[EXAMPLE:
- Send welcome email
- Create default workspace
- Log signup event
- Notify admins of new user
- Add to mailing list
- Grant trial period
- Record analytics
]]

**Which side effects need to be instant vs queued**
[[EXAMPLE:
- Create workspace: instant (user needs it immediately)
- Send email: can be queued
- Log event: can be queued
- Notify admin: can be queued with delay
]]

**Other related events in the app**
[[EXAMPLE: Also have UserEmailVerified, UserSubscribed events that have their own listeners.]]

**Conditional listeners**
[[EXAMPLE: Some listeners should only run if conditions are met (e.g., admin notification only for premium signups).]]

Please design:
1. All events that fire in this flow
2. For each event: what data it carries
3. For each event: all listeners that respond
4. For each listener: sync or queued
5. Retry and failure handling strategy
6. Event registration in EventServiceProvider
7. Listener code for each listener
8. How to dispatch events from controllers/services
9. Testing strategy for events
10. How to monitor and debug events

---

## Quick Example

Design an event-driven system for a feature. I want side effects decoupled and handled cleanly with listeners.

**Feature that triggers events**
User registration. When a user signs up, many things need to happen.

**All side effects that should occur**
- Send welcome email
- Create default workspace
- Log signup event
- Notify admins of new user
- Add to mailing list
- Grant trial period
- Record analytics

**Which side effects need to be instant vs queued**
- Create workspace: instant (user needs it immediately)
- Send email: can be queued
- Log event: can be queued
- Notify admin: can be queued with delay

**Other related events in the app**
Also have UserEmailVerified, UserSubscribed events that have their own listeners.

**Conditional listeners**
Some listeners should only run if conditions are met (e.g., admin notification only for premium signups).

Please design:
1. All events that fire in this flow
2. For each event: what data it carries
3. For each event: all listeners that respond
4. For each listener: sync or queued
5. Retry and failure handling strategy
6. Event registration in EventServiceProvider
7. Listener code for each listener
8. How to dispatch events from controllers/services
9. Testing strategy for events
10. How to monitor and debug events
