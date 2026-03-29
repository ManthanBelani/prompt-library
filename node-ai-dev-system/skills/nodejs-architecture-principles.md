# Node.js Architecture Principles

## Purpose

This document outlines the core architectural principles for building scalable, maintainable Node.js applications.

## Core Principles

### 1. Separation of Concerns

Each layer should have a single, well-defined responsibility:

```
src/
├── controllers/     # Handle HTTP requests
├── services/        # Business logic
├── models/          # Data models
├── repositories/    # Data access
├── middleware/      # Request processing
└── utils/          # Helpers
```

### 2. Dependency Injection

```javascript
// Bad: Direct dependency
class UserService {
  constructor() {
    this.userRepository = new UserRepository();
  }
}

// Good: Dependency injection
class UserService {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }
}
```

### 3. Single Responsibility

```javascript
// Bad: Multiple responsibilities
async function handleRequest(req, res) {
  const user = await validate(req.body);
  await saveToDb(user);
  await sendEmail(user);
  res.json({ success: true });
}

// Good: Separated concerns
async function handleRequest(req, res) {
  const user = await userValidator.validate(req.body);
  await userService.create(user);
  res.json({ success: true });
}
```

### 4. Async/Await Best Practices

```javascript
// Always handle errors
async function getUser(id) {
  try {
    const user = await User.findById(id);
    if (!user) throw new NotFoundError('User not found');
    return user;
  } catch (error) {
    logger.error('Error fetching user', { id, error });
    throw error;
  }
}
```

### 5. Error Handling

```javascript
// Centralized error handler
app.use((err, req, res, next) => {
  logger.error(err);
  
  if (err instanceof ValidationError) {
    return res.status(400).json({ error: err.message });
  }
  
  if (err instanceof NotFoundError) {
    return res.status(404).json({ error: err.message });
  }
  
  res.status(500).json({ error: 'Internal server error' });
});
```

## Architecture Patterns

### MVC Pattern

```javascript
// Controller
class UserController {
  async getUser(req, res, next) {
    try {
      const user = await userService.getUser(req.params.id);
      res.json(user);
    } catch (error) {
      next(error);
    }
  }
}

// Service
class UserService {
  async getUser(id) {
    return await UserRepository.findById(id);
  }
}

// Model
class User {
  constructor(data) {
    this.id = data.id;
    this.name = data.name;
    this.email = data.email;
  }
}
```

### Repository Pattern

```javascript
class UserRepository {
  async findById(id) {
    return await User.findById(id).lean();
  }
  
  async create(userData) {
    return await User.create(userData);
  }
  
  async update(id, userData) {
    return await User.findByIdAndUpdate(id, userData, { new: true });
  }
  
  async delete(id) {
    return await User.findByIdAndDelete(id);
  }
}
```

## Best Practices

### 1. Environment Configuration

```javascript
// config/index.js
const config = {
  development: {
    database: { host: 'localhost', port: 27017 },
    redis: { host: 'localhost', port: 6379 }
  },
  production: {
    database: { host: process.env.DB_HOST, port: 27017 },
    redis: { host: process.env.REDIS_HOST, port: 6379 }
  }
};

module.exports = config[process.env.NODE_ENV || 'development'];
```

### 2. Logging

```javascript
const logger = require('./utils/logger');

logger.info('Server started', { port: 3000 });
logger.error('Database connection failed', { error: err.message });
```

### 3. Validation

```javascript
const Joi = require('joi');

const userSchema = Joi.object({
  name: Joi.string().min(2).max(50).required(),
  email: Joi.string().email().required(),
  age: Joi.number().integer().min(0).max(150)
});

function validateUser(data) {
  return userSchema.validate(data);
}
```

### 4. Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP'
});

app.use(limiter);
```

## Testing Principles

### 1. Unit Testing

```javascript
describe('UserService', () => {
  it('should create a user', async () => {
    const mockRepo = { create: jest.fn().mockResolvedValue({ id: 1 }) };
    const service = new UserService(mockRepo);
    
    const user = await service.create({ name: 'John' });
    
    expect(user.id).toBe(1);
    expect(mockRepo.create).toHaveBeenCalledWith({ name: 'John' });
  });
});
```

### 2. Integration Testing

```javascript
describe('POST /api/users', () => {
  it('should create a new user', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({ name: 'John', email: 'john@example.com' })
      .expect(201);
    
    expect(response.body).toHaveProperty('id');
  });
});
```
