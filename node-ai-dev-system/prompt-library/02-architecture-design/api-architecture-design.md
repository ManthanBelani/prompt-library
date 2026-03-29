# API Architecture Design

## Purpose

Use this prompt to design REST API architecture for Node.js applications.

## Instructions for AI

1. Analyze requirements
2. Design resource structure
3. Plan endpoints
4. Define request/response formats
5. Plan versioning strategy

## User Input Format

- API purpose:
- Resources needed:
- Authentication:
- Versioning requirements:

## Example Usage

**Request:** "Design a REST API for an e-commerce application"

**AI Response:**

### Resource Structure

```
/api/v1/users
/api/v1/products
/api/v1/orders
/api/v1/categories
```

### Endpoints Design

```javascript
// Users
GET    /api/v1/users          // List users
GET    /api/v1/users/:id     // Get user
POST   /api/v1/users          // Create user
PUT    /api/v1/users/:id     // Update user
DELETE /api/v1/users/:id     // Delete user

// Products
GET    /api/v1/products
GET    /api/v1/products/:id
POST   /api/v1/products
PUT    /api/v1/products/:id
DELETE /api/v1/products/:id

// Orders
GET    /api/v1/orders
GET    /api/v1/orders/:id
POST   /api/v1/orders
```

### Response Format

```json
{
  "success": true,
  "data": {},
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```
