# Business Logic Separation

## What This Does
Finds business logic scattered across controllers, models, and routes, then consolidates it into a proper service layer where it belongs. Makes code testable, reusable, and decoupled from HTTP concerns.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I have business logic scattered all over my codebase and I need to extract it into proper services.

Here's what I'm working with:

[[EXAMPLE: describe your models and controllers involved - e.g. "Models: User, Payment, Invoice. Controller: PaymentController. The payment flow is currently spread across them."]]

The business process is:

[[EXAMPLE: step-by-step description of what should happen - e.g. "User submits payment → validate amount → charge credit card via Stripe → create Invoice record → update User balance → send email notification → log to audit trail"]]

Currently the code is scattered like this:

[[EXAMPLE: paste snippets from controller/model or describe location - e.g. "validation is in the controller, charging is done in a model method, invoice creation is split between two controllers, email is sent from model observer"]]

I'd like you to:
1. Identify all the business logic and where it's currently hiding
2. Create a service class (or refactor existing ones) to own it all
3. Show me what the models and controllers should look like after
4. Consolidate any duplicated logic
5. Identify side effects that should be events instead

---

## Quick Example

> I've got subscription upgrade logic spread across a SubscriptionController and partially duplicated in a scheduled command. Let me extract it all into a single service.

```php
Currently I have:

Model: Subscription, Plan, Invoice
Controllers: SubscriptionController (handles web requests)
Commands: UpdateSubscriptionsCommand (runs on a schedule)

The upgrade flow:
- User clicks upgrade button
- App validates the new plan exists
- Creates an Invoice for the upgrade
- Updates the Subscription plan
- Sends confirmation email
- Logs the change to audit trail

Right now it's messy:
- SubscriptionController@upgrade has the invoice + subscription update inline
- The email is sent from a model observer (hard to follow)
- UpdateSubscriptionsCommand duplicates some of this logic without the email/logging
- Audit logging is scattered in different places

Here's the controller code:

<?php

namespace App\Http\Controllers;

use App\Models\Subscription;
use App\Models\Plan;
use Illuminate\Http\Request;

class SubscriptionController extends Controller
{
    public function upgrade(Request $request, Subscription $subscription)
    {
        $newPlan = Plan::findOrFail($request->input('plan_id'));

        // Business logic mixed in
        Invoice::create([
            'subscription_id' => $subscription->id,
            'plan_id' => $newPlan->id,
            'amount' => $newPlan->price,
        ]);

        $subscription->update(['plan_id' => $newPlan->id]);

        // Side effect hardcoded
        \Mail::to($subscription->user)->send(
            new UpgradeConfirmationMail($subscription, $newPlan)
        );

        return response()->json(['success' => true]);
    }
}

?>

And the command duplicates part of it:

<?php

namespace App\Console\Commands;

use App\Models\Subscription;
use Illuminate\Console\Command;

class UpdateSubscriptionsCommand extends Command
{
    public function handle()
    {
        $upgradable = Subscription::where('auto_upgrade', true)->get();

        foreach ($upgradable as $subscription) {
            $newPlan = $subscription->user->getEligiblePlan();

            // Duplicated logic without email
            Invoice::create([
                'subscription_id' => $subscription->id,
                'plan_id' => $newPlan->id,
                'amount' => $newPlan->price,
            ]);

            $subscription->update(['plan_id' => $newPlan->id]);

            $this->info("Upgraded {$subscription->user->email}");
        }
    }
}

?>

Extract all this into a SubscriptionService, make the controller and command both use it, and move emails to an event listener.
```
