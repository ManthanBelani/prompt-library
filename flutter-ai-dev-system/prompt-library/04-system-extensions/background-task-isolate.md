# Background Task with Isolates

## Purpose

Use this prompt to implement background processing using Dart Isolates.

## Instructions for AI

1. Analyze processing requirements
2. Determine when to use isolates
3. Implement isolate communication
4. Handle errors in isolates

## User Input Format

- Heavy computation type:
- Data size:
- Performance requirements:

## Example Usage

**Request:** "I need to process a large JSON file in the background."

**AI Response:**

### Isolate Implementation

```dart
import 'dart:isolate';

Future<List<ProcessedItem>> processItems(List<RawItem> items) async {
  final receivePort = ReceivePort();
  
  await Isolate.spawn(
    _processInBackground,
    _IsolateMessage(items, receivePort.sendPort),
  );
  
  final result = await receivePort.first as List<ProcessedItem>;
  return result;
}

void _processInBackground(_IsolateMessage message) {
  final results = message.items.map((item) {
    // Heavy processing
    return processItem(item);
  }).toList();
  
  message.sendPort.send(results);
}
```
