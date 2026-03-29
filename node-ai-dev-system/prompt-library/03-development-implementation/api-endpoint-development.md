# API Endpoint Development

## Purpose

Use this prompt to develop REST API endpoints in Node.js.

## Instructions for AI

1. Analyze endpoint requirements
2. Design route structure
3. Implement controller
4. Add validation
5. Implement error handling
6. Add tests

## User Input Format

- Endpoint path:
- HTTP method:
- Request/response format:
- Authentication needed:

## Example Usage

**Request:** "Create a REST endpoint to get all users"

**AI Response:**

```javascript
// routes/users.js
router.get('/', userController.getAll);

// controllers/userController.js
class UserController {
  async getAll(req, res, next) {
    try {
      const users = await User.find().lean();
      res.json({
        success: true,
        data: users,
        count: users.length
      });
    } catch (error) {
      next(error);
    }
  }
}
```

### Response Format
```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "John", "email": "john@example.com" }
  ],
  "count": 1
}
```
