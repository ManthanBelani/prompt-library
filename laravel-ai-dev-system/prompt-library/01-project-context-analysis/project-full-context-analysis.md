# Project Full Context Analysis

## What This Does
Paste your entire project overview and AI will generate a complete map of your codebase architecture — models, routes, services, packages, how everything fits together.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a complete architecture overview of my Laravel project. Here's everything about it:

**Project Name & Type:** [[EXAMPLE: E-commerce platform with admin dashboard and mobile API]]

**What It Does:** [[EXAMPLE: Lets customers browse products, manage orders, and track shipments. Admins manage inventory and process refunds.]]

**Tech Stack:**
- Laravel version: [[EXAMPLE: 11.0]]
- PHP version: [[EXAMPLE: 8.2]]
- Database: [[EXAMPLE: PostgreSQL 15]]
- Authentication: [[EXAMPLE: JWT tokens for API, session-based for web]]
- Queue system: [[EXAMPLE: Redis with Horizon]]
- Caching: [[EXAMPLE: Redis]]

**Main Folders & What They Contain:**
[[EXAMPLE:
- app/Models: Product, Order, Customer, Shipment, Refund
- app/Services: OrderService, PaymentService, InventoryService, ShipmentService
- app/Http/Controllers: ProductController, OrderController, AdminController
- app/Jobs: ProcessPayment, SendOrderConfirmation, UpdateInventory
- app/Events: OrderCreated, PaymentProcessed, ShipmentDispatched
- app/Listeners: SendOrderEmail, UpdateInventoryOnOrder, NotifyAdmins
]]

**Authentication & Authorization:**
[[EXAMPLE: JWT for API endpoints, role-based access control with three roles: admin, customer, support_agent]]

**Key Integrations:**
[[EXAMPLE: Stripe for payments, Shopify for inventory sync, SendGrid for emails, Twilio for SMS notifications]]

**Current Issues or Concerns:**
[[EXAMPLE: Performance is degrading during peak hours. We suspect the OrderService is doing too much. Also unsure if our event/listener pattern is correct.]]

Walk me through: What are the main domains in my app? How do they talk to each other? What's working well and what looks problematic?

---

## Quick Example

I need a complete architecture overview of my Laravel project. Here's everything about it:

**Project Name & Type:** SaaS CRM platform for sales teams

**What It Does:** Lets teams manage leads, opportunities, accounts, and run email campaigns. Built as a multi-tenant system where each company has isolated data.

**Tech Stack:**
- Laravel version: 11.0
- PHP version: 8.2
- Database: PostgreSQL 15
- Authentication: Laravel Breeze with multi-tenant isolation
- Queue system: Redis with Horizon
- Caching: Redis with cluster setup

**Main Folders & What They Contain:**
- app/Models: Account, Contact, Lead, Opportunity, Deal, Campaign, CampaignEmail, User, Team
- app/Services: LeadScoringService, OpportunityService, CampaignService, EmailService, ReportingService
- app/Http/Controllers: LeadController, OpportunityController, AccountController, CampaignController, ReportController
- app/Jobs: SendCampaignEmails, RecalculateLeadScore, GenerateReport, SyncExternalData
- app/Events: LeadCreated, OpportunityWon, OpportunityClosed, CampaignLaunched, EmailBounced
- app/Listeners: CreateFollowUpTask, SendSlackNotification, UpdateLeadScore, UpdateCampaignMetrics, LogActivityFeed
- app/Tenants: Middleware and helpers for multi-tenant isolation
- database/migrations: 45 migrations for all tables

**Authentication & Authorization:**
JWT for API, session-based for web. Role-based access with Owner, Manager, Representative, and Analyst roles. Each role has different permissions on opportunities and reports.

**Key Integrations:**
Stripe for billing, Twilio for SMS, Gmail/Office365 for email sync, Slack for team notifications, HubSpot for lead enrichment, Clearbit for company data, webhooks to third-party analytics.

**Current Issues or Concerns:**
Campaigns are slow when sending to 50k+ contacts. The EventListener pattern is firing synchronously and blocking. We also suspect N+1 queries in the reporting dashboard. Multi-tenant isolation has had a few permission edge cases.

Walk me through: What are the main domains in my app? How do they talk to each other? What's working well and what looks problematic?
