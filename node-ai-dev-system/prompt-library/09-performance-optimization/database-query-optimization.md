# Database Query Optimization

## Purpose

Use this prompt to optimize database queries in Node.js applications.

## Instructions for AI

1. Analyze slow queries
2. Identify missing indexes
3. Optimize query structure
4. Add caching
5. Implement pagination

## User Input Format

- Database type:
- Slow query:
- Data size:

## Example Usage

**Request:** "My MongoDB query is very slow with large datasets"

**AI Response:**

### Optimization Strategies

1. **Add Index**
```javascript
// Before - slow
const users = await User.find({ email: 'test@example.com' });

// After - with index
User.createIndex({ email: 1 });
const users = await User.find({ email: 'test@example.com' }).lean();
```

2. **Select Only Needed Fields**
```javascript
// Return only needed fields
const users = await User.find({}, 'name email').lean();
```

3. **Pagination**
```javascript
const PAGE_SIZE = 20;
const page = parseInt(req.query.page) || 1;

const users = await User.find()
  .skip((page - 1) * PAGE_SIZE)
  .limit(PAGE_SIZE)
  .lean();
```

4. **Use Lean for Read-Only**
```javascript
const users = await User.find().lean();
```

### Mongoose Indexing
```javascript
// compound index
User.createIndex({ email: 1, status: 1 });

// text index for search
User.createIndex({ name: 'text', email: 'text' });
```
