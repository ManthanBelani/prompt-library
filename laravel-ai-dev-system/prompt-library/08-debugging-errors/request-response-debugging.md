# Request-Response Debugging

## What This Does
Describe a broken feature (like "forgot password not sending"). AI traces the request through routes, middleware, controllers, services, database to find where it breaks.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Trace this broken feature across the entire request-response cycle:

**Broken feature:**
[[EXAMPLE: "Forgot Password" email is not being sent. User clicks "Forgot Password", form submits, but no email arrives.]]

**What should happen:**
[[EXAMPLE: User enters email, clicks send, system sends password reset link via email within seconds.]]

**What actually happens:**
[[EXAMPLE: Form submits, page refreshes, no error shown, but email never arrives. Checked spam folder too.]]

**Any partial logs or errors you've seen:**
[[EXAMPLE: No errors in laravel.log. Nothing in storage/logs. Mail driver is configured to use SendGrid.]]

Trace the entire request from route → middleware → controller → service → database → response. Tell me where it's breaking and why.

---

## Quick Example
> "Add to Cart" feature doesn't work. Item should be added but nothing happens.

Trace this broken feature across the entire request-response cycle:

**Broken feature:**
When user clicks "Add to Cart" button, the item should be added to cart and cart count should update. Instead, nothing happens—no error, page just refreshes.

**What should happen:**
POST /cart/items with product_id and quantity, item gets added to database, cart count increments, user sees confirmation.

**What actually happens:**
User clicks button, page refreshes, item never appears in cart. No JavaScript error in browser console. No error message shown.

**Any partial logs or errors you've seen:**
Checked laravel.log - empty around the time of the click. No database records show the item was added. Browser network tab shows POST /cart/items returns 200 OK but response is empty JSON {}.

Trace the entire request from route → middleware → controller → service → database → response. Tell me where it's breaking and why.
