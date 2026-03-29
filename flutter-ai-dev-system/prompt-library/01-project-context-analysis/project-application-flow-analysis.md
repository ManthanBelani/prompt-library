# Project Application Flow Analysis

## Purpose

Use this prompt to analyze and understand the data flow and navigation patterns in a Flutter application.

## Instructions for AI

1. Map out the main navigation routes
2. Identify data flow between screens
3. Analyze state management implementation
4. Document API call sequences
5. Identify data caching strategies
6. Map out authentication flow
7. Identify background task flows
8. Document error handling paths
9. Analyze user journey patterns

## User Input Format

- Screens/navigates to analyze:
- Specific flows of concern:
- Performance issues observed:

## Example Usage

**Request:** "How does the user authentication flow work in my Flutter app?"

**AI Response:**

### Authentication Flow Analysis

1. **Login Flow**:
   - LoginScreen → AuthBloc → API call → Token storage → HomeScreen
   
2. **Token Refresh Flow**:
   - API call → 401 → Refresh token → Retry original request
   
3. **Logout Flow**:
   - Logout event → Clear token → Navigate to LoginScreen

### Key Components
- AuthBloc handles authentication state
- Dio interceptor handles token refresh
- SecureStorage stores tokens
