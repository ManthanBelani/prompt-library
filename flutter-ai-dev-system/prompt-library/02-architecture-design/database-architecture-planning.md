# Database Architecture Planning

## Purpose

Use this prompt to design and plan the database layer for a Flutter application.

## Instructions for AI

1. Analyze data requirements
2. Recommend database solution (Hive, SQLite, Drift, Isar)
3. Design data models
4. Plan migrations
5. Design query optimization
6. Plan caching strategy
7. Design error handling

## User Input Format

- Data storage requirements:
- Query patterns:
- Offline support needed:
- Performance requirements:

## Example Usage

**Request:** "I need offline support for my Flutter app. Which database should I use?"

**AI Response:**

### Recommended: Drift (SQLite)

**Pros:**
- Type-safe queries
- Reactive streams
- Good Flutter support
- SQL power

**Setup:**
```dart
// pubspec.yaml
dependencies:
  drift: ^2.14.0
  sqlite3_flutter_libs: ^0.5.0
  
dev_dependencies:
  drift_dev: ^2.14.0
  build_runner: ^2.4.0
```

**Model:**
```dart
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text()();
}
```
