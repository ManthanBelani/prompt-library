# Project Full Context Analysis

## Purpose

Use this prompt when you need to understand an existing Flutter application comprehensively before making significant changes, debugging complex issues, or planning new features.

## Instructions for AI

1. Analyze the Flutter project's pubspec.yaml to understand dependencies, Flutter version, and SDK constraints
2. Examine the lib/ folder structure to identify the architecture pattern (Clean Architecture, MVC, BLoC, etc.)
3. Identify the state management approach (BLoC, Provider, Riverpod, GetX, setState)
4. Review the main.dart entry point to understand app initialization
5. Map out the navigation/routing system (go_router, Navigator, GetX)
6. Identify the data layer (API clients, database, local storage)
7. Note any third-party services integrated (Firebase, analytics, payments)
8. Review the test structure and coverage approach
9. Check for CI/CD configuration files
10. Look for environment configuration (dev, staging, prod)
11. Identify any platform-specific code (iOS, Android)
12. Document the folder naming conventions and code organization
13. Note any code generation setup (build_runner, freezed, json_serializable)
14. Check for security implementations (auth, encryption)
15. Provide a comprehensive summary with recommendations

## User Input Format

Please provide:

1. Flutter SDK version: 
2. Dart version:
3. Target platforms (iOS/Android/Web/Desktop):
4. List main dependencies from pubspec.yaml:
5. Architecture pattern used:
6. State management approach:
7. Main features of the app:
8. Any specific area of concern:

## Example Usage

**Developer Request:**
"I'm taking over a Flutter project and need to understand the entire codebase before I can start adding a new payment feature. The project uses BLoC for state management and has both iOS and Android apps."

**AI Response:**
Based on the context provided, here's a comprehensive analysis of the Flutter project:

### Project Overview
- Flutter SDK: Latest stable
- Architecture: Clean Architecture with BLoC pattern
- State Management: flutter_bloc with Cubit and Bloc

### Folder Structure
```
lib/
├── core/           # Shared utilities, constants, themes
├── data/           # Data layer (API, models, repositories)
├── domain/         # Business logic (entities, use cases)
├── presentation/   # UI layer (BLoCs, widgets, screens)
└── main.dart       # Entry point
```

### Key Recommendations for Payment Feature
1. Use existing repository pattern for API calls
2. Implement BLoC for payment state management
3. Follow Clean Architecture structure in new feature
4. Use secure storage for sensitive payment data
5. Implement platform channels for native payment SDKs if needed
