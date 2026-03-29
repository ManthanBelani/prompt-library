# Database Error Debugging

## What This Does
Paste a database error with the full SQLSTATE message. AI decodes the error, identifies the problematic query, and gives you the fix.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Diagnose this database error:

**Full SQLSTATE error message:**
[[EXAMPLE: SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry 'john@example.com' for key 'users.email']]

**Database operation being performed:**
[[EXAMPLE: User is updating their profile email address to john@example.com which is already registered by another user.]]

**Relevant model or migration code:**
[[EXAMPLE:
User.php has no validation
users migration has: $table->unique('email');
]]

Decode the error, explain what's wrong, and give me the fix.

---

## Quick Example
> SQLSTATE[23000] when saving user profile because email is already taken.

Diagnose this database error:

**Full SQLSTATE error message:**
SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry 'admin@app.com' for key 'users.email'

**Database operation being performed:**
User submitted the profile edit form with email=admin@app.com, which is already registered. The update() query hit the unique constraint.

**Relevant model or migration code:**
```php
// User model - no email validation before save
public function update(array $data) {
    return $this->model->update($data);
}

// users migration
Schema::create('users', function (Blueprint $table) {
    $table->string('email')->unique();
    $table->timestamps();
});
```

Decode the error, explain what's wrong, and give me the fix.
