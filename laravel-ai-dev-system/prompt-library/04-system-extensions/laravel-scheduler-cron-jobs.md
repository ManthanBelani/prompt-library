# Laravel Scheduler / Cron Jobs

## What This Does
AI sets up scheduled tasks that run automatically on a timer in your Laravel app using the Scheduler. This is how you automate recurring work — without needing manual cron setup.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to set up scheduled tasks in Laravel's Scheduler. Here's what I need:

**Task name:** [[EXAMPLE: Clean Up Old Session Files]]

**What it does:** [[EXAMPLE: Deletes session files older than 30 days, runs a query to clean orphaned job records from the failed_jobs table, and logs how many records were deleted.]]

**How often:** [[EXAMPLE: Every day at 2:00 AM]]

**What it triggers:** [[EXAMPLE: An Artisan command called `sessions:cleanup` that I already have or need you to create]]

**Conditions and constraints:** [[EXAMPLE: Only run in production environment. Skip if a cleanup already ran in the last 24 hours to prevent redundant runs. If it fails, send email to the admin with error details.]]

**Output and logging:** [[EXAMPLE: Log to storage/logs/scheduler.log with timestamp, number of records deleted, and any errors. Also dispatch a SchedulerCompleted notification.]]

Generate the schedule() method code to add to app/Console/Kernel.php with the scheduled task definition and any middleware or conditions. If the Artisan command doesn't exist yet, also generate the command class. Show full code with explanations of what each part does.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need to set up scheduled tasks in Laravel's Scheduler. Here's what I need:

**Task name:** Clean Up Old Session Files

**What it does:** Deletes session files older than 30 days, runs a query to clean orphaned job records from the failed_jobs table, and logs how many records were deleted.

**How often:** Every day at 2:00 AM

**What it triggers:** An Artisan command called `sessions:cleanup` that I already have or need you to create

**Conditions and constraints:** Only run in production environment. Skip if a cleanup already ran in the last 24 hours to prevent redundant runs. If it fails, send email to the admin with error details.

**Output and logging:** Log to storage/logs/scheduler.log with timestamp, number of records deleted, and any errors. Also dispatch a SchedulerCompleted notification.

Generate the schedule() method code to add to app/Console/Kernel.php with the scheduled task definition and any middleware or conditions. If the Artisan command doesn't exist yet, also generate the command class. Show full code with explanations of what each part does.
