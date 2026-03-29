# Log File Debug Analysis

## What This Does
Paste Laravel log entries from storage/logs/laravel.log. AI finds error patterns, root causes, and fixes.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Analyze these Laravel log entries and find the root cause:

**Log entries from storage/logs/laravel.log:**
[[EXAMPLE:
[2026-03-17 14:32:11] laravel.ERROR: SQLSTATE[HY000]: General error: 2013 Lost connection to MySQL server during query {"sql":"SELECT * FROM `users` WHERE `email` = ?","bindings":["john@example.com"]}
[2026-03-17 14:32:25] laravel.ERROR: SQLSTATE[HY000]: General error: 2013 Lost connection to MySQL server {"sql":"UPDATE `sessions` SET `payload` = ? WHERE `id` = ?"}
[2026-03-17 14:32:40] laravel.ERROR: SQLSTATE[HY000]: General error: 2006 MySQL server has gone away
[2026-03-17 14:33:15] laravel.INFO: Database connection pool: 45/50 active connections
]]

**What feature was being used when this happened:**
[[EXAMPLE: User login flows during our peak traffic window (2-3 PM). Started happening suddenly around 2:30 PM.]]

**When it started:**
[[EXAMPLE: After deploying a new user authentication flow that does extra profile lookups. First occurred 2 hours after deployment.]]

Look for patterns in the logs, identify the root cause, and explain what's going wrong and how to fix it.

---

## Quick Example
> Database connection pool exhausting during peak traffic.

Analyze these Laravel log entries and find the root cause:

**Log entries from storage/logs/laravel.log:**
[2026-03-17 14:32:11] laravel.ERROR: SQLSTATE[HY000]: General error: 2013 Lost connection to MySQL server during query {"sql":"SELECT * FROM `orders` WHERE `user_id` = ? AND `status` != ?","bindings":[1234,"cancelled"]}
[2026-03-17 14:32:11] laravel.ERROR: SQLSTATE[HY000]: General error: 2013 Lost connection to MySQL server {"sql":"SELECT COUNT(*) FROM `order_items` WHERE `order_id` = ?","bindings":[5678]}
[2026-03-17 14:32:25] laravel.ERROR: SQLSTATE[HY000]: General error: 2013 Lost connection to MySQL server {"sql":"UPDATE `user_sessions` SET `last_activity` = ? WHERE `user_id` = ?","bindings":["2026-03-17 14:32:20",1234]}
[2026-03-17 14:32:40] laravel.ERROR: SQLSTATE[HY000]: General error: 2006 MySQL server has gone away
[2026-03-17 14:33:15] laravel.INFO: Database connection pool: 48/50 active connections
[2026-03-17 14:33:45] laravel.WARNING: Multiple connection timeouts, pool nearly exhausted

**What feature was being used when this happened:**
User checkout flow on the e-commerce site. Happens every day between 2-3 PM when most users are shopping.

**When it started:**
After we added real-time inventory checks to the order summary page. The new code queries inventory for every item on every page load without caching.

Look for patterns in the logs, identify the root cause, and explain what's going wrong and how to fix it.
