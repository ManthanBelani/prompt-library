# Database Error Diagnosis

## What This Does
Paste a database/SQLSTATE error and I'll explain what constraint broke it and how to fix it.

## How To Use
Copy the prompt below, paste your database error, then paste it to your AI.

---

## Prompt

Diagnose this database error:

Error: [[EXAMPLE:
SQLSTATE[23503]: Foreign key violation: 7 ERROR:  insert or update on table "posts" violates foreign key constraint "posts_user_id_foreign"
DETAIL:  Key (user_id)=(999) is not present in table "users".
]]

What operation caused it: [[EXAMPLE: Trying to insert a new post with user_id=999]]

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Diagnose this database error:

Error: SQLSTATE[23503]: Foreign key violation: insert or update on table "posts" violates foreign key constraint "posts_user_id_foreign"
DETAIL:  Key (user_id)=(999) is not present in table "users".

What operation caused it: Trying to insert a new post with user_id=999
