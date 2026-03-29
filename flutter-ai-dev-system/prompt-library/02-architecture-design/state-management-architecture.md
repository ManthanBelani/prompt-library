# State Management Architecture

## Purpose

Use this prompt to design and plan the state management layer for a Flutter application.

## Instructions for AI

1. Analyze app complexity
2. Recommend state management solution
3. Design state architecture
4. Plan state providers
5. Design state persistence
6. Plan state sharing between widgets

## User Input Format

- App complexity:
- Team experience:
- Performance requirements:
- Existing state management:

## Example Usage

**Request:** "Should I use Provider or Riverpod for my new Flutter app?"

**AI Response:**

### Recommendation: Riverpod

**Why Riverpod:**
1. **Compile-time safety** - No runtime provider errors
2. **Testing** - Easy to mock
3. **Performance** - Selective rebuilds
4. **Future** - Recommended by Flutter team

**Comparison:**
| Feature | Provider | Riverpod |
|---------|----------|----------|
| Null safety | Good | Excellent |
| Testing | Good | Excellent |
| Learning curve | Low | Medium |
| Performance | Good | Excellent |

**Migration path available if using Provider**
