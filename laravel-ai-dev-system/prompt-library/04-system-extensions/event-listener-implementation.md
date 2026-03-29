# Event & Listener Implementation

## What This Does
AI builds a Laravel Event and Listener pair for decoupled side effects and notifications. When something happens in your app, the event triggers multiple listeners to do related work without coupling everything together.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to implement an Event and its Listeners for decoupled side effects. Here's what I need:

**Event name:** [[EXAMPLE: UserSubscriptionCreated]]

**What triggers the event:** [[EXAMPLE: When a user successfully subscribes to a plan, the subscription is saved to the database and the event is fired immediately after.]]

**Event data passed:** [[EXAMPLE: User object with all relationships, Subscription object with plan details, the subscription start date, the plan name and features included]]

**Listeners that should respond:** [[EXAMPLE:
- SendSubscriptionConfirmationEmail — sends welcome email with plan details
- CreateInitialInvoice — creates the first invoice for the subscription
- NotifyAdminsOfHighValueSubscription — if subscription is over $500/month, notify admins
- LogSubscriptionMetrics — track in analytics platform
- UpdateUserFeatureFlags — update the user's feature access based on plan
]]

**Which listeners to queue:** [[EXAMPLE: SendSubscriptionConfirmationEmail and CreateInitialInvoice should be queued, the others run synchronously]]

**Error handling:** [[EXAMPLE: If any listener fails, the event still completes and other listeners still run. Log failures to the logger with listener name and error. For critical listeners like CreateInitialInvoice, also send Slack alert to #alerts.]]

Generate the Event class and all Listener classes. Type hints, docblocks, proper imports. Show which listeners are queued using Queueable trait.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need to implement an Event and its Listeners for decoupled side effects. Here's what I need:

**Event name:** UserSubscriptionCreated

**What triggers the event:** When a user successfully subscribes to a plan, the subscription is saved to the database and the event is fired immediately after.

**Event data passed:** User object with all relationships, Subscription object with plan details, the subscription start date, the plan name and features included

**Listeners that should respond:**
- SendSubscriptionConfirmationEmail — sends welcome email with plan details
- CreateInitialInvoice — creates the first invoice for the subscription
- NotifyAdminsOfHighValueSubscription — if subscription is over $500/month, notify admins
- LogSubscriptionMetrics — track in analytics platform
- UpdateUserFeatureFlags — update the user's feature access based on plan

**Which listeners to queue:** SendSubscriptionConfirmationEmail and CreateInitialInvoice should be queued, the others run synchronously

**Error handling:** If any listener fails, the event still completes and other listeners still run. Log failures to the logger with listener name and error. For critical listeners like CreateInitialInvoice, also send Slack alert to #alerts.

Generate the Event class and all Listener classes. Type hints, docblocks, proper imports. Show which listeners are queued using Queueable trait.
