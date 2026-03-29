# App Architecture Design

## Purpose

Use this prompt to design or review the overall architecture of a Flutter application.

## Instructions for AI

1. Analyze the feature requirements and complexity
2. Recommend appropriate architecture pattern (Clean Architecture, MVVM, BLoC)
3. Design the folder structure
4. Define layer responsibilities (data, domain, presentation)
5. Choose state management approach
6. Design dependency injection
7. Plan error handling strategy
8. Define API integration patterns
9. Design local storage approach
10. Plan navigation/routing
11. Define testing strategy per layer
12. Document architecture decisions

## User Input Format

- App type (e.g., E-commerce, Social Media, Enterprise):
- Features to implement:
- Team size (solo, small team, enterprise):
- Target platforms:
- Any existing architecture to migrate from:

## Example Usage

**Request:** "I'm building an e-commerce app with Flutter. What architecture should I use?"

**AI Response:**

### Recommended Architecture: Clean Architecture with BLoC

```
lib/
├── core/                    # Shared
│   ├── error/               # Failures, exceptions
│   ├── network/             # API client
│   └── utils/               # Helpers
├── features/
│   └── product/
│       ├── data/
│       │   ├── datasources/
│       │   ├── models/
│       │   └── repositories/
│       ├── domain/
│       │   ├── entities/
│       │   ├── repositories/
│       │   └── usecases/
│       └── presentation/
│           ├── bloc/
│           ├── pages/
│           └── widgets/
└── injection_container.dart
```

### State Management: flutter_bloc
- Use Bloc for complex state
- Use Cubit for simpler state

### Benefits for E-commerce:
1. Scalable for large teams
2. Testable at each layer
3. Clear separation of concerns
4. Easy to add new features
