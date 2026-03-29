# Mobile Security Best Practices

## Purpose

This document covers security best practices for Flutter mobile applications. Use these guidelines when implementing authentication, data storage, network communication, or any security-sensitive features.

## Authentication

### 1. Secure Token Storage

```dart
// Use flutter_secure_storage for tokens
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class SecureTokenStorage {
  final FlutterSecureStorage _storage;
  
  SecureTokenStorage() : _storage = const FlutterSecureStorage(
    aOptions: AndroidOptions(
      encryptedSharedPreferences: true,
    ),
    iOptions: IOSOptions(
      accessibility: KeychainAccessibility.first_unlock_this_device,
    ),
  );
  
  Future<void> saveToken(String token) async {
    await _storage.write(key: 'auth_token', value: token);
  }
  
  Future<String?> getToken() async {
    return await _storage.read(key: 'auth_token');
  }
  
  Future<void> deleteToken() async {
    await _storage.delete(key: 'auth_token');
  }
}
```

### 2. Biometric Authentication

```dart
import 'package:local_auth/local_auth.dart';

class BiometricAuth {
  final LocalAuthentication _auth = LocalAuthentication();
  
  Future<bool> canAuthenticate() async {
    final canAuthenticate = await _auth.canCheckBiometrics;
    final isDeviceSupported = await _auth.isDeviceSupported();
    return canAuthenticate && isDeviceSupported;
  }
  
  Future<bool> authenticate() async {
    try {
      return await _auth.authenticate(
        localizedReason: 'Please authenticate to access the app',
        options: const AuthenticationOptions(
          stickyAuth: true,
          biometricOnly: false,
        ),
      );
    } catch (e) {
      return false;
    }
  }
}
```

### 3. Session Management

```dart
class SessionManager {
  DateTime? _sessionStart;
  Duration sessionTimeout = const Duration(minutes: 30);
  
  bool isSessionValid() {
    if (_sessionStart == null) return false;
    return DateTime.now().difference(_sessionStart!) < sessionTimeout;
  }
  
  void startSession() {
    _sessionStart = DateTime.now();
  }
  
  void refreshSession() {
    if (isSessionValid()) {
      _sessionStart = DateTime.now();
    }
  }
  
  void endSession() {
    _sessionStart = null;
  }
}
```

## Data Storage Security

### 1. Secure Shared Preferences

```dart
// For sensitive data, use encrypted storage
class SecurePreferences {
  final FlutterSecureStorage _secure = const FlutterSecureStorage();
  
  Future<void> saveSensitive(String key, String value) async {
    await _secure.write(key: key, value: value);
  }
  
  Future<String?> getSensitive(String key) async {
    return await _secure.read(key: key);
  }
  
  Future<void> deleteSensitive(String key) async {
    await _secure.delete(key: key);
  }
}

// Never store sensitive data in regular SharedPreferences
// Bad:
SharedPreferences prefs = await SharedPreferences.getInstance();
prefs.setString('password', 'secret'); // DON'T DO THIS
```

### 2. Encrypted Database

```dart
// Use encrypted database for local sensitive data
import 'package:sqflite_sqlcipher/sqflite.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class EncryptedDatabase {
  static Future<Database> open(String dbName) async {
    final secureStorage = FlutterSecureStorage();
    final password = await secureStorage.read(key: 'db_password');
    
    return await openDatabase(
      dbName,
      version: 1,
      onCreate: (db, version) async {
        // Create tables
      },
      password: password,
    );
  }
}
```

### 3. Secure File Storage

```dart
import 'dart:io';
import 'package:path_provider/path_provider.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class SecureFileStorage {
  final FlutterSecureStorage _secure = const FlutterSecureStorage();
  
  Future<Directory> get _secureDirectory async {
    final dir = await getApplicationDocumentsDirectory();
    return dir;
  }
  
  Future<File> writeSecureFile(String filename, List<int> data) async {
    final dir = await _secureDirectory;
    final file = File('${dir.path}/$filename');
    return await file.writeAsBytes(data);
  }
  
  Future<List<int>?> readSecureFile(String filename) async {
    try {
      final dir = await _secureDirectory;
      final file = File('${dir.path}/$filename');
      return await file.readAsBytes();
    } catch (e) {
      return null;
    }
  }
}
```

## Network Security

### 1. HTTPS Enforcement

```dart
class ApiClient {
  Dio _dio = Dio(BaseOptions(
    baseUrl: 'https://api.example.com',
    validateStatus: (status) => true,
  ));
  
  void configureSecurity() {
    _dio.interceptors.add(InterceptorsWrapper(
      onRequest: (options, handler) {
        // Force HTTPS
        if (!options.uri.toString().startsWith('https')) {
          return handler.reject(
            DioException(
              requestOptions: options,
              error: 'HTTPS required',
            ),
          );
        }
        return handler.next(options);
      },
    ));
  }
}
```

### 2. Certificate Pinning

```dart
class PinnedDio {
  Dio createPinnedDio() {
    final dio = Dio();
    
    dio.interceptors.add(CertPinInterceptor(
      pinnedCertificates: [
        // SHA-256 fingerprint of certificate
        'sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=',
      ],
    ));
    
    return dio;
  }
}
```

### 3. Request/Response Encryption

```dart
import 'package:encrypt/encrypt.dart';

class EncryptedApiClient {
  final Key key;
  final IV iv;
  
  EncryptedApiClient()
      : key = Key.fromSecureRandom(32),
        iv = IV.fromSecureRandom(16);
  
  String encryptData(String plainText) {
    final encrypter = Encrypter(AES(key));
    final encrypted = encrypter.encrypt(plainText, iv: iv);
    return encrypted.base64;
  }
  
  String decryptData(String encryptedText) {
    final encrypter = Encrypter(AES(key));
    final decrypted = encrypter.decrypt64(encryptedText, iv: iv);
    return decrypted;
  }
}
```

## Input Validation

### 1. Form Validation

```dart
class LoginFormValidator {
  String? validateEmail(String? value) {
    if (value == null || value.isEmpty) {
      return 'Email is required';
    }
    
    final emailRegex = RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$');
    if (!emailRegex.hasMatch(value)) {
      return 'Enter a valid email';
    }
    
    return null;
  }
  
  String? validatePassword(String? value) {
    if (value == null || value.isEmpty) {
      return 'Password is required';
    }
    
    if (value.length < 8) {
      return 'Password must be at least 8 characters';
    }
    
    return null;
  }
}
```

### 2. Sanitize Input

```dart
class InputSanitizer {
  static String sanitize(String input) {
    // Remove HTML tags
    String sanitized = input.replaceAll(RegExp(r'<[^>]*>'), '');
    
    // Remove SQL injection patterns
    sanitized = sanitized.replaceAll(RegExp(r'(\b(SELECT|INSERT|UPDATE|DELETE|DROP|UNION)\b)', caseSensitive: false), '');
    
    // Trim whitespace
    return sanitized.trim();
  }
}
```

## Code Obfuscation

### 1. Enable Proguard/R8

```gradle
// android/app/build.gradle
android {
    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

### 2. Obfuscation Rules

```proguard
# Keep model classes
-keep class com.example.app.data.model.** { *; }

# Keep Flutter specific
-keep class io.flutter.app.** { *; }
-keep class io.flutter.plugin.** { *; }

# Keep encryption classes
-keep class javax.crypto.** { *; }
-keep class com.example.app.security.** { *; }
```

## Platform Security

### 1. iOS Keychain

```swift
// Use Keychain for sensitive data on iOS
import Security

func saveToKeychain(key: String, data: Data) -> Bool {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrAccount as String: key,
        kSecValueData as String: data
    ]
    
    SecItemDelete(query as CFDictionary)
    let status = SecItemAdd(query as CFDictionary, nil)
    return status == errSecSuccess
}
```

### 2. Android Keystore

```kotlin
// Use Android Keystore for cryptographic keys
val keyStore = KeyStore.getInstance("AndroidKeyStore")
keyStore.load(null)

val keyGenerator = KeyGenerator.getInstance(
    KeyProperties.KEY_ALGORITHM_AES,
    "AndroidKeyStore"
)

val keyGenSpec = KeyGenParameterSpec.Builder(
    "my_key_alias",
    KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
)
    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
    .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
    .setKeySize(256)
    .build()

keyGenerator.init(keyGenSpec)
val key = keyGenerator.generateKey()
```

## Security Checklist

- [ ] Use HTTPS for all network requests
- [ ] Store tokens in secure storage (Keychain/Keystore)
- [ ] Implement biometric authentication
- [ ] Validate all user input
- [ ] Encrypt sensitive local data
- [ ] Enable Proguard/R8 for release builds
- [ ] Implement certificate pinning
- [ ] Use secure random number generation
- [ ] Implement session timeout
- [ ] Log security events (without sensitive data)
- [ ] Regular security audits
- [ ] Keep dependencies updated
- [ ] Use CAPTCHA for sensitive operations
- [ ] Implement rate limiting
