# State Management Principles

## Purpose

This document covers the principles and best practices for state management in Flutter applications. Use this when choosing a state management approach or implementing state-related features.

## State Management Overview

### Types of State

1. **Ephemeral State (Local State)**
   - UI state that doesn't need to be shared
   - Example: Tab index, scroll position
   - Solution: `setState`, `StatefulWidget`

2. **App State (Shared State)**
   - State shared across multiple widgets
   - Example: User authentication, theme
   - Solution: State management library

### Common Solutions

| Solution | Complexity | Performance | Learning Curve |
|----------|------------|-------------|----------------|
| setState | Low | Good | Low |
| Provider | Medium | Good | Medium |
| Riverpod | Medium | Excellent | Medium |
| BLoC | High | Excellent | High |
| GetX | Medium | Good | Low |

## Provider Pattern

### Basic Setup

```dart
// Provide a value
class MyApp extends StatelessWidget {
  const MyApp({super.key});
  
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => CounterProvider(),
      child: const MyHomePage(),
    );
  }
}

// Consume value
class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key});
  
  @override
  Widget build(BuildContext context) {
    final counter = context.watch<CounterProvider>();
    return Text('Count: ${counter.count}');
  }
}

// Update value
class CounterProvider extends ChangeNotifier {
  int _count = 0;
  
  int get count => _count;
  
  void increment() {
    _count++;
    notifyListeners();
  }
}
```

### Selector for Performance

```dart
// Rebuilds only when count changes
final count = context.select<CounterProvider, int>((p) => p.count);
```

## Riverpod

### Basic Providers

```dart
// Simple provider
final counterProvider = StateProvider<int>((ref) => 0);

// Future provider
final userProvider = FutureProvider<User>((ref) async {
  final api = ref.watch(apiProvider);
  return api.getUser();
});

// StateNotifier provider
final counterNotifierProvider = StateNotifierProvider<CounterNotifier, int>((ref) {
  return CounterNotifier();
});

class CounterNotifier extends StateNotifier<int> {
  CounterNotifier() : super(0);
  
  void increment() => state++;
}
```

### Async Values

```dart
final usersProvider = FutureProvider<List<User>>((ref) async {
  final repository = ref.watch(userRepositoryProvider);
  return repository.getUsers();
});

// In widget
final usersAsync = ref.watch(usersProvider);

usersAsync.when(
  data: (users) => UserList(users: users),
  loading: () => const CircularProgressIndicator(),
  error: (err, stack) => Text('Error: $err'),
);
```

## BLoC Pattern

### Event and State

```dart
// Events
abstract class CounterEvent {}

class IncrementEvent extends CounterEvent {}
class DecrementEvent extends CounterEvent {}

// State
class CounterState {
  final int count;
  final bool isLoading;
  
  const CounterState({
    this.count = 0,
    this.isLoading = false,
  });
  
  CounterState copyWith({int? count, bool? isLoading}) {
    return CounterState(
      count: count ?? this.count,
      isLoading: isLoading ?? this.isLoading,
    );
  }
}

// BLoC
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  CounterBloc() : super(const CounterState()) {
    on<IncrementEvent>(_onIncrement);
    on<DecrementEvent>(_onDecrement);
  }
  
  void _onIncrement(IncrementEvent event, Emitter<CounterState> emit) {
    emit(state.copyWith(count: state.count + 1));
  }
  
  void _onDecrement(DecrementEvent event, Emitter<CounterState> emit) {
    emit(state.copyWith(count: state.count - 1));
  }
}
```

### Using BLoC in Widgets

```dart
class CounterPage extends StatelessWidget {
  const CounterPage({super.key});
  
  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => CounterBloc(),
      child: const CounterView(),
    );
  }
}

class CounterView extends StatelessWidget {
  const CounterView({super.key});
  
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<CounterBloc, CounterState>(
      builder: (context, state) {
        return Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Count: ${state.count}'),
            ElevatedButton(
              onPressed: () => context.read<CounterBloc>().add(IncrementEvent()),
              child: const Text('Increment'),
            ),
          ],
        );
      },
    );
  }
}
```

### Handling Async Operations

```dart
class UserBloc extends Bloc<UserEvent, UserState> {
  final GetUserUseCase getUserUseCase;
  
  UserBloc(this.getUserUseCase) : super(UserInitial()) {
    on<LoadUser>(_onLoadUser);
  }
  
  Future<void> _onLoadUser(LoadUser event, Emitter<UserState> emit) async {
    emit(UserLoading());
    final result = await getUserUseCase(event.id);
    result.fold(
      (failure) => emit(UserError(failure.message)),
      (user) => emit(UserLoaded(user)),
    );
  }
}
```

## Best Practices

### 1. Choose Appropriate Solution

- **Ephemeral state**: Use `setState`
- **Simple shared state**: Use Provider
- **Complex state with async**: Use Riverpod or BLoC
- **Large teams**: Use BLoC for strict pattern

### 2. Keep State Immutable

```dart
// Good: Immutable state
class UserState {
  final User user;
  final bool isLoading;
  
  const UserState({
    required this.user,
    this.isLoading = false,
  });
  
  UserState copyWith({User? user, bool? isLoading}) {
    return UserState(
      user: user ?? this.user,
      isLoading: isLoading ?? this.isLoading,
    );
  }
}
```

### 3. Avoid Rebuilds

```dart
// Bad: Rebuilds entire widget
context.watch<CounterProvider>();

// Good: Select specific value
final count = context.select<CounterProvider, int>((p) => p.count);

// Good: Use Consumer where appropriate
Consumer<CounterProvider>(
  builder: (context, counter, child) {
    return Text('${counter.count}');
  },
);
```

### 4. Separate Business Logic

```dart
// Keep logic out of widgets
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  // All business logic here
  Future<void> _onIncrement(IncrementEvent event, Emitter<CounterState> emit) async {
    // Validate, transform, emit
  }
}

// Widget just displays state
class CounterPage extends StatelessWidget {
  const CounterPage({super.key});
  
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<CounterBloc, CounterState>(
      builder: (context, state) {
        // Only UI logic here
        return Text('${state.count}');
      },
    );
  }
}
```

### 5. Handle Loading and Error States

```dart
abstract class ResultState<T> {
  const ResultState();
}

class LoadingState<T> extends ResultState<T> {
  const LoadingState();
}

class SuccessState<T> extends ResultState<T> {
  final T data;
  const SuccessState(this.data);
}

class ErrorState<T> extends ResultState<T> {
  final String message;
  const ErrorState(this.message);
}
```

### 6. Use Dependency Injection

```dart
final userRepositoryProvider = Provider<UserRepository>((ref) {
  return UserRepositoryImpl(ref.watch(apiClientProvider));
});

final userBlocProvider = BlocProvider<UserBloc>((ref) {
  return UserBloc(ref.watch(getUserUseCaseProvider));
});
```

## Testing State Management

### Unit Testing BLoC

```dart
void main() {
  late CounterBloc bloc;
  
  setUp(() {
    bloc = CounterBloc();
  });
  
  test('initial state is 0', () {
    expect(bloc.state.count, 0);
  });
  
  test('increment increases count', () async {
    bloc.add(IncrementEvent());
    await Future.delayed(const Duration(milliseconds: 100));
    expect(bloc.state.count, 1);
  });
}
```

### Widget Testing with Provider

```dart
void main() {
  testWidgets('displays count', (tester) async {
    await tester.pumpWidget(
      ChangeNotifierProvider(
        create: (_) => CounterProvider(),
        child: const TestWidget(),
      ),
    );
    
    expect(find.text('Count: 0'), findsOneWidget);
  });
}
```

## Performance Considerations

### 1. Use Selectors

```dart
// Select only what you need
context.select((UserProvider p) => p.user.name);
```

### 2. Debounce State Changes

```dart
class SearchBloc extends Bloc<SearchEvent, SearchState> {
  SearchBloc() : super(const SearchState()) {
    on<SearchQueryChanged>(_onQueryChanged);
  }
  
  void _onQueryChanged(SearchQueryChanged event, Emitter<SearchState> emit) async {
    emit(state.copyWith(query: event.query, isLoading: true));
    
    await Future.delayed(const Duration(milliseconds: 300));
    
    final results = await _search(event.query);
    emit(state.copyWith(results: results, isLoading: false));
  }
}
```

### 3. Cache Expensive Computations

```dart
final filteredUsersProvider = Provider<List<User>>((ref) {
  final users = ref.watch(usersProvider);
  final query = ref.watch(searchQueryProvider);
  
  // Computed once when users or query changes
  return users.where((u) => u.name.contains(query)).toList();
});
```
