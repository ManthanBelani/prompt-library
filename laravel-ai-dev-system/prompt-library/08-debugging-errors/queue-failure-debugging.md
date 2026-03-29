# Queue Failure Debugging

## What This Does
Paste a failed queue job record and exception. AI debugs why it failed and gives you the fix and prevention strategy.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Debug this failing queue job:

**Failed job record from failed_jobs table:**
[[EXAMPLE: Job: SendEmailJob | Exception: GuzzleHttp\Exception\ConnectException: Connection timeout | Payload: email_id=1234, template=welcome | Attempts: 1 | Failed at: 2026-03-17 14:15:23]]

**What the job is supposed to do:**
[[EXAMPLE: Send a welcome email via SendGrid API to newly registered users.]]

**Paste the job class if you have it:**
[[EXAMPLE: app/Jobs/SendEmailJob.php - the handle() method that calls SendGrid API.]]

**How often does it fail:**
[[EXAMPLE: About 30% of jobs fail with connection timeout, 70% succeed. Happens randomly throughout the day.]]

What's causing the failures and how do I fix it so the jobs don't keep failing?

---

## Quick Example
> SendEmailJob fails 30% of the time with connection timeouts.

Debug this failing queue job:

**Failed job record from failed_jobs table:**
Job: App\Jobs\SendEmailJob | Exception: GuzzleHttp\Exception\ConnectException: Connection timeout to api.sendgrid.com | Payload: user_id=5678, email=john@example.com, template=welcome | Attempts: 1 | Failed at: 2026-03-17 14:32:15

**What the job is supposed to do:**
Send welcome emails via SendGrid API to newly registered users. The API call usually takes 1-2 seconds but sometimes times out.

**Paste the job class if you have it:**
```php
class SendEmailJob implements ShouldQueue {
    public function handle() {
        $response = Http::post('https://api.sendgrid.com/v3/mail/send', [
            'personalizations' => [['to' => [['email' => $this->email]]]],
            'from' => ['email' => 'noreply@app.com'],
            'subject' => 'Welcome!',
        ]);
    }
}
```

**How often does it fail:**
Happens randomly - about 25-30% of SendEmailJob failures. Most emails send fine but some get timeout errors.

What's causing the failures and how do I fix it so the jobs don't keep failing?

**PREVENTION:**

Monitor failed jobs and alert:
```php
// Check daily
$failedCount = DB::table('failed_jobs')
    ->where('failed_at', '>', now()->subDay())
    ->count();

if ($failedCount > 10) {
    Alert::send("SendEmailJob failing repeatedly");
}
```

This applies to all queue failure scenarios.
