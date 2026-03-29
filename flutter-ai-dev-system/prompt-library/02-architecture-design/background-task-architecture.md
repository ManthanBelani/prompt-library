# Background Task Architecture

## Purpose

Use this prompt to design background processing and tasks in Flutter.

## Instructions for AI

1. Analyze background task requirements
2. Recommend background processing solution
3. Design task queue architecture
4. Plan scheduling
5. Design error handling for background tasks

## User Input Format

- Background task types:
- Scheduling requirements:
- Offline requirements:

## Example Usage

**Request:** "How do I sync data in the background when the app is closed?"

**AI Response:**

### Recommended: WorkManager

**Package:** `workmanager`

**Setup:**
```dart
// pubspec.yaml
dependencies:
  workmanager: ^0.5.0

// main.dart
void main() {
  Workmanager().initialize(
    callbackDispatcher,
    isInDebugMode: true,
  );
  runApp(MyApp());
}
```

**Define Task:**
```dart
@pragma('vm:entry-point')
void callbackDispatcher() {
  Workmanager().execute((task, inputData) async {
    // Background work
    await syncData();
  });
}
```

**Schedule Task:**
```dart
Workmanager().registerPeriodicTask(
  'syncTask',
  'syncData',
  frequency: const Duration(hours: 1),
);
```
