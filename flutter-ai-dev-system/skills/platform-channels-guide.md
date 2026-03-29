# Platform Channels Guide

## Purpose

This document covers the implementation of platform channels for native communication between Flutter and iOS/Android. Use this guide when implementing native features, native SDKs, or performance-critical code.

## Platform Channels Overview

### Channel Types

1. **MethodChannel** - Request-response communication
2. **EventChannel** - Stream of events
3. **BasicMessageChannel** - Simple message passing

## MethodChannel Implementation

### 1. Dart Side

```dart
import 'package:flutter/services.dart';

class NativeChannel {
  static const _channel = MethodChannel('com.example.app/native');
  
  // Call native method
  Future<String> getNativeData() async {
    try {
      final result = await _channel.invokeMethod<String>('getNativeData');
      return result ?? '';
    } on PlatformException catch (e) {
      throw NativeException(e.message ?? 'Failed to get native data');
    }
  }
  
  // Call with parameters
  Future<bool> sendToNative(String message, int value) async {
    try {
      final result = await _channel.invokeMethod<bool>(
        'sendToNative',
        {'message': message, 'value': value},
      );
      return result ?? false;
    } on PlatformException catch (e) {
      throw NativeException(e.message ?? 'Failed to send to native');
    }
  }
  
  // Call native method with arguments
  Future<Map<String, dynamic>> processData(Map<String, dynamic> data) async {
    final result = await _channel.invokeMethod('processData', data);
    return Map<String, dynamic>.from(result ?? {});
  }
}
```

### 2. iOS Swift Implementation

```swift
import Flutter

class NativePlugin: NSObject, FlutterPlugin {
    static func register(with registrar: FlutterPluginRegistrar) {
        let channel = FlutterMethodChannel(
            name: "com.example.app/native",
            binaryMessenger: registrar.messenger()
        )
        let instance = NativePlugin()
        registrar.addMethodCallDelegate(instance, channel: channel)
    }
    
    func handle(_ call: FlutterMethodCall, result: @escaping FlutterResult) {
        switch call.method {
        case "getNativeData":
            result(getNativeData())
        case "sendToNative":
            if let args = call.arguments as? [String: Any],
               let message = args["message"] as? String,
               let value = args["value"] as? Int {
                result(sendToNative(message: message, value: value))
            } else {
                result(FlutterError(code: "INVALID_ARGS", message: nil, details: nil))
            }
        case "processData":
            if let data = call.arguments as? [String: Any] {
                result(processData(data))
            } else {
                result(FlutterError(code: "INVALID_ARGS", message: nil, details: nil))
            }
        default:
            result(FlutterMethodNotImplemented)
        }
    }
    
    private func getNativeData() -> String {
        return "Native data from iOS"
    }
    
    private func sendToNative(message: String, value: Int) -> Bool {
        print("Received: \(message), \(value)")
        return true
    }
    
    private func processData(_ data: [String: Any]) -> [String: Any] {
        // Process data
        return ["processed": true, "result": "OK"]
    }
}
```

### 3. Android Kotlin Implementation

```kotlin
import io.flutter.embedding.engine.plugins.FlutterPlugin
import io.flutter.plugin.common.MethodCall
import io.flutter.plugin.common.MethodChannel
import io.flutter.plugin.common.MethodChannel.MethodCallHandler
import io.flutter.plugin.common.MethodChannel.Result

class NativePlugin : FlutterPlugin, MethodCallHandler {
    private lateinit var channel: MethodChannel

    override fun onAttachedToEngine(flutterPluginBinding: FlutterPluginBinding) {
        channel = MethodChannel(flutterPluginBinding.binaryMessenger, "com.example.app/native")
        channel.setMethodCallHandler(this)
    }

    override fun onMethodCall(call: MethodCall, result: Result) {
        when (call.method) {
            "getNativeData" -> result.success(getNativeData())
            "sendToNative" -> {
                val message = call.argument<String>("message")
                val value = call.argument<Int>("value")
                if (message != null && value != null) {
                    result.success(sendToNative(message, value))
                } else {
                    result.error("INVALID_ARGS", "Invalid arguments", null)
                }
            }
            "processData" -> {
                val data = call.arguments as? Map<String, Any>
                if (data != null) {
                    result.success(processData(data))
                } else {
                    result.error("INVALID_ARGS", "Invalid arguments", null)
                }
            }
            else -> result.notImplemented()
        }
    }

    private fun getNativeData(): String = "Native data from Android"

    private fun sendToNative(message: String, value: Int): Boolean {
        Log.d("NativePlugin", "Received: $message, $value")
        return true
    }

    private fun processData(data: Map<String, Any>): Map<String, Any> {
        return mapOf("processed" to true, "result" to "OK")
    }
}
```

## EventChannel Implementation

### 1. Dart Side - Receiving Events

```dart
import 'dart:async';

class NativeEvents {
  static const _channel = EventChannel('com.example.app/events');
  
  Stream<dynamic> get eventStream {
    return _channel.receiveBroadcastStream();
  }
  
  Stream<NativeEvent> get nativeEvents {
    return _channel.receiveBroadcastStream().map((event) {
      return NativeEvent.fromMap(Map<String, dynamic>.from(event));
    });
  }
}

class NativeEvent {
  final String type;
  final dynamic data;
  
  NativeEvent({required this.type, this.data});
  
  factory NativeEvent.fromMap(Map<String, dynamic> map) {
    return NativeEvent(
      type: map['type'] as String,
      data: map['data'],
    );
  }
}
```

### 2. iOS Swift - Sending Events

```swift
class EventStreamHandler: NSObject, FlutterStreamHandler {
    private var eventSink: FlutterEventSink?
    
    func onListen(withArguments arguments: Any?, eventSink events: @escaping FlutterEventSink) -> FlutterError? {
        self.eventSink = events
        // Start sending events
        return nil
    }
    
    func onCancel(withArguments arguments: Any?) -> FlutterError? {
        eventSink = nil
        return nil
    }
    
    func sendEvent(_ event: [String: Any]) {
        eventSink?(event)
    }
}
```

## Error Handling

### 1. Platform Exception Handling

```dart
class NativeException implements Exception {
  final String message;
  final String? code;
  
  NativeException(this.message, {this.code});
  
  @override
  String toString() => 'NativeException: $message (code: $code)';
}

Future<void> callNative() async {
  try {
    final result = await nativeChannel.getNativeData();
  } on PlatformException catch (e) {
    // Handle platform-specific errors
    switch (e.code) {
      case 'NOT_AVAILABLE':
        throw FeatureNotAvailableException(e.message);
      case 'PERMISSION_DENIED':
        throw PermissionDeniedException(e.message);
      default:
        throw NativeException(e.message, code: e.code);
    }
  }
}
```

## Best Practices

### 1. Channel Naming Convention

```dart
// Use reverse domain notation
static const _channel = MethodChannel('com.example.app.feature_name');
```

### 2. Type Conversion

```dart
// Dart to Native type mapping
// int -> Int
// double -> Double
// String -> String
// bool -> Bool
// List -> Array
// Map -> Dictionary
// Uint8List -> FlutterStandardTypedData (Byte data)
```

### 3. Background Processing

```dart
// Use compute for heavy tasks
import 'package:flutter/foundation.dart';

Future<dynamic> heavyNativeOperation(List<int> data) async {
  // This runs on background isolate
  return await compute(_processData, data);
}

dynamic _processData(List<int> data) {
  // Heavy computation
  return data.map((e) => e * 2).toList();
}
```

### 4. Cleanup

```dart
class NativeChannelHandler {
  MethodChannel? _channel;
  
  void dispose() {
    _channel?.setMethodCallHandler(null);
    _channel = null;
  }
}
```

### 5. Testing

```dart
// Mock platform channel for testing
class MockMethodChannel {
  final Map<String, dynamic> responses = {};
  
  void setMockMethodCallHandler(
    Future<dynamic>? Function(MethodCall call) handler,
  ) {
    // Mock implementation
  }
}
```

## Use Cases

### 1. Native SDK Integration

- Payment SDKs (Stripe, PayPal)
- Analytics (Firebase, Mixpanel)
- Authentication (Biometrics)

### 2. Hardware Access

- Camera
- GPS/Location
- Bluetooth
- NFC

### 3. Performance

- Image processing
- Video encoding
- Cryptography
- Database operations
