# API Integration Development

## Purpose

Use this prompt to implement API integration and network calls in Flutter.

## Instructions for AI

1. Analyze API requirements
2. Design API client setup
3. Implement API endpoints
4. Handle authentication
5. Implement error handling
6. Add retry logic

## User Input Format

- API endpoints to integrate:
- Authentication method:
- Error handling requirements:

## Example Usage

**Request:** "I need to call a REST API to fetch user data."

**AI Response:**

### API Implementation

```dart
class ApiClient {
  final Dio _dio;
  
  ApiClient() : _dio = Dio(BaseOptions(
    baseUrl: 'https://api.example.com',
  ));
  
  Future<User> getUser(int id) async {
    final response = await _dio.get('/users/$id');
    return User.fromJson(response.data);
  }
  
  Future<List<User>> getUsers() async {
    final response = await _dio.get('/users');
    return (response.data as List)
        .map((json) => User.fromJson(json))
        .toList();
  }
}
```
