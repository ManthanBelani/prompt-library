# Automation Task Creation

## What This Does
AI creates an automated background task that runs on a schedule to maintain system data. The AI generates the command, the scheduler entry, any jobs it dispatches, and the logic to handle failures gracefully.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to create an automated task that runs on a schedule. Here's what I need:

**Automation name:** [[EXAMPLE: Daily Subscription Renewal Processor]]

**What the automation should do:** [[EXAMPLE: Every day at 6:00 AM, check for subscriptions that renew today, charge the customer's payment method, update the subscription end_date to 30 days from now, send renewal confirmation email, and handle failed charges by marking subscription as payment_pending and notifying the customer.]]

**How often it runs:** [[EXAMPLE: Every day at 6:00 AM. Only in production. If it already ran within the last 6 hours, skip this run to prevent duplicates.]]

**Data it processes:** [[EXAMPLE: All subscriptions where renewal_date = today AND status = active. Expected ~500-1000 subscriptions per day.]]

**Side effects and notifications:** [[EXAMPLE: Dispatch RenewalProcessed event for successful renewals. On payment failure, send email and SMS with retry instructions. Email admin daily summary: how many renewed successfully, how many failed, total revenue processed. If more than 10% fail, send critical alert to operations team.]]

**Failure handling:** [[EXAMPLE: If the task crashes, log the error and send Slack alert to #alerts. Retry automatically up to 3 times with exponential backoff. If it still fails, mark subscriptions as needs_manual_review and create a task in the admin dashboard.]]

Generate the Artisan command class, the schedule() entry in Kernel.php, any job classes needed, error handling and logging. Full type hints and docblocks.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need to create an automated task that runs on a schedule. Here's what I need:

**Automation name:** Daily Subscription Renewal Processor

**What the automation should do:** Every day at 6:00 AM, check for subscriptions that renew today, charge the customer's payment method, update the subscription end_date to 30 days from now, send renewal confirmation email, and handle failed charges by marking subscription as payment_pending and notifying the customer.

**How often it runs:** Every day at 6:00 AM. Only in production. If it already ran within the last 6 hours, skip this run to prevent duplicates.

**Data it processes:** All subscriptions where renewal_date = today AND status = active. Expected ~500-1000 subscriptions per day.

**Side effects and notifications:** Dispatch RenewalProcessed event for successful renewals. On payment failure, send email and SMS with retry instructions. Email admin daily summary: how many renewed successfully, how many failed, total revenue processed. If more than 10% fail, send critical alert to operations team.

**Failure handling:** If the task crashes, log the error and send Slack alert to #alerts. Retry automatically up to 3 times with exponential backoff. If it still fails, mark subscriptions as needs_manual_review and create a task in the admin dashboard.

Generate the Artisan command class, the schedule() entry in Kernel.php, any job classes needed, error handling and logging. Full type hints and docblocks.
