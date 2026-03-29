# Generate Project Context

> This prompt instructs AI to analyze the current Laravel project and generate structured context snapshot files inside a `context_memory_ai/` folder. These files are loaded at the start of every AI session so the AI always has full project knowledge.

---

## Purpose

Project context files serve as AI's persistent memory of your Laravel application. Without context, AI treats every request as if your project doesn't exist. With context, AI gives precise, project-aware answers every time.

**What this prompt generates:**
- A `context_memory_ai/` folder inside your Laravel project
- Context files (`context_1.md`, `context_2.md`, etc.) each containing a complete project snapshot
- Each file is self-contained and can be pasted into any AI session

---

## Instructions for AI

```
You are a senior Laravel architect. Your task is to analyze the provided Laravel project information and generate a structured context snapshot file.

## Context File Rules

1. Check if a `context_memory_ai/` folder already exists in the project root.
   - If it does NOT exist: create the folder and create `context_1.md`
   - If it DOES exist: check which context files already exist
     - If `context_1.md` exists but `context_2.md` does not: create `context_2.md`
     - If `context_1.md` and `context_2.md` exist but `context_3.md` does not: create `context_3.md`
     - Continue this pattern — NEVER overwrite an existing context file
     - Always create the next available numbered file

2. The new context file must reflect the current state of the project at the time of generation.

3. Include a timestamp and version note at the top of the file.

## What to Include in Each Context File

### Section 1 — Project Summary
- Project name and purpose (what does this application do?)
- Application type: Small App / Enterprise / SaaS / Internal Tool / API-only
- Laravel version
- PHP version
- Primary audience (admin panel, customer-facing, B2B, developer API)

### Section 2 — Architecture Overview
- Application structure: MVC / Service Layer / Repository Pattern / DDD Modules
- Multi-tenancy: yes/no — describe tenant model if yes
- Authentication: Breeze / Jetstream / Fortify / Custom / Sanctum / Passport
- Frontend: Blade / Livewire / Inertia+Vue / Inertia+React / API-only / Mix of these
- Queue driver: sync / database / Redis / SQS
- Cache driver: file / Redis / Memcached / database
- Session driver: file / Redis / database / cookie

### Section 3 — Routes Overview
List all route groups and their purpose:
```
GET    /                          → Public landing or dashboard
POST   /login                     → Authentication
GET    /dashboard                 → Authenticated user dashboard
GET    /api/v1/orders             → Order listing (API)
POST   /api/v1/orders             → Create order (API)
GET    /admin/users               → User management (Admin)
```
Include approximate count of total routes.

### Section 4 — Database Models
List all Eloquent models with:
- Model name
- Table name
- Key relationships (BelongsTo, HasMany, BelongsToMany)
- Uses SoftDeletes: yes/no
- Key attributes (fillable fields summary)

Format:
```
User            → users              HasMany: Orders, Invoices, Addresses
Order           → orders             BelongsTo: User; HasMany: OrderItems; SoftDeletes: yes
OrderItem       → order_items        BelongsTo: Order, Product
Product         → products           HasMany: OrderItems, ProductImages; SoftDeletes: yes
```

### Section 5 — Key Services
List the main service classes and what they do:
```
UserService         → Registration, profile management, account suspension
OrderService        → Order creation, status updates, cancellation logic
InvoiceService      → Invoice generation, PDF export, payment recording
NotificationService → Email and SMS notification dispatch
```

### Section 6 — Installed Packages
List all key Composer packages (from composer.json):
```
laravel/sanctum          → API token authentication
spatie/laravel-permission → Role and permission management
barryvdh/laravel-dompdf  → PDF generation
spatie/laravel-media-library → File and media management
laravel/horizon          → Queue monitoring
sentry/sentry-laravel    → Error monitoring
```

### Section 7 — Queue Jobs
List key queue jobs and what they process:
```
SendWelcomeEmailJob      → Sends welcome email to new users (default queue)
ProcessOrderJob          → Handles order fulfillment workflow (high queue)
GenerateInvoicePdfJob    → Creates invoice PDF and notifies user (default queue)
CleanupExpiredTokensJob  → Scheduled daily cleanup (low queue)
```

### Section 8 — Events and Listeners
List key events and their listeners:
```
UserRegistered       → SendWelcomeEmail, CreateDefaultSettings, NotifyAdminSlack
OrderPlaced          → ProcessOrderJob, SendOrderConfirmation, DeductInventory
InvoicePaid          → SendReceiptEmail, UpdateSubscriptionStatus
```

### Section 9 — Known Issues or Technical Debt
List any known issues, areas of concern, or technical debt:
```
- UserController is 450 lines — needs service extraction
- Payment integration uses deprecated package (version 1.x)
- Several N+1 queries in the order listing endpoint
- No test coverage for the billing module
```

### Section 10 — Development Notes for AI
Free-form notes to help AI give better responses:
```
- This is a multi-tenant SaaS — every query must be scoped to the current tenant
- The billing module uses Stripe and is the most critical part of the system
- Admin users bypass most authorization policies — be careful when suggesting policy changes
- The project uses custom middleware for API versioning
```

---

## User Input Format

Provide the following information to generate a context file. You can paste as much or as little as you have — AI will make reasonable inferences for anything missing.

```
[PROJECT NAME]:
[PROJECT TYPE]: (SaaS / Enterprise / Small App / Internal Tool / API)
[LARAVEL VERSION]:
[PHP VERSION]:
[BRIEF DESCRIPTION]: (What does this application do?)

[PASTE OR DESCRIBE YOUR FOLDER STRUCTURE]:

[PASTE YOUR ROUTES OR DESCRIBE ROUTE GROUPS]:

[PASTE YOUR MODELS LIST OR DESCRIBE KEY MODELS]:

[PASTE YOUR composer.json REQUIRE SECTION]:

[DESCRIBE YOUR KEY SERVICES]:

[DESCRIBE ANY KNOWN ISSUES OR IMPORTANT NOTES]:
```

---

## Example Usage

**User Input:**
```
[PROJECT NAME]: TeamFlow
[PROJECT TYPE]: SaaS
[LARAVEL VERSION]: 11.x
[PHP VERSION]: 8.3
[BRIEF DESCRIPTION]: A project management SaaS for small teams. Users can create workspaces, invite members, manage projects and tasks, track time, and generate reports.

[FOLDER STRUCTURE]:
app/
  Http/Controllers/ (AuthController, ProjectController, TaskController, TeamController)
  Models/ (User, Workspace, Project, Task, TimeEntry, Invitation)
  Services/ (ProjectService, TaskService, InvitationService, BillingService)
  Jobs/ (SendInvitationJob, GenerateReportJob, ProcessBillingJob)
  Events/ (UserJoinedWorkspace, TaskCompleted, SubscriptionRenewed)

[KEY PACKAGES]:
laravel/sanctum, spatie/laravel-permission, laravel/cashier, spatie/laravel-media-library, laravel/horizon

[KNOWN ISSUES]:
- Invitation email sometimes fails silently
- Report generation times out on large workspaces
```

**Generated Context File (`context_memory_ai/context_1.md`):**

```markdown
# TeamFlow — AI Context Snapshot
Generated: 2024-01-15 | Version: context_1

## Project Summary
TeamFlow is a multi-tenant project management SaaS for small teams.
- Type: SaaS (Multi-tenant)
- Laravel: 11.x | PHP: 8.3
- Auth: Sanctum (API tokens for mobile/SPA)
- Frontend: Inertia.js + Vue 3

## Architecture Overview
...
[full structured context]
...
```

---

## Important Rules

- **Never overwrite existing context files** — always create the next available number
- **Mark the generation date** at the top of every context file
- **Note what changed** if this is context_2.md or later (what was updated since last context)
- **Keep files under 500 lines** — if there is too much information, split across multiple files
- **Context files are read by AI, not humans** — use structured, parseable format over prose
```
