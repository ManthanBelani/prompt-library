# Flutter Architecture Principles

## Purpose

This document outlines the core architectural principles for building scalable, maintainable Flutter applications. Use these principles when designing new features, reviewing code, or planning architecture changes.

## Core Principles

### 1. Separation of Concerns

**Definition**
Each layer of your application should have a single, well-defined responsibility.

**Implementation**
```
lib/
├── core/                  # Shared utilities
├── features/              # Feature modules
│   └── feature_name/
│       ├── data/          # Data layer (API, DB)
│       ├── domain/        # Business logic (entities, use cases)
│       └── presentation/  # UI layer (widgets, blocs)
└── app/                   # App configuration
```

**Data Layer Responsibilities:**
- Network requests
- Local database operations
- Data models and mappers
- Repository implementations

**Domain Layer Responsibilities:**
- Business entities
- Use cases
- Repository interfaces
- Domain-specific logic

**Presentation Layer Responsibilities:**
- Widgets and screens
- State management (BLoC/Provider)
- UI-specific logic
- Navigation

### 2. Dependency Inversion

**Definition**
High-level modules should not depend on low-level modules. Both should depend on abstractions.

**Implementation**
```dart
// Abstract repository
abstract class UserRepository {
  Future<User> getUser(int id);
  Future<List<User>> getUsers();
}

// Concrete implementation
class UserRepositoryImpl implements UserRepository {
  final ApiClient _apiClient;
  
  UserRepositoryImpl(this._apiClient);
  
  @override
  Future<User> getUser(int id) async {
    // Implementation
  }
}

// Usage in BLoC
class UserBloc extends Bloc<UserEvent, UserState> {
  final UserRepository _userRepository;
  
  UserBloc(this._userRepository);
}
```

### 3. Single Responsibility

**Definition**
A class should have only one reason to change.

**Implementation**
```dart
// Bad: Multiple responsibilities
class UserManager {
  void login() { /* auth logic */ }
  void saveUser() { /* database logic */ }
  void sendEmail() { /* email logic */ }
}

// Good: Separate concerns
class AuthService {
  void login() { /* auth logic */ }
}

class UserRepository {
  void saveUser() { /* database logic */ }
}

class EmailService {
  void sendEmail() { /* email logic */ }
}
```

### 4. Immutability

**Definition**
Prefer immutable objects. When state needs to change, create a new instance.

**Implementation**
```dart
// Immutable state class
class UserState {
  final User? user;
  final bool isLoading;
  final String? error;
  
  const UserState({
    this.user,
    this.isLoading = false,
    this.error,
  });
  
  // Copy with method for immutable updates
  UserState copyWith({
    User? user,
    bool? isLoading,
    String? error,
  }) {
    return UserState(
      user: user ?? this.user,
      isLoading: isLoading ?? this.isLoading,
      error: error ?? this.error,
    );
  }
}

// Usage in BLoC
class UserBloc extends Bloc<UserEvent, UserState> {
  UserBloc() : super(const UserState()) {
    on<LoadUser>((event, emit) async {
      emit(state.copyWith(isLoading: true));
      try {
        final user = await _userRepository.getUser(event.id);
        emit(state.copyWith(user: user, isLoading: false));
      } catch (e) {
        emit(state.copyWith(error: e.toString(), isLoading: false));
      }
    });
  }
}
```

### 5. Composition over Inheritance

**Definition**
Prefer composing objects over inheriting from them.

**Implementation**
```dart
// Inheritance (avoid)
abstract class UserWidget extends StatelessWidget {
  void displayUser() { /* common logic */ }
}

class AdminUserWidget extends UserWidget {
  void displayAdmin() { /* admin specific */ }
}

// Composition (prefer)
class UserDisplayWidget extends StatelessWidget {
  final User user;
  final UserDisplayPolicy policy;
  
  const UserDisplayWidget({
    super.key,
    required this.user,
    required this.policy,
  });
  
  @override
  Widget build(BuildContext context) {
    return policy.buildUserDisplay(user);
  }
}

abstract class UserDisplayPolicy {
  Widget buildUserDisplay(User user);
}
```

## Architecture Patterns

### Clean Architecture

```
lib/
├── core/
│   ├── error/
│   ├── network/
│   └── utils/
├── features/
│   └── feature_name/
│       ├── data/
│       │   ├── datasources/
│       │   ├── models/
│       │   └── repositories/
│       ├── domain/
│       │   ├── entities/
│       │   ├── repositories/
│       │   └── usecases/
│       └── presentation/
│           ├── bloc/
│           ├── pages/
│           └── widgets/
└── injection_container.dart
```

### Domain Layer

```dart
// Entity
class User {
  final int id;
  final String name;
  final String email;
  
  const User({
    required this.id,
    required this.name,
    required this.email,
  });
}

// Repository interface
abstract class UserRepository {
  Future<Either<Failure, User>> getUser(int id);
}

// Use case
class GetUserUseCase {
  final UserRepository repository;
  
  GetUserUseCase(this.repository);
  
  Future<Either<Failure, User>> call(int id) {
    return repository.getUser(id);
  }
}
```

### Data Layer

```dart
// Model
class UserModel extends User {
  const UserModel({
    required super.id,
    required super.name,
    required super.email,
  });
  
  factory UserModel.fromJson(Map<String, dynamic> json) {
    return UserModel(
      id: json['id'],
      name: json['name'],
      email: json['email'],
    );
  }
  
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'name': name,
      'email': email,
    };
  }
}

// Repository implementation
class UserRepositoryImpl implements UserRepository {
  final RemoteDataSource remoteDataSource;
  
  UserRepositoryImpl(this.remoteDataSource);
  
  @override
  Future<Either<Failure, User>> getUser(int id) async {
    try {
      final userModel = await remoteDataSource.getUser(id);
      return Right(userModel);
    } on ServerException {
      return Left(ServerFailure());
    }
  }
}
```

### Presentation Layer

```dart
// BLoC
abstract class UserEvent {}

class LoadUserEvent extends UserEvent {
  final int userId;
}

class UserBloc extends Bloc<UserEvent, UserState> {
  final GetUserUseCase getUserUseCase;
  
  UserBloc(this.getUserUseCase) : super(UserInitial()) {
    on<LoadUserEvent>(_onLoadUser);
  }
  
  Future<void> _onLoadUser(
    LoadUserEvent event,
    Emitter<UserState> emit,
  ) async {
    emit(UserLoading());
    final result = await getUserUseCase(event.userId);
    result.fold(
      (failure) => emit(UserError(failure.message)),
      (user) => emit(UserLoaded(user)),
    );
  }
}

// Widget
class UserPage extends StatelessWidget {
  const UserPage({super.key});
  
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<UserBloc, UserState>(
      builder: (context, state) {
        if (state is UserLoading) {
          return const CircularProgressIndicator();
        }
        if (state is UserLoaded) {
          return UserWidget(user: state.user);
        }
        return const SizedBox.shrink();
      },
    );
  }
}
```

## Best Practices

### 1. Use Dependency Injection

```dart
// With get_it
final sl = GetIt.instance;

Future<void> init() async {
  // BLoCs
  sl.registerFactory(() => GetUserBloc(sl()));
  
  // Use cases
  sl.registerLazySingleton(() => GetUserUseCase(sl()));
  
  // Repositories
  sl.registerLazySingleton<UserRepository>(
    () => UserRepositoryImpl(sl()),
  );
  
  // Data sources
  sl.registerLazySingleton<RemoteDataSource>(
    () => UserRemoteDataSourceImpl(sl()),
  );
}
```

### 2. Handle Errors Properly

```dart
// Failure classes
abstract class Failure {
  final String message;
}

class ServerFailure extends Failure {
  ServerFailure([String message = 'Server error']) : super(message);
}

class CacheFailure extends Failure {
  CacheFailure([String message = 'Cache error']) : super(message);
}

// Exception handling
class ServerException implements Exception {}

class CacheException implements Exception {}
```

### 3. Follow Flutter Conventions

- Use `const` constructors where possible
- Prefer `StatelessWidget` over `StatefulWidget` when no state
- Use `late` sparingly and thoughtfully
- Follow Dart style guide (dart format)
- Use meaningful names

### 4. Keep Widgets Small

```dart
// Bad: Large widget
class SettingsPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(...),
      body: Column(
        children: [
          // 100+ lines of widget tree
        ],
      ),
    );
  }
}

// Good: Small, focused widgets
class SettingsPage extends StatelessWidget {
  const SettingsPage({super.key});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: const SettingsAppBar(),
      body: const SettingsBody(),
    );
  }
}
```

### 5. Use Code Generation

```dart
// json_serializable
part 'user_model.g.dart';

@JsonSerializable()
class UserModel {
  final int id;
  final String name;
  
  UserModel({required this.id, required this.name});
  
  factory UserModel.fromJson(Map<String, dynamic> json) =>
      _$UserModelFromJson(json);
  
  Map<String, dynamic> toJson() => _$UserModelToJson(this);
}

// freezed for immutable classes
@JsonSerializable()
class User {
  final int id;
  final String name;
  
  const User({required this.id, required this.name});
}
```

## Testing Principles

### 1. Test Each Layer

- **Unit tests**: Use cases, repositories
- **Widget tests**: UI components
- **Integration tests**: Feature flows

### 2. Mock Dependencies

```dart
class MockUserRepository extends Mock implements UserRepository {}
class MockGetUserUseCase extends Mock implements GetUserUseCase {}

void main() {
  late GetUserBloc bloc;
  late MockGetUserUseCase mockGetUserUseCase;
  
  setUp(() {
    mockGetUserUseCase = MockGetUserUseCase();
    bloc = GetUserBloc(mockGetUserUseCase);
  });
  
  test('should get user from use case', () async {
    // Arrange
    final user = User(id: 1, name: 'Test');
    when(() => mockGetUserUseCase(1))
        .thenAnswer((_) async => Right(user));
    
    // Act
    bloc.add(LoadUserEvent(1));
    
    // Assert
    await Future.delayed(const Duration(milliseconds: 100));
    verify(() => mockGetUserUseCase(1));
  });
}
```

## Architecture Decision Record

When making architecture decisions, document:

1. **Context**: What was the issue?
2. **Decision**: What was chosen?
3. **Consequences**: What are the trade-offs?
4. **Status**: Accepted, Deprecated, Superseded
