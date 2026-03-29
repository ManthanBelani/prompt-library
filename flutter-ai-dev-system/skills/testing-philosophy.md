# Testing Philosophy

## Purpose

This document covers the testing philosophy and practices for Flutter applications. Use these guidelines when writing tests, setting up test infrastructure, or improving test coverage.

## Testing Pyramid

```
        /\
       /  \      E2E Tests (Few)
      /____\
     /      \
    /        \    Integration Tests
   /__________\
  /            \
 /              \  Unit Tests (Many)
 /________________\
```

## Test Types

### 1. Unit Tests

Test individual functions, methods, or classes in isolation.

```dart
// Test a use case
class CalculateTotalUseCase {
  double call(List<CartItem> items) {
    return items.fold(0, (sum, item) => sum + item.price);
  }
}

void main() {
  test('CalculateTotalUseCase calculates total correctly', () {
    final useCase = CalculateTotalUseCase();
    
    final result = useCase([
      CartItem(name: 'Item 1', price: 10.0),
      CartItem(name: 'Item 2', price: 20.0),
    ]);
    
    expect(result, 30.0);
  });
  
  test('CalculateTotalUseCase returns 0 for empty list', () {
    final useCase = CalculateTotalUseCase();
    final result = useCase([]);
    expect(result, 0.0);
  });
}
```

### 2. Widget Tests

Test Flutter widgets in isolation.

```dart
void main() {
  testWidgets('LoginButton displays text and responds to tap', (tester) async {
    bool wasPressed = false;
    
    await tester.pumpWidget(
      MaterialApp(
        home: LoginButton(
          onPressed: () => wasPressed = true,
        ),
      ),
    );
    
    expect(find.text('Login'), findsOneWidget);
    
    await tester.tap(find.byType(LoginButton));
    await tester.pump();
    
    expect(wasPressed, true);
  });
}
```

### 3. Integration Tests

Test multiple components working together.

```dart
void main() {
  testWidgets('User can login and see dashboard', (tester) async {
    // Setup mock server
    final mockServer = MockServer();
    await mockServer.start();
    
    await tester.pumpWidget(MyApp(mockServerUrl: mockServer.url));
    
    // Enter credentials
    await tester.enterText(find.byKey(emailFieldKey), 'test@example.com');
    await tester.enterText(find.byKey(passwordFieldKey), 'password');
    
    // Tap login
    await tester.tap(find.byKey(loginButtonKey));
    await tester.pumpAndSettle();
    
    // Verify dashboard appears
    expect(find.byKey(dashboardKey), findsOneWidget);
  });
}
```

## Mocking

### 1. Using Mockito

```dart
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

@GenerateMocks([UserRepository, UserService])
void main() {
  late MockUserRepository mockRepository;
  late GetUserUseCase useCase;
  
  setUp(() {
    mockRepository = MockUserRepository();
    useCase = GetUserUseCase(mockRepository);
  });
  
  test('GetUserUseCase returns user from repository', () async {
    final user = User(id: 1, name: 'Test');
    when(mockRepository.getUser(1)).thenAnswer((_) async => user);
    
    final result = await useCase(1);
    
    expect(result, user);
    verify(mockRepository.getUser(1)).called(1);
  });
}
```

### 2. Mocktail (No Code Generation)

```dart
import 'package:mocktail/mocktail.dart';

class MockUserRepository extends Mock implements UserRepository {}

void main() {
  late MockUserRepository mockRepository;
  late GetUserUseCase useCase;
  
  setUpAll(() {
    registerFallbackValue(User(id: 0, name: ''));
  });
  
  setUp(() {
    mockRepository = MockUserRepository();
    useCase = GetUserUseCase(mockRepository);
  });
  
  test('returns user when repository succeeds', () async {
    final user = User(id: 1, name: 'Test');
    when(() => mockRepository.getUser(1)).thenAnswer((_) async => user);
    
    final result = await useCase(1);
    
    expect(result, user);
  });
}
```

## Test Organization

### 1. Directory Structure

```
test/
├── unit/
│   ├── usecases/
│   ├── repositories/
│   └── models/
├── widget/
│   ├── buttons/
│   ├── forms/
│   └── screens/
├── integration/
│   ├── login/
│   └── checkout/
└── helpers/
    ├── mocks/
    └── fixtures/
```

### 2. Naming Conventions

```
usecase_name_test.dart
widget_name_test.dart
feature_name_test.dart
```

## Testing Best Practices

### 1. AAA Pattern

```dart
test('description', () {
  // Arrange
  final useCase = GetUserUseCase(mockRepo);
  final user = User(id: 1, name: 'Test');
  
  // Act
  final result = await useCase(1);
  
  // Assert
  expect(result, user);
});
```

### 2. Single Responsibility

```dart
// Bad: Multiple assertions about different things
test('user login works', () {
  // Tests login
  // Tests navigation
  // Tests error handling
});

// Good: Separate tests
test('login returns user on success', () {...});
test('login throws on invalid credentials', () {...});
test('navigates to dashboard on success', () {...});
```

### 3. Descriptive Names

```dart
// Good: Describes behavior
test('GetUserUseCase returns UserNotFound when user does not exist', () {...});

// Bad: Vague
test('test1', () {...});
```

### 4. Avoid Test Interdependence

```dart
// Bad: Tests depend on each other
int counter = 0;

test('increment', () {
  counter++;
  expect(counter, 1);
});

test('increment again', () {
  counter++; // Depends on previous test
  expect(counter, 2);
});

// Good: Each test is independent
test('initial counter is 0', () {
  final counter = Counter();
  expect(counter.value, 0);
});

test('increment increases value by 1', () {
  final counter = Counter();
  counter.increment();
  expect(counter.value, 1);
});
```

## Test Coverage

### 1. Coverage Goals

- **Unit tests**: 80%+ coverage
- **Widget tests**: Key widgets covered
- **Integration tests**: Critical flows covered

### 2. Running Coverage

```bash
flutter test --coverage
```

### 3. Excluding Code

```dart
// Ignore for coverage
class _PrivateClass { // ...
}

// ignore: unused_element
void unusedFunction() { // ...
}
```

## Continuous Integration

### 1. CI Configuration

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: subosito/flutter-action@v1
      - run: flutter pub get
      - run: flutter test
      - run: flutter test --coverage
```

### 2. Running Tests

```bash
# All tests
flutter test

# Specific file
flutter test test/unit/user_test.dart

# With coverage
flutter test --coverage

# In release mode (faster)
flutter test --release

# Watch mode
flutter test --watch
```

## Testing Patterns

### 1. Fake Implementation

```dart
class FakeUserRepository implements UserRepository {
  @override
  Future<User> getUser(int id) async {
    return User(id: id, name: 'Fake User');
  }
  
  @override
  Future<List<User>> getUsers() async {
    return [
      User(id: 1, name: 'User 1'),
      User(id: 2, name: 'User 2'),
    ];
  }
}
```

### 2. Stub Responses

```dart
void main() {
  test('handles network error', () async {
    final mockApi = MockApiClient();
    when(() => mockApi.get('/users'))
        .thenThrow(NetworkException('No internet'));
    
    final repository = UserRepositoryImpl(mockApi);
    
    expect(
      () => repository.getUsers(),
      throwsA(isA<NetworkException>()),
    );
  });
}
```

## Test Maintenance

1. **Keep tests updated**: Update tests when code changes
2. **Remove obsolete tests**: Delete tests for removed features
3. **Refactor test code**: Apply same standards as production code
4. **Monitor flaky tests**: Fix or remove unreliable tests
5. **Review test coverage**: Regularly review coverage reports
