# Architecture Upgrade Suggestions

## What This Does
Reviews your current app architecture and suggests upgrades toward modern patterns — introducing service layers, repository patterns, event-driven design, feature-based organization, API versioning, and async processing. Focuses on making code more maintainable and scalable.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to improve the architecture of my app so it's easier to maintain and scale. Here's the current state:

Current architecture:

[[EXAMPLE: describe how your code is organized - e.g. "Controllers in Http/Controllers, Models in Models, some helpers in Helpers, no clear service layer, everything is MVC"]]

Current pain points:

[[EXAMPLE: describe what makes development hard - e.g. "business logic mixed in controllers and models", "hard to reuse code between endpoints", "tight coupling makes testing difficult", "can't easily add new features without touching multiple files"]]

Team size and growth:

[[EXAMPLE: number of developers and growth - e.g. "5 developers now, growing to 15 in 6 months", "team of 1 but expecting to hire soon"]]

What would help most:

[[EXAMPLE: what architectural changes would make biggest difference - e.g. "need to decouple features", "want to add APIs alongside web app", "need to support multiple versions", "want easier testing", "need to scale to handle 10x traffic"]]

Current directory structure:

```
[[EXAMPLE: paste your app/ directory structure or describe it]]
```

Please suggest:
1. Which architectural patterns to adopt (service layer, repositories, events, etc.)
2. Where to start (which pattern first, easiest migration path)
3. How to organize code as you grow (directory structure)
4. How to handle data access (repositories or query patterns)
5. API versioning strategy if relevant
6. Which refactors can happen gradually vs require big changes

---

## Quick Example

> Our Laravel app has grown. Controllers are mixing HTTP concerns with business logic. Models have hundreds of lines. Tests are slow because everything is tightly coupled. We're thinking about adding an API alongside the web app. How should we restructure?

```
Current Architecture:
app/
├─ Http/
│  └─ Controllers/
│     ├─ UserController.php (400 lines)
│     ├─ ProductController.php (350 lines)
│     ├─ OrderController.php (500 lines)
│     └─ ... (20+ more controllers)
├─ Models/
│  ├─ User.php (300 lines, doing too much)
│  ├─ Product.php (200 lines)
│  ├─ Order.php (400 lines)
│  └─ ... (100+ models)
├─ Helpers/ (helpers.php is 2000 lines)
└─ Middleware/

Problems:
- Business logic in controllers and models mixed with persistence
- Hard to reuse code: same logic in web controller and API endpoint
- Models have many responsibilities
- Tests require loading entire database
- Can't add API without duplicating logic
- New developers don't know where to put code
- Hard to decouple features

Needed:
- Clear service layer for business logic
- Ability to run same business logic from multiple interfaces
- Repository pattern for data access
- Event system to decouple features
- Better organization by domain
- Ability to version API independently from web app
```
