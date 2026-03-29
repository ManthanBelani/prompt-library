# Authentication Flow Review

## Purpose

Use this prompt to review and improve authentication in Node.js applications.

## Instructions for AI

1. Analyze current auth implementation
2. Review token handling
3. Check password storage
4. Verify session management
5. Suggest improvements

## User Input Format

- Auth method:
- Token type:
- Issues found:

## Example Usage

**Request:** "How secure is my JWT authentication?"

**AI Response:**

### Security Checklist

- [ ] Use strong JWT secret (min 256 bits)
- [ ] Set token expiration
- [ ] Store tokens securely (httpOnly cookies)
- [ ] Use HTTPS only
- [ ] Implement token refresh

### Secure Implementation

```javascript
// Generate token with expiration
const token = jwt.sign(
  { userId: user.id },
  process.env.JWT_SECRET,
  { expiresIn: '1h' }
);

// Verify token
const decoded = jwt.verify(token, process.env.JWT_SECRET);

// Secure cookie
res.cookie('token', token, {
  httpOnly: true,
  secure: true, // HTTPS only
  sameSite: 'strict',
  maxAge: 3600000
});
```

### Password Hashing
```javascript
const bcrypt = require('bcrypt');

async function hashPassword(password) {
  const salt = await bcrypt.genSalt(10);
  return await bcrypt.hash(password, salt);
}

async function verifyPassword(password, hash) {
  return await bcrypt.compare(password, hash);
}
```
