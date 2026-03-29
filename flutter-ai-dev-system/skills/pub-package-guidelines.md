# Pub Package Guidelines

## Purpose

This document provides guidelines for selecting, evaluating, and managing pub packages in Flutter projects. Use these guidelines when choosing dependencies or reviewing package choices.

## Package Selection Criteria

### 1. Popularity and Maintenance

Check for:
- **Pub points**: Aim for 140+ (out of 160)
- **Likes**: Higher is better
- **Recent updates**: Within last 6 months
- **GitHub activity**: Regular commits

```bash
# Check package info
flutter pub deps
dart pub show package_name
```

### 2. Compatibility

Check:
- **Dart SDK**: `sdk: '>=2.18.0 <3.0.0'`
- **Flutter SDK**: `flutter: '>=3.0.0'`
- **Platform support**: iOS, Android, Web, Desktop
- **Null safety**: Must be null-safe

### 3. License

Ensure compatible license:
- MIT
- BSD
- Apache 2.0
- Avoid: GPL, AGPL (may have copyleft issues)

## Recommended Packages by Category

### State Management

| Package | Use Case | Pros | Cons |
|---------|----------|------|------|
| flutter_bloc | Complex state | Powerful, testable | Boilerplate |
| provider | Simple state | Simple, small | Less structured |
| riverpod | Modern state | Type-safe, testable | Learning curve |
| get | All-in-one | Easy, fast | Less standard |

### Networking

| Package | Use Case | Pros | Cons |
|---------|----------|------|------|
| dio | HTTP client | Full-featured | Larger |
| http | Simple HTTP | Lightweight | Limited |
| chopper | Type-safe HTTP | Type-safe | Code gen |
| retrofit | REST client | Type-safe | Code gen |

### Local Storage

| Package | Use Case | Pros | Cons |
|---------|----------|------|------|
| hive | NoSQL | Fast, simple | Limited query |
| sqflite | SQLite | Full SQL | More setup |
| drift | Type-safe DB | Type-safe | Code gen |
| isar | High-perf NoSQL | Fast | Newer |

### UI Components

| Package | Use Case |
|---------|----------|
| cached_network_image | Image caching |
| shimmer | Loading placeholders |
| flutter_svg | SVG support |
| google_fonts | Custom fonts |
| flutter_animate | Animations |

### Navigation

| Package | Use Case | Pros | Cons |
|---------|----------|------|------|
| go_router | Declarative | Deep linking | Newer |
| auto_route | Code-gen routes | Type-safe | Code gen |
| get | All-in-one navigation | Easy | Less standard |

## Dependency Management

### 1. Version Constraints

```yaml
dependencies:
  # Specific version (preferred)
  provider: ^6.1.0
  
  # Range
  dio: '>=5.0.0 <6.0.0'
  
  # Any (avoid)
  http: any
```

### 2. Dev Dependencies

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  mocktail: ^1.0.0
  build_runner: ^2.4.0
  json_serializable: ^6.7.0
  flutter_lints: ^3.0.0
```

### 3. Dependency Overrides

```yaml
dependency_overrides:
  # Use local package
  my_package:
    path: ../my_package
  
  # Use specific version
  json_annotation:
    version: ^4.8.0
```

## Security Considerations

### 1. Check for Vulnerabilities

```bash
# Run security audit
dart pub outdated --mode=analysis
flutter pub outdated

# Check pub.dev for known issues
```

### 2. Package Security Checklist

- [ ] Check package popularity and maintenance
- [ ] Review source code on GitHub
- [ ] Check for network calls in package
- [ ] Verify license compatibility
- [ ] Check for transitive dependencies
- [ ] Look for obfuscated code

### 3. Minimize Dependencies

```dart
// Bad: Many small packages
dependencies:
  utils: ^1.0.0
  helper: ^1.0.0
  extensions: ^1.0.0

// Good: Fewer, well-maintained packages
dependencies:
  collection: ^1.18.0  // Built-in
```

## Performance Impact

### 1. APK Size

Large packages increase APK size:
- `firebase_analytics`: ~1MB
- `google_mobile_ads`: ~2MB
- `video_player`: ~1MB

### 2. Build Time

Some packages slow down builds:
- `build_runner` dependencies
- Code generation packages
- Heavy native dependencies

### 3. Runtime Performance

- Avoid: Regex packages (use Dart's RegExp)
- Prefer: Built-in solutions when possible
- Lazy load: Large packages when needed

## Version Management

### 1. Upgrade Strategy

```bash
# Check for updates
flutter pub outdated

# Upgrade all
flutter pub upgrade

# Upgrade specific
flutter pub upgrade provider

# Upgrade with constraints
flutter pub upgrade --major-versions
```

### 2. Deprecation Handling

When a package is deprecated:
1. Find recommended replacement
2. Plan migration
3. Check for breaking changes
4. Update in stages

### 3. Lock Files

Keep `pubspec.lock` in version control:
- Ensures consistent builds
- Shows exact versions used
- Helps reproduce issues

## Common Issues

### 1. Version Conflicts

```yaml
# Conflict resolution
dependencies:
  package_a:
    version: ^2.0.0  # requires package_c: ^1.0.0
  package_b:
    version: ^3.0.0  # requires package_c: ^2.0.0

# Solution: Override or find compatible versions
dependency_overrides:
  package_c: ^2.0.0
```

### 2. Platform Conflicts

```yaml
# Platform-specific packages
dependencies:
  firebase_core:
    sdk: flutter
  firebase_analytics:
    sdk: flutter
  # Conditional for desktop
  sqflite_common_ffi:
    dev: true
```

### 3. Missing Transitive Dependencies

```bash
# Fix missing deps
flutter pub get
dart pub deps
```

## Testing Considerations

### 1. Mock Dependencies

```dart
// Use mocktail for mocking
dev_dependencies:
  mocktail: ^1.0.0

// Mock example
class MockUserRepository extends Mock implements UserRepository {}
```

### 2. Fake Implementations

Some packages provide fake implementations:
```yaml
dev_dependencies:
  mockito: ^5.4.0
  build_runner: ^2.4.0
```

## Package Review Checklist

Before adding a package:

- [ ] Popularity: 100+ likes, 140+ pub points
- [ ] Maintenance: Updated in last 6 months
- [ ] Null safety: Full null safety
- [ ] License: Compatible
- [ ] Size: APK impact acceptable
- [ ] Alternatives: No better alternatives
- [ ] Security: No known vulnerabilities
- [ ] Documentation: Good docs
- [ ] Tests: Has tests
- [ ] Community: Active support
