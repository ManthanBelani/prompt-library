# API Integration Standards

## Purpose

This document covers standards and best practices for integrating REST APIs and other network services in Flutter applications. Use these guidelines when implementing API clients, handling responses, or managing network state.

## HTTP Client Setup

### 1. Dio Configuration

```dart
import 'package:dio/dio.dart';

class ApiClient {
  late final Dio _dio;
  
  ApiClient() {
    _dio = Dio(BaseOptions(
      baseUrl: 'https://api.example.com/v1',
      connectTimeout: const Duration(seconds: 30),
      receiveTimeout: const Duration(seconds: 30),
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
    ));
    
    _setupInterceptors();
  }
  
  void _setupInterceptors() {
    _dio.interceptors.add(LogInterceptor(
      requestBody: true,
      responseBody: true,
    ));
    
    _dio.interceptors.add(AuthInterceptor());
    _dio.interceptors.add(ErrorInterceptor());
  }
}
```

### 2. Error Handling

```dart
class ApiException implements Exception {
  final String message;
  final int? statusCode;
  final dynamic data;
  
  ApiException({
    required this.message,
    this.statusCode,
    this.data,
  });
  
  factory ApiException.fromDioException(DioException e) {
    switch (e.type) {
      case DioExceptionType.connectionTimeout:
        return ApiException(message: 'Connection timeout');
      case DioExceptionType.receiveTimeout:
        return ApiException(message: 'Server not responding');
      case DioExceptionType.badResponse:
        return _handleResponseError(e.response);
      case DioExceptionType.connectionError:
        return ApiException(message: 'No internet connection');
      default:
        return ApiException(message: 'Unknown error occurred');
    }
  }
  
  factory ApiException._handleResponseError(Response? response) {
    final statusCode = response?.statusCode;
    final data = response?.data;
    
    String message = 'Server error';
    if (data is Map && data.containsKey('message')) {
      message = data['message'];
    }
    
    return ApiException(
      message: message,
      statusCode: statusCode,
      data: data,
    );
  }
}
```

### 3. Interceptors

```dart
class AuthInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final token = getToken(); // Get from secure storage
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }
  
  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    if (err.response?.statusCode == 401) {
      // Handle token refresh
      refreshToken().then((_) {
        // Retry request
        _retry(err.requestOptions);
      });
    }
    handler.next(err);
  }
}
```

## API Patterns

### 1. Repository Pattern

```dart
abstract class UserRepository {
  Future<User> getUser(int id);
  Future<List<User>> getUsers();
  Future<User> createUser(User user);
  Future<void> updateUser(User user);
  Future<void> deleteUser(int id);
}

class UserRepositoryImpl implements UserRepository {
  final ApiClient _client;
  
  UserRepositoryImpl(this._client);
  
  @override
  Future<User> getUser(int id) async {
    try {
      final response = await _client.get('/users/$id');
      return User.fromJson(response.data);
    } on ApiException catch (e) {
      throw UserNotFoundException(e.message);
    }
  }
  
  @override
  Future<List<User>> getUsers() async {
    final response = await _client.get('/users');
    return (response.data as List)
        .map((json) => User.fromJson(json))
        .toList();
  }
}
```

### 2. Use Cases

```dart
class GetUserUseCase {
  final UserRepository _repository;
  
  GetUserUseCase(this._repository);
  
  Future<User> call(int id) async {
    return await _repository.getUser(id);
  }
}
```

## Response Handling

### 1. Type-Safe Responses

```dart
// Using json_serializable
part 'user.g.dart';

@JsonSerializable()
class User {
  final int id;
  final String name;
  final String email;
  
  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
  Map<String, dynamic> toJson() => _$UserToJson(this);
}

// Usage
final user = User.fromJson(response.data);
```

### 2. Paging

```dart
class PagedResponse<T> {
  final List<T> items;
  final int total;
  final int page;
  final int pageSize;
  final bool hasMore;
}

Future<PagedResponse<User>> getUsersPage(int page, int pageSize) async {
  final response = await _client.get(
    '/users',
    queryParameters: {
      'page': page,
      'pageSize': pageSize,
    },
  );
  
  return PagedResponse(
    items: (response.data['items'] as List).map((e) => User.fromJson(e)).toList(),
    total: response.data['total'],
    page: page,
    pageSize: pageSize,
    hasMore: (page * pageSize) < response.data['total'],
  );
}
```

## Caching

### 1. In-Memory Cache

```dart
class ApiCache {
  final Map<String, _CacheEntry> _cache = {};
  
  static const cacheDuration = Duration(minutes: 5);
  
  dynamic get(String key) {
    final entry = _cache[key];
    if (entry == null) return null;
    
    if (DateTime.now().isAfter(entry.expiry)) {
      _cache.remove(key);
      return null;
    }
    
    return entry.data;
  }
  
  void set(String key, dynamic data) {
    _cache[key] = _CacheEntry(
      data: data,
      expiry: DateTime.now().add(cacheDuration),
    );
  }
  
  void clear() => _cache.clear();
}
```

### 2. Cache with Dio

```dart
_dio.interceptors.add(ImpCacheInterceptor());
```

## Retry Logic

```dart
class RetryInterceptor extends Interceptor {
  final int maxRetries;
  final Duration retryDelay;
  
  RetryInterceptor({
    this.maxRetries = 3,
    this.retryDelay = const Duration(seconds: 1),
  });
  
  @override
  Future<void> onError(DioException err, ErrorInterceptorHandler handler) async {
    final extra = err.requestOptions.extra;
    final retryCount = extra['retryCount'] ?? 0;
    
    if (_shouldRetry(err) && retryCount < maxRetries) {
      await Future.delayed(retryDelay * retryCount);
      
      err.requestOptions.extra['retryCount'] = retryCount + 1;
      
      try {
        final response = await _dio.fetch(err.requestOptions);
        return handler.resolve(response);
      } catch (e) {
        return handler.next(err);
      }
    }
    
    handler.next(err);
  }
  
  bool _shouldRetry(DioException err) {
    return err.type == DioExceptionType.connectionTimeout ||
        err.type == DioExceptionType.receiveTimeout ||
        err.response?.statusCode == 503;
  }
}
```

## Offline Support

### 1. Connectivity Check

```dart
import 'connectivity_plus/connectivity_plus.dart';

class NetworkInfo {
  final Connectivity _connectivity = Connectivity();
  
  Future<bool> get isConnected async {
    final result = await _connectivity.checkConnectivity();
    return !result.contains(ConnectivityResult.none);
  }
}
```

### 2. Offline-First Repository

```dart
class OfflineFirstUserRepository implements UserRepository {
  final ApiClient _apiClient;
  final LocalDatabase _database;
  final NetworkInfo _networkInfo;
  
  @override
  Future<User> getUser(int id) async {
    if (await _networkInfo.isConnected) {
      try {
        final user = await _apiClient.getUser(id);
        await _database.saveUser(user);
        return user;
      } catch (e) {
        return await _database.getUser(id);
      }
    } else {
      return await _database.getUser(id);
    }
  }
}
```

## Testing APIs

### 1. Mock API

```dart
class MockApiClient implements ApiClient {
  @override
  Future<Response> get(String path, {Map<String, dynamic>? queryParameters}) async {
    await Future.delayed(const Duration(milliseconds: 500));
    return Response(
      data: _mockData[path],
      statusCode: 200,
      requestOptions: RequestOptions(path: path),
    );
  }
}
```

### 2. Interceptors for Testing

```dart
void setupMockInterceptor(Dio dio, Map<String, dynamic> mockData) {
  dio.interceptors.add(InterceptorsWrapper(
    onRequest: (options, handler) {
      final data = mockData[options.path];
      if (data != null) {
        return handler.resolve(Response(
          data: data,
          statusCode: 200,
          requestOptions: options,
        ));
      }
      return handler.next(options);
    },
  ));
}
```

## Best Practices Summary

1. **Use Dio** for HTTP client
2. **Implement interceptors** for auth and errors
3. **Create repository abstraction** for testability
4. **Handle all error cases** explicitly
5. **Cache responses** appropriately
6. **Implement retry logic** for transient failures
7. **Support offline mode** when needed
8. **Use type-safe models** with json_serializable
9. **Log network requests** in debug mode
10. **Test API integration** thoroughly
