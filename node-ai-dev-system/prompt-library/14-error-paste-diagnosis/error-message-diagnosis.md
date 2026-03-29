# Error Message Diagnosis

## Purpose

Use this prompt when you encounter any Node.js error and need instant diagnosis and fix.

## Instructions for AI

1. Parse the error message and identify the error type
2. Determine the Node.js version context
3. Identify the root cause
4. Provide immediate fix
5. Explain why the error occurred
6. Suggest prevention measures

## User Input Format

Please provide:
- The complete error message:
- Stack trace (if available):
- Node.js version:
- When the error occurs (startup/runtime/API call):

## Example Usage

**Developer Request:**
```
Error: Cannot find module './users'
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:1039)
    at Function.Module._load (internal/modules/cjs/loader.js:882)
    at require (/app.js:10)
```

**AI Response:**

### Diagnosis

**Error Type**: Cannot find module

**Root Cause**: The module path './users' doesn't exist or the file extension is missing.

### Fix

1. Check if the file exists at './users.js' or './users/index.js'
2. Add the correct file extension:
```javascript
// Before
const users = require('./users');

// After - add .js extension
const users = require('./users.js');
```

Or if it's a directory:
```javascript
// Create users/index.js
// Or use:
const users = require('./users');
```

### Prevention
1. Always use file extensions in require statements
2. Use ES modules with explicit file extensions
3. Set up ESLint to catch missing imports
