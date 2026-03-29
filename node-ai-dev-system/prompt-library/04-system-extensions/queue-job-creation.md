# Queue Job Creation

## Purpose

Use this prompt to implement background job queues in Node.js.

## Instructions for AI

1. Analyze job requirements
2. Choose queue solution (Bull, Redis)
3. Implement job processor
4. Add error handling
5. Set up monitoring

## User Input Format

- Job type:
- Queue solution:
- Processing requirements:

## Example Usage

**Request:** "I need to send emails in the background using Bull"

**AI Response:**

### Bull Queue Setup

```javascript
const Queue = require('bull');
const emailQueue = new Queue('email', 'redis://redis:6379');

// Producer
async function sendWelcomeEmail(user) {
  await emailQueue.add({
    to: user.email,
    subject: 'Welcome!',
    template: 'welcome'
  });
}

// Consumer
emailQueue.process(async (job) => {
  const { to, subject, template } = job.data;
  await sendEmail(to, subject, template);
});
```

### Error Handling

```javascript
emailQueue.on('failed', (job, err) => {
  console.error('Job failed:', err.message);
  // Send to dead letter queue or notify
});

emailQueue.on('completed', (job) => {
  console.log('Job completed:', job.id);
});
```
