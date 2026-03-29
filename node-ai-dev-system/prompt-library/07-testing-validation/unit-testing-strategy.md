# Unit Testing Strategy

## Purpose

Use this prompt to create unit testing strategy for Node.js applications.

## Instructions for AI

1. Analyze code to test
2. Choose testing framework (Jest, Mocha)
3. Set up test structure
4. Write unit tests
5. Use mocks appropriately

## User Input Format

- Testing framework:
- Code to test:
- Coverage target:

## Example Usage

**Request:** "How do I write unit tests for my user service?"

**AI Response:**

### Jest Example

```javascript
// services/userService.js
class UserService {
  async createUser(data) {
    const user = await User.create(data);
    return user;
  }
}

// __tests__/userService.test.js
describe('UserService', () => {
  let userService;
  let mockUserRepository;
  
  beforeEach(() => {
    mockUserRepository = {
      create: jest.fn()
    };
    userService = new UserService(mockUserRepository);
  });
  
  test('should create a user', async () => {
    const userData = { name: 'John', email: 'john@example.com' };
    const createdUser = { id: 1, ...userData };
    mockUserRepository.create.mockResolvedValue(createdUser);
    
    const result = await userService.createUser(userData);
    
    expect(result).toEqual(createdUser);
    expect(mockUserRepository.create).toHaveBeenCalledWith(userData);
  });
});
```

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run specific file
npm test -- userService.test.js
```
