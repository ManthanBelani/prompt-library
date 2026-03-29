# Background Data Processing

## What This Does
AI designs background data processing pipelines for large datasets using Laravel jobs and batches. When you have huge volumes of data to process, AI generates the jobs, chunking strategy, and batch logic to handle it without timeouts or memory issues.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to design a background data processing pipeline for a large task. Here's what I need:

**Data processing task:** [[EXAMPLE: Import 50,000 user records from a CSV file into the database, validate each record, deduplicate by email, and send a welcome email to each new user.]]

**Volume of data:** [[EXAMPLE: 50,000 records initially, but the system grows by 5,000 new records per week]]

**Processing per record:** [[EXAMPLE: Parse CSV row, validate email/name/phone, check if user already exists by email, create user if new, hash password, send welcome email]]

**Success and failure tracking:** [[EXAMPLE: Track how many users imported successfully, how many skipped (duplicates), how many failed validation. Email summary report to admin. If a batch fails, retry that batch up to 3 times, then mark as failed and alert support.]]

**Performance constraints:** [[EXAMPLE: Process in chunks of 100 records per job. Use the database queue. Run the jobs during off-peak hours (night). If a job takes longer than 60 seconds, log it. Each job should use < 100MB memory.]]

**Output and reporting:** [[EXAMPLE: After all jobs complete, create an ImportReport record with stats. Send email to admin with summary: total imported, total skipped, total failed, time taken. Create a dashboard view showing import history and stats.]]

Generate the Job class for processing chunks, the Batch dispatch logic, the query to chunk the data, error handling with retries, and the reporting code. Full type hints and proper exception handling.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need to design a background data processing pipeline for a large task. Here's what I need:

**Data processing task:** Import 50,000 user records from a CSV file into the database, validate each record, deduplicate by email, and send a welcome email to each new user.

**Volume of data:** 50,000 records initially, but the system grows by 5,000 new records per week

**Processing per record:** Parse CSV row, validate email/name/phone, check if user already exists by email, create user if new, hash password, send welcome email

**Success and failure tracking:** Track how many users imported successfully, how many skipped (duplicates), how many failed validation. Email summary report to admin. If a batch fails, retry that batch up to 3 times, then mark as failed and alert support.

**Performance constraints:** Process in chunks of 100 records per job. Use the database queue. Run the jobs during off-peak hours (night). If a job takes longer than 60 seconds, log it. Each job should use < 100MB memory.

**Output and reporting:** After all jobs complete, create an ImportReport record with stats. Send email to admin with summary: total imported, total skipped, total failed, time taken. Create a dashboard view showing import history and stats.

Generate the Job class for processing chunks, the Batch dispatch logic, the query to chunk the data, error handling with retries, and the reporting code. Full type hints and proper exception handling.
