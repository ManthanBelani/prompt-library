# Module Architecture Design

## What This Does
AI designs a self-contained, reusable module that can be dropped into your app — perfect for reviews, comments, ratings, or any subsystem that should stay organized and separate.

## How To Use
Copy the prompt below, describe your module and how it connects to the rest of the app, then paste it to your AI.

---

## Prompt

Design a self-contained module for my app. It should be organized, reusable, and integrate cleanly with existing code.

**Module name and purpose**
[[EXAMPLE: ReviewRating module — lets users review products, leave ratings, see average ratings, admins moderate reviews]]

**What the module does**
[[EXAMPLE:
- Users submit reviews with ratings
- System calculates average rating and distribution
- Admins approve/reject reviews
- Voting on review helpfulness
- Rating filters on product listing
]]

**What it connects to**
[[EXAMPLE: Works with Product model using polymorphic relationship. Uses User model for review authors. Needs notification system integration.]]

**Routes and API design**
[[EXAMPLE: Should have its own routes namespace. API endpoints for CRUD reviews, get ratings/stats, vote on helpfulness.]]

**Special requirements**
[[EXAMPLE: Should be reusable — works with Product, Post, or any reviewable model. Needs soft deletes. Should track who voted.]]

**Patterns to follow**
[[EXAMPLE: We use service layer, events for side effects, and repository pattern. Use those.]]

Please design:
1. Module folder structure
2. All models in the module
3. Service classes and their methods
4. Controllers and routes
5. Configuration file structure
6. Events the module fires
7. Reusable traits for other models
8. Complete API endpoints
9. Authorization policies
10. Integration checklist

---

## Quick Example

Design a self-contained module for my app. It should be organized, reusable, and integrate cleanly with existing code.

**Module name and purpose**
ReviewRating module — lets users review products, leave ratings, see average ratings, admins moderate reviews.

**What the module does**
- Users submit reviews with ratings
- System calculates average rating and distribution
- Admins approve/reject reviews
- Voting on review helpfulness
- Rating filters on product listing

**What it connects to**
Works with Product model using polymorphic relationship. Uses User model for review authors. Needs notification system integration.

**Routes and API design**
Should have its own routes namespace. API endpoints for CRUD reviews, get ratings/stats, vote on helpfulness.

**Special requirements**
Should be reusable — works with Product, Post, or any reviewable model. Needs soft deletes. Should track who voted.

**Patterns to follow**
We use service layer, events for side effects, and repository pattern. Use those.

Please design:
1. Module folder structure
2. All models in the module
3. Service classes and their methods
4. Controllers and routes
5. Configuration file structure
6. Events the module fires
7. Reusable traits for other models
8. Complete API endpoints
9. Authorization policies
10. Integration checklist
