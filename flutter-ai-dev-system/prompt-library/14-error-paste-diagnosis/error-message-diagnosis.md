# Error Message Diagnosis

## Purpose

Use this prompt when you encounter any Flutter error and need instant diagnosis and fix.

## Instructions for AI

1. Parse the error message and identify the error type
2. Determine the Flutter/Dart version context
3. Identify the root cause
4. Provide immediate fix
5. Explain why the error occurred
6. Suggest prevention measures
7. Provide verification steps

## User Input Format

Please provide:
- The complete error message:
- Stack trace (if available):
- Flutter version:
- When the error occurs (build/run/time):

## Example Usage

**Developer Request:**
```
Error: Bad state: Future already completed
#0      _AsyncCompleter.complete (dart:async/future_impl.dart:31:31)
#1      Stream.first (dart:async/stream_impl.dart:1349:21)
#2      MyBloc.stream (lib/bloc/my_bloc.dart:45)
```

**AI Response:**

### Diagnosis

**Error Type**: Bad state: Future already completed

**Root Cause**: Attempting to complete a Future that has already been completed. This typically happens in Stream handling when trying to access stream values incorrectly.

### Fix

```dart
// Problematic code
class MyBloc extends Bloc<MyEvent, MyState> {
  StreamSubscription? _subscription;
  
  Future<void> _onLoad(LoadEvent event, Emitter<MyState> emit) async {
    // This causes the error - listening after stream is used
    final data = await _repository.getData().first; // ERROR!
  }
}

// Fix: Don't use .first on already completed future
Future<void> _onLoad(LoadEvent event, Emitter<MyState> emit) async {
  final data = await _repository.getData(); // Correct!
}
```

### Prevention
1. Don't call `.first` on a completed Future
2. Use `await` instead of stream methods for single values
3. Properly manage Stream subscriptions
