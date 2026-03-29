# Flutter Project Context Generator

## Purpose

This document provides the framework for generating comprehensive context about a Flutter project. Use this when you need to understand an existing Flutter application before making changes, debugging issues, or planning new features.

## Context Generation Steps

### Step 1: Project Overview

**1.1 Basic Information**

Collect essential project information:
- **Project Name**: Name from pubspec.yaml
- **Flutter SDK Version**: `flutter --version`
- **Dart Version**: From Flutter version
- **Target Platforms**: iOS, Android, Web, Desktop (check platform folders)
- **Minimum OS Versions**: iOS min version, Android min SDK

**1.2 Project Structure**

Analyze the folder structure:
```
lib/
├── main.dart                 # Entry point
├── app/                      # App configuration
├── core/                     # Shared utilities
├── features/                 # Feature modules
│   └── feature_name/
│       ├── data/             # Data layer
│       ├── domain/           # Business logic
│       └── presentation/     # UI layer
├── shared/                   # Shared widgets
└── config/                   # Configuration
```

### Step 2: Architecture Analysis

**2.1 Architecture Pattern**

Identify the architecture pattern:
- Clean Architecture (data/domain/presentation)
- MVC (Model-View-Controller)
- MVVM (Model-View-ViewModel)
- Repository Pattern
- BLoC Pattern

**2.2 State Management**

Determine state management approach:
- **flutter_bloc**: BLoC pattern with Cubit/Bloc
- **provider**: Simple dependency injection
- **riverpod**: Compile-safe state management
- **get**: GetX routing and state
- **setState**: Basic StatefulWidget state
- **mixin**: InheritedWidget pattern

**2.3 Dependency Injection**

Check DI setup:
- get_it: Service locator
- injectable: Code generation
- Provider: Simple injection
- Manual: Constructor injection

### Step 3: Dependencies Analysis

**3.1 Key Dependencies**

From pubspec.yaml, identify:

**Networking:**
- dio: HTTP client
- http: Basic HTTP
- chopper: Type-safe HTTP
- retrofit: REST client

**Database:**
- sqflite: SQLite
- hive: NoSQL
- drift: Type-safe SQLite
- isar: High-performance NoSQL

**State Management:**
- flutter_bloc: BLoC pattern
- provider: Simple state
- riverpod: Modern state
- get: GetX

**UI Components:**
- flutter/material.dart: Material Design
- flutter/cupertino.dart: iOS style
- cached_network_image: Image caching
- shimmer: Loading placeholders
- flutter_svg: SVG support

**3.2 Dev Dependencies**

Check testing and development tools:
- flutter_test: Unit/Widget testing
- mockito: Mocking
- build_runner: Code generation
- flutter_lints: Linting

### Step 4: Navigation Analysis

**4.1 Routing System**

Identify navigation approach:
- Navigator 1.0: Basic navigation
- Navigator 2.0: Declarative routing
- go_router: Declarative routing
- auto_route: Code-generated routes
- get: GetX navigation

**4.2 Route Structure**

Document routes:
```dart
// Example route mapping
Routes:
  / → HomeScreen
  /login → LoginScreen
  /dashboard → DashboardScreen
  /profile/:id → ProfileScreen
  /settings → SettingsScreen
```

### Step 5: Data Layer Analysis

**5.1 API Integration**

Document API setup:
- Base URL
- Authentication method (Token, OAuth, etc.)
- Request/Response interceptors
- Error handling strategy

**5.2 Local Storage**

Identify storage solutions:
- SharedPreferences: Simple key-value
- Hive: NoSQL database
- SQLite: Relational database
- SecureStorage: Encrypted storage

### Step 6: Testing Setup

**6.1 Test Structure**

```
test/
├── unit/              # Unit tests
├── widget/            # Widget tests
├── integration/       # Integration tests
└── helpers/           # Test utilities
```

**6.2 Test Coverage**

Check coverage tools:
- flutter_test coverage
- codecov integration
- coverage reports

### Step 7: CI/CD Setup

**7.1 Pipeline Configuration**

Look for:
- .github/workflows/: GitHub Actions
- .gitlab-ci.yml: GitLab CI
- Jenkinsfile: Jenkins
- bitrise.yml: Bitrise
- codemagic.yaml: Codemagic

**7.2 Build Configuration**

Check:
- ios/Podfile: iOS dependencies
- android/app/build.gradle: Android config
- web/index.html: Web entry
- analysis_options.yaml: Linting

### Step 8: Performance Profile

**8.1 Optimization Setup**

Identify:
- Image caching strategy
- List virtualization (ListView.builder)
- Lazy loading patterns
- Code splitting

**8.2 Monitoring**

Check for:
- Firebase Analytics
- Crashlytics
- Sentry
- Custom analytics

## Context Template

Use this template to generate project context:

```markdown
## Project: [Project Name]

### Basic Info
- Flutter Version: [X.X.X]
- Dart Version: [X.X.X]
- Target Platforms: [iOS, Android, Web]
- Min iOS: [version]
- Min Android SDK: [version]

### Architecture
- Pattern: [Clean Architecture / MVC / MVVM]
- State Management: [BLoC / Provider / Riverpod / Other]
- DI: [get_it / Provider / Manual]

### Dependencies
- HTTP: [dio / http / Other]
- Database: [Hive / SQLite / Drift / Other]
- Navigation: [go_router / Navigator / GetX]

### Key Features
- Feature 1: [Description]
- Feature 2: [Description]

### Testing
- Framework: [flutter_test / Other]
- Mocking: [mockito / mocktail]

### CI/CD
- Platform: [GitHub Actions / GitLab / Other]
- Deployment: [App Store / Play Store / Both]
```

## Generating Context for Specific Tasks

### For Bug Fixing

Focus on:
1. Current Flutter/Dart version
2. Platform-specific code
3. State management implementation
4. Recent changes

### For New Feature

Focus on:
1. Architecture pattern
2. Existing feature structure
3. State management approach
4. API integration patterns

### For Performance

Focus on:
1. List implementations
2. Image loading
3. Database queries
4. State rebuilds

### For Security Review

Focus on:
1. Authentication flow
2. Data storage
3. API communication
4. Platform channels

## Tool Integration

### Automated Context Generation

Use Flutter tools:

```bash
# Get Flutter version
flutter --version

# Analyze code
flutter analyze

# List dependencies
flutter pub deps

# Check for outdated packages
flutter pub outdated

# Get project info
flutter doctor
```

### Code Analysis Scripts

Generate context automatically:

```dart
// Analyze project structure
Future<void> analyzeStructure() async {
  // List all Dart files
  // Analyze imports
  // Identify patterns
  // Generate report
}
```

## Best Practices

1. **Keep Context Updated**: Refresh context when project changes significantly
2. **Focus on Relevance**: Tailor context to the specific task
3. **Include Critical Info**: Always note Flutter/Dart versions
4. **Document Assumptions**: Note any inferred information
5. **Verify Accuracy**: Double-check version numbers and dependencies
