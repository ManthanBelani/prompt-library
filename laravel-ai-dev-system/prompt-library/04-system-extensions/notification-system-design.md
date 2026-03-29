# Notification System Design

## What This Does
AI builds a complete Laravel Notification class with multiple channels — email, SMS, database, Slack, etc. When you need to notify users through different communication channels, AI generates the class that handles it all.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a Laravel Notification class to send notifications through multiple channels. Here's what I need:

**Notification name:** [[EXAMPLE: OrderShippedNotification]]

**What triggers it:** [[EXAMPLE: When an order moves to "shipped" status, this notification is sent to the customer through email, SMS, and database notification.]]

**Who receives it:** [[EXAMPLE: The customer who placed the order. Use the order's customer relationship to get the User model.]]

**Channels to use:** [[EXAMPLE: email, sms (via Nexmo/Vonage), and database channel for in-app notifications]]

**Email content:** [[EXAMPLE: Subject: "Your order #12345 has shipped!", Body includes: order number, tracking number, estimated delivery date, link to track shipment, customer service contact]]

**SMS content:** [[EXAMPLE: Short message: "Your order #12345 shipped! Track it: [link]. Questions? Reply HELP or call 1-800-HELP"]]

**Database notification content:** [[EXAMPLE: Data includes: order_id, order_number, tracking_number, estimated_delivery_date, shipment_url for the notification bell icon and in-app display]]

**Special conditions:** [[EXAMPLE: Only send SMS if customer opted into SMS notifications. Always send email and database notification. If tracking number is not available, send notification anyway but note that tracking will be available in 24 hours.]]

Generate the complete Notification class with via() method, toMail() method, toSms() method, toDatabase() method, and handle special conditions. Include the Mailable class if needed. Full type hints and docblocks.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need a Laravel Notification class to send notifications through multiple channels. Here's what I need:

**Notification name:** OrderShippedNotification

**What triggers it:** When an order moves to "shipped" status, this notification is sent to the customer through email, SMS, and database notification.

**Who receives it:** The customer who placed the order. Use the order's customer relationship to get the User model.

**Channels to use:** email, sms (via Nexmo/Vonage), and database channel for in-app notifications

**Email content:** Subject: "Your order #12345 has shipped!", Body includes: order number, tracking number, estimated delivery date, link to track shipment, customer service contact

**SMS content:** Short message: "Your order #12345 shipped! Track it: [link]. Questions? Reply HELP or call 1-800-HELP"

**Database notification content:** Data includes: order_id, order_number, tracking_number, estimated_delivery_date, shipment_url for the notification bell icon and in-app display

**Special conditions:** Only send SMS if customer opted into SMS notifications. Always send email and database notification. If tracking number is not available, send notification anyway but note that tracking will be available in 24 hours.

Generate the complete Notification class with via() method, toMail() method, toSms() method, toDatabase() method, and handle special conditions. Include the Mailable class if needed. Full type hints and docblocks.
