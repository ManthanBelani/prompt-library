# Queue Job Creation

## What This Does
AI creates a properly structured Laravel queue job with error handling, retries, timeouts, and logging. This is what you dispatch when you need something to run in the background without blocking the user.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a queue job class for a background task. Here's what I need:

**Job name:** [[EXAMPLE: SendOrderConfirmationEmail]]

**What it does:** [[EXAMPLE: Sends an order confirmation email to the customer with order details, items, total, and estimated delivery date. If the email service is down, the job retries. If it fails after all retries, log it and send a Slack alert to the support team.]]

**What data it receives:** [[EXAMPLE: Order ID (will load the Order model with all relationships), customer email address, order details as array (items, total, delivery estimate)]]

**Which queue:** [[EXAMPLE: "emails" queue because we have a separate worker for transactional emails]]

**Retry count:** [[EXAMPLE: 3 times with exponential backoff (5 seconds, 10 seconds, 20 seconds)]]

**Timeout:** [[EXAMPLE: 30 seconds — email sending should be fast]]

**What happens on failure:** [[EXAMPLE: Log the error with order ID to database. Send Slack notification to #support-alerts with order ID and error message. Mark the Order with failed_email_notification flag so support knows to follow up manually.]]

**Dependencies:** [[EXAMPLE: Mail facade for sending, Order model, Slack notification service]]

Generate the complete Job class with __construct() accepting the data needed, handle() method with all logic, failed() callback for failure handling, type hints and docblocks for all properties and methods. Include comments explaining the retry/timeout/failure behavior.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need a queue job class for a background task. Here's what I need:

**Job name:** SendOrderConfirmationEmail

**What it does:** Sends an order confirmation email to the customer with order details, items, total, and estimated delivery date. If the email service is down, the job retries. If it fails after all retries, log it and send a Slack alert to the support team.

**What data it receives:** Order ID (will load the Order model with all relationships), customer email address, order details as array (items, total, delivery estimate)

**Which queue:** "emails" queue because we have a separate worker for transactional emails

**Retry count:** 3 times with exponential backoff (5 seconds, 10 seconds, 20 seconds)

**Timeout:** 30 seconds — email sending should be fast

**What happens on failure:** Log the error with order ID to database. Send Slack notification to #support-alerts with order ID and error message. Mark the Order with failed_email_notification flag so support knows to follow up manually.

**Dependencies:** Mail facade for sending, Order model, Slack notification service

Generate the complete Job class with __construct() accepting the data needed, handle() method with all logic, failed() callback for failure handling, type hints and docblocks for all properties and methods. Include comments explaining the retry/timeout/failure behavior.
