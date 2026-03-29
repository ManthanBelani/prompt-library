# Express.js API Development Standards

## Purpose

This document covers standards and best practices for building Express.js APIs.

## API Structure

### 1. Basic Express Setup

```javascript
const express = require('express');
const app = express();

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.use('/api/users', userRoutes);
app.use('/api/products', productRoutes);

// Error handler
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
});

app.listen(3000);
```

### 2. Router Structure

```javascript
// routes/users.js
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');
const authMiddleware = require('../middleware/auth');
const validation = require('../middleware/validation');

router.get('/', userController.getAll);
router.get('/:id', userController.getById);
router.post('/', validation.validateUser, userController.create);
router.put('/:id', authMiddleware, userController.update);
router.delete('/:id', authMiddleware, userController.delete);

module.exports = router;
```

### 3. Controller Pattern

```javascript
// controllers/userController.js
class UserController {
  async getAll(req, res, next) {
    try {
      const users = await userService.getAll();
      res.json(users);
    } catch (error) {
      next(error);
    }
  }
  
  async getById(req, res, next) {
    try {
      const user = await userService.getById(req.params.id);
      if (!user) {
        return res.status(404).json({ error: 'User not found' });
      }
      res.json(user);
    } catch (error) {
      next(error);
    }
  }
}

module.exports = new UserController();
```

## Middleware

### 1. Authentication Middleware

```javascript
// middleware/auth.js
const jwt = require('jsonwebtoken');

function auth(req, res, next) {
  const token = req.header('Authorization')?.replace('Bearer ', '');
  
  if (!token) {
    return res.status(401).json({ error: 'Access denied' });
  }
  
  try {
    const verified = jwt.verify(token, process.env.JWT_SECRET);
    req.user = verified;
    next();
  } catch (err) {
    res.status(400).json({ error: 'Invalid token' });
  }
}

module.exports = auth;
```

### 2. Validation Middleware

```javascript
// middleware/validation.js
const Joi = require('joi');

const userSchema = Joi.object({
  name: Joi.string().min(2).max(50).required(),
  email: Joi.string().email().required(),
  password: Joi.string().min(8).required()
});

function validateUser(req, res, next) {
  const { error } = userSchema.validate(req.body);
  if (error) {
    return res.status(400).json({ error: error.details[0].message });
  }
  next();
}

module.exports = { validateUser };
```

## RESTful Best Practices

### 1. HTTP Methods

- GET - Retrieve resources
- POST - Create new resources
- PUT - Update entire resource
- PATCH - Partial update
- DELETE - Remove resource

### 2. Status Codes

- 200 - OK
- 201 - Created
- 204 - No Content
- 400 - Bad Request
- 401 - Unauthorized
- 403 - Forbidden
- 404 - Not Found
- 500 - Internal Server Error

### 3. Response Format

```javascript
// Success response
res.status(200).json({
  success: true,
  data: user,
  message: 'User retrieved successfully'
});

// Error response
res.status(400).json({
  success: false,
  error: {
    code: 'VALIDATION_ERROR',
    message: 'Invalid email format'
  }
});
```
