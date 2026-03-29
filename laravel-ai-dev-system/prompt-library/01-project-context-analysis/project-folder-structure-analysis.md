# Project Folder Structure Analysis

## What This Does
AI explains what every folder and file in your Laravel project does and how they fit together. You'll understand the organization and where to put new code.

## How To Use
Copy the prompt below, paste your folder tree output or describe your directory structure, then paste it to your AI.

---

## Prompt

I need to understand my Laravel project's folder structure. Can you explain what each folder does and how they connect?

Here's my directory tree:

[[EXAMPLE:
app/
├── Console/
├── Exceptions/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/
│   └── Resources/
├── Models/
├── Services/
├── Repositories/
├── Events/
├── Listeners/
├── Jobs/
└── Providers/
bootstrap/
config/
database/
├── migrations/
├── seeders/
└── factories/
public/
resources/
├── views/
├── css/
└── js/
routes/
├── api.php
├── web.php
└── console.php
storage/
tests/
]]

**Things I'm confused about:**
[[EXAMPLE: Where does validation logic go? When should I use Services vs Repositories? What's the difference between Models and Services?]]

**Any custom folders or unusual patterns:**
[[EXAMPLE: We have app/Tenants/ for multi-tenant stuff, app/Enums/ for enum classes, app/Actions/ for domain actions]]

Please explain:
1. What each top-level folder does
2. What's inside app/ and why it's organized that way
3. Where different code types belong (validation, business logic, database access, etc.)
4. How HTTP requests flow through the folder structure
5. Best practices for organizing code as we scale

---

## Quick Example

I need to understand my Laravel project's folder structure. Can you explain what each folder does and how they connect?

Here's my directory tree:

```
app/
├── Console/
├── Exceptions/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/
│   └── Resources/
├── Models/
├── Services/
├── Repositories/
├── Events/
├── Listeners/
├── Jobs/
└── Providers/
bootstrap/
config/
database/
├── migrations/
├── seeders/
└── factories/
public/
resources/
├── views/
├── css/
└── js/
routes/
├── api.php
├── web.php
├── console.php
storage/
tests/
vendor/
```

**Things I'm confused about:**
Where does validation logic go? When should I use Services vs Repositories? What's the difference between Models and Services?

**Any custom folders or unusual patterns:**
We have app/Tenants/ for multi-tenant stuff, app/Enums/ for enum classes, app/Actions/ for domain actions.

Please explain:
1. What each top-level folder does
2. What's inside app/ and why it's organized that way
3. Where different code types belong (validation, business logic, database access, etc.)
4. How HTTP requests flow through the folder structure
5. Best practices for organizing code as we scale
