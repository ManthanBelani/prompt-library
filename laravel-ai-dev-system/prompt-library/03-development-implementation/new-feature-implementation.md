# New Feature Implementation

## What This Does
You describe a new feature you need built and the AI generates the complete implementation — migration, model, FormRequest, service, controller, routes, and API resource. Full stack, ready to test.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to build a new feature for my Laravel app. Here's what it needs to do:

[[EXAMPLE: Users should be able to create and manage subscription plans. They set the name, price, billing cycle (monthly/yearly), and feature limits. Other users can subscribe to these plans and their access is automatically restricted based on the plan limits.]]

Here's what it connects to:

[[EXAMPLE: User model already exists, and I have a Feature model that tracks which features are available in the system.]]

This is [[EXAMPLE: an API feature with a web dashboard too]], so I need both the API endpoints and the web routes.

Business rules to follow:

[[EXAMPLE: When a user subscribes to a plan, don't allow them to downgrade to a lower-priced plan. Plan prices can't be changed after creation. If a plan is deleted, all subscribers get moved to a free plan automatically.]]

Build me the complete implementation: database migration, model with relationships, FormRequest for validation, service class with the core logic, controller, routes, and API resource. Make the controller thin and put all the business logic in the service.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need to build a new feature for my Laravel app. Here's what it needs to do:

Users should be able to create tiered subscription plans with different price points and feature access. Plan creators set the name, monthly price, annual price, and select which features are included. When users subscribe, their account gets locked to that plan's feature set. If they want to switch plans, they can upgrade anytime, but downgrades require a 30-day wait.

Here's what it connects to:

I already have User, Feature, and Subscription models. The User model has a subscriptions() relationship, and Feature has a pivot table that tracks which features belong to which plans.

This is an API feature with an admin web dashboard, so I need both REST endpoints and the web routes.

Business rules to follow:

Plan prices are locked after creation and cannot be edited. Upgrades happen immediately and are prorated. Downgrades are queued for 30 days from now and can be cancelled. If a plan is deleted, all subscribers automatically move to the free plan. A user can only have one active subscription at a time.

Build me the complete implementation: database migration, model with relationships, FormRequest for validation, service class with the core logic, controller, routes, and API resource. Make the controller thin and put all the business logic in the service.
