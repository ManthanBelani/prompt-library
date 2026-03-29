# Performance Engineering

## Purpose

This document covers performance optimization techniques for Flutter applications. Use these guidelines when optimizing app speed, memory usage, or battery consumption.

## Performance Metrics

### Key Metrics to Monitor

1. **Frame Rate**: Target 60 FPS (16ms per frame)
2. **Startup Time**: Cold start < 2 seconds
3. **Memory Usage**: Peak < 200MB typical
4. **APK Size**: Target < 30MB for basic app
5. **Battery**: Minimal background drain

## Widget Performance

### 1. Avoid Unnecessary Rebuilds

```dart
// Bad: Rebuilds entire widget tree
class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final provider = context.watch<MyProvider>(); // Always rebuilds
    return Text(provider.value);
  }
}

// Good: Use Selector
class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final value = context.select<MyProvider, String>((p) => p.value);
    return Text(value);
  }
}

// Good: Use Consumer with child
class MyWidget extends StatelessWidget {
  const MyWidget({super.key, this.child});
  final Widget? child;
  
  @override
  Widget build(BuildContext context) {
    return Consumer<MyProvider>(
      builder: (context, provider, child) {
        return Column(
          children: [
            Text(provider.value),
            this.child, // Only rebuilds when child changes
          ],
        );
      },
      child: ExpensiveWidget(), // Won't rebuild
    );
  }
}
```

### 2. Use const Constructors

```dart
// Good: const when possible
class MyWidget extends StatelessWidget {
  const MyWidget({super.key});
  
  @override
  Widget build(BuildContext context) {
    return const Column(
      children: [
        Icon(Icons.star),
        SizedBox(height: 8),
        Text('Hello'),
      ],
    );
  }
}
```

### 3. RepaintBoundary

```dart
class ChartWidget extends StatelessWidget {
  const ChartWidget({super.key});
  
  @override
  Widget build(BuildContext context) {
    return RepaintBoundary(
      child: CustomPaint(
        painter: ExpensiveChartPainter(),
      ),
    );
  }
}
```

## List Performance

### 1. ListView.builder

```dart
// Bad: Creates all widgets at once
ListView(
  children: items.map((item) => ItemWidget(item)).toList(),
)

// Good: Builds visible items only
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(items[index]),
)
```

### 2. Item Caching

```dart
ListView.builder(
  itemCount: items.length,
  cacheExtent: 500, // Cache 500 pixels worth of items
  itemBuilder: (context, index) => ItemWidget(items[index]),
)
```

### 3. Separated Builder

```dart
ListView.separated(
  itemCount: items.length,
  separatorBuilder: (context, index) => const Divider(),
  itemBuilder: (context, index) => ItemWidget(items[index]),
)
```

## Image Performance

### 1. Cached Network Image

```dart
import 'package:cached_network_image/cached_network_image.dart';

Widget build(BuildContext context) {
  return CachedNetworkImage(
    imageUrl: 'https://example.com/image.jpg',
    placeholder: (context, url) => const CircularProgressIndicator(),
    errorWidget: (context, url, error) => const Icon(Icons.error),
    fadeInDuration: const Duration(milliseconds: 300),
    memCacheWidth: 200, // Resize for memory
  );
}
```

### 2. Image Compression

```dart
import 'dart:io';
import 'package:image/image.dart' as img;

Future<File> compressImage(File file, {int maxWidth = 800}) async {
  final bytes = await file.readAsBytes();
  final image = img.decodeImage(bytes);
  
  if (image == null) return file;
  
  // Resize if needed
  img.Image resized = image;
  if (image.width > maxWidth) {
    resized = img.copyResize(image, width: maxWidth);
  }
  
  // Compress
  final compressed = img.encodeJpg(resized, quality: 80);
  return File(file.path)..writeAsBytesSync(compressed);
}
```

## Memory Optimization

### 1. Dispose Resources

```dart
class MyWidget extends StatefulWidget {
  @override
  State<MyWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  late AnimationController _controller;
  late StreamSubscription _subscription;
  
  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this);
    _subscription = stream.listen((data) {});
  }
  
  @override
  void dispose() {
    _controller.dispose(); // Always dispose
    _subscription.cancel(); // Cancel subscriptions
    super.dispose();
  }
}
```

### 2. Use WeakReferences

```dart
class CallbackHolder {
  final List<VoidCallback> callbacks = [];
  
  void register(VoidCallback callback) {
    callbacks.add(callback);
  }
  
  void notify() {
    for (final callback in callbacks) {
      callback();
    }
  }
}
```

### 3. Limit List Size

```dart
// Don't keep unbounded lists in memory
class SearchHistory {
  final List<String> _history = [];
  static const int maxHistory = 50;
  
  void add(String query) {
    _history.insert(0, query);
    if (_history.length > maxHistory) {
      _history.removeLast();
    }
  }
}
```

## Database Performance

### 1. Query Optimization

```dart
// Use indexed columns
Future<List<User>> getUsersByCountry(String country) async {
  return await database.query(
    'users',
    where: 'country = ?',
    whereArgs: [country],
    // Use index if defined
    useIndexes: ['idx_country'],
  );
}

// Batch operations
Future<void> insertMany(List<Item> items) async {
  final batch = database.batch();
  for (final item in items) {
    batch.insert('items', item.toMap());
  }
  await batch.commit(noResult: true);
}
```

### 2. Pagination

```dart
Future<List<User>> getUsersPage(int page, {int pageSize = 20}) async {
  final offset = page * pageSize;
  return await database.query(
    'users',
    limit: pageSize,
    offset: offset,
  );
}
```

### 3. Caching Strategy

```dart
class UserCache {
  final Map<int, User> _cache = {};
  DateTime? _lastFetch;
  
  static const cacheDuration = Duration(minutes: 5);
  
  Future<User?> getUser(int id) async {
    if (_cache.containsKey(id) && _isValid()) {
      return _cache[id];
    }
    
    final user = await database.getUser(id);
    _cache[id] = user;
    return user;
  }
  
  bool _isValid() {
    return _lastFetch != null &&
        DateTime.now().difference(_lastFetch!) < cacheDuration;
  }
}
```

## Background Processing

### 1. Isolates for Heavy Computation

```dart
import 'dart:isolate';

// Heavy computation off main thread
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
  final results = message.items.map(_processItem).toList();
  message.sendPort.send(results);
}
```

### 2. Compute Function

```dart
import 'package:flutter/foundation.dart';

// Simple isolate usage
Future<String> computeHash(String data) async {
  return await compute(_heavyComputation, data);
}

String _heavyComputation(String data) {
  // Heavy computation
  return sha256.convert(utf8.encode(data)).toString();
}
```

## Build Performance

### 1. Code Generation

```dart
// Use build_runner efficiently
// Only rebuild what changed
dart run build_runner build --delete-conflicting-outputs

// Watch mode for development
dart run build_runner watch
```

### 2. Tree Shaking

```dart
// In pubspec.yaml
flutter:
  assets:
    - assets/images/
    - assets/data/
  # Don't include unused fonts
  fonts:
    - family: Roboto
      fonts:
        - asset: fonts/Roboto-Regular.ttf
```

## Profiling Tools

### 1. Flutter DevTools

```bash
# Start devtools
flutter doctor
flutter run

# In browser, open http://localhost:9100
```

### 2. Performance Overlay

```dart
// Enable performance overlay
void main() {
  debugPrintMarkNeedsLayoutStacks = true;
  debugPrintMarkNeedsPaintStacks = true;
  runApp(const MyApp());
}
```

### 3. Timeline View

Use DevTools Timeline to:
- Identify jank frames
- Find expensive operations
- Optimize rebuilds
