# Deployment Preparation Guide

## Purpose

Use this prompt to prepare a Node.js application for production deployment.

## Instructions for AI

1. Verify Node.js version
2. Check package.json dependencies
3. Review environment configuration
4. Verify security settings
5. Check logging setup
6. Review error handling
7. Verify testing completion

## User Input Format

- Target platforms:
- Deployment method:
- Current Node.js version:
- Any build issues:

## Example Usage

**Developer Request:**
"I need to deploy my Node.js app to production. What should I check before deploying?"

**AI Response:**

### Pre-Deployment Checklist

#### 1. Dependencies
```bash
# Check for vulnerabilities
npm audit

# Update all dependencies
npm update

# Install production dependencies only
npm ci --only=production
```

#### 2. Environment Variables
```bash
# Required env vars
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
JWT_SECRET=your-secret
```

#### 3. Security Settings
- [ ] Use helmet middleware
- [ ] Enable CORS properly
- [ ] Use HTTPS
- [ ] Set secure cookies
- [ ] Rate limiting enabled
- [ ] Input validation

#### 4. Production Settings
```javascript
// Always handle uncaught exceptions
process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err);
  process.exit(1);
});

process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
});
```

### Build Commands

```bash
# Production build
npm run build

# Start production server
npm start

# Or with PM2
pm2 start ecosystem.config.js
```
