# Feature Architecture Planning

## Purpose

Use this prompt to plan and design a new feature in a Flutter application.

## Instructions for AI

1. Analyze feature requirements
2. Design feature architecture
3. Plan feature modules
4. Design data flow
5. Plan UI components
6. Design state management for feature

## User Input Format

- Feature requirements:
- Integration points:
- Existing features to connect:

## Example Usage

**Request:** "I'm adding a chat feature to my app. How should I structure it?"

**AI Response:**

### Chat Feature Architecture

```
lib/features/chat/
├── data/
│   ├── datasources/
│   │   ├── chat_local_datasource.dart
│   │   └── chat_remote_datasource.dart
│   ├── models/
│   │   ├── message_model.dart
│   │   └── chat_room_model.dart
│   └── repositories/
│       └── chat_repository_impl.dart
├── domain/
│   ├── entities/
│   │   ├── message.dart
│   │   └── chat_room.dart
│   ├── repositories/
│   │   └── chat_repository.dart
│   └── usecases/
│       ├── send_message.dart
│       ├── get_messages.dart
│       └── subscribe_messages.dart
└── presentation/
    ├── bloc/
    │   ├── chat_bloc.dart
    │   └── chat_event.dart
    ├── pages/
    │   ├── chat_list_page.dart
    │   └── chat_room_page.dart
    └── widgets/
        ├── message_bubble.dart
        └── chat_input.dart
```
