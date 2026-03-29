# FormRequest Validation Design

## What This Does
AI writes a complete Laravel FormRequest with all validation rules and authorization logic. This is your form or API input validation — built correctly with custom rules, conditional validation, and proper error messages.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a complete FormRequest class with validation and authorization. Here's what I need:

**What is being validated:** [[EXAMPLE: An invoice creation form submitted via API by authenticated users. They can only create invoices for clients they own.]]

**Request class name:** [[EXAMPLE: StoreInvoiceRequest]]

**Fields and validation rules:** [[EXAMPLE:
- client_id: required, integer, exists:clients,id
- invoice_date: required, date, cannot be in the future
- due_date: required, date, must be after invoice_date
- items: required, array, min 1 item
- items.*.product_id: required, integer, exists:products,id
- items.*.quantity: required, integer, min 1, max 1000
- items.*.unit_price: required, numeric, min 0.01
- discount_percent: nullable, numeric, between 0 and 100
- tax_rate: required, numeric, between 0 and 50
- notes: nullable, string, max 1000
]]

**Authorization logic:** [[EXAMPLE: User must be authenticated. User must be the owner of the specified client. Admins can create invoices for any client.]]

**Conditional validation:** [[EXAMPLE: If discount_percent is provided, it must not make subtotal negative. If invoice_date is in the past, only admins can create the invoice.]]

**Custom error messages:** [[EXAMPLE: client_id: "You can only create invoices for your own clients." invoice_date: "Invoice date cannot be in the future." due_date: "Due date must be after the invoice date."]]

Generate the complete FormRequest class with authorize() method, rules() method, messages() method, and any custom validation methods needed. Full docblocks and proper formatting.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need a complete FormRequest class with validation and authorization. Here's what I need:

**What is being validated:** An invoice creation form submitted via API by authenticated users. They can only create invoices for clients they own.

**Request class name:** StoreInvoiceRequest

**Fields and validation rules:**
- client_id: required, integer, exists:clients,id
- invoice_date: required, date, cannot be in the future
- due_date: required, date, must be after invoice_date
- items: required, array, min 1 item
- items.*.product_id: required, integer, exists:products,id
- items.*.quantity: required, integer, min 1, max 1000
- items.*.unit_price: required, numeric, min 0.01
- discount_percent: nullable, numeric, between 0 and 100
- tax_rate: required, numeric, between 0 and 50
- notes: nullable, string, max 1000

**Authorization logic:** User must be authenticated. User must be the owner of the specified client. Admins can create invoices for any client.

**Conditional validation:** If discount_percent is provided, it must not make subtotal negative. If invoice_date is in the past, only admins can create the invoice.

**Custom error messages:** client_id: "You can only create invoices for your own clients." invoice_date: "Invoice date cannot be in the future." due_date: "Due date must be after the invoice date."

Generate the complete FormRequest class with authorize() method, rules() method, messages() method, and any custom validation methods needed. Full docblocks and proper formatting.
