# Widget UI Development

## Purpose

Use this prompt to build or implement Flutter widgets and UI components.

## Instructions for AI

1. Analyze the UI requirements and design specifications
2. Choose appropriate widget type (StatelessWidget vs StatefulWidget)
3. Design widget props/API
4. Implement widget following Flutter best practices
5. Add proper state management
6. Implement accessibility features
7. Handle responsive layouts
8. Add loading and error states
9. Follow design system/theme
10. Write widget tests

## User Input Format

- Widget description:
- Design specifications:
- State requirements:
- Responsive considerations:
- Design system to follow:

## Example Usage

**Request:** "Create a reusable login button with loading state"

**AI Response:**

```dart
class LoginButton extends StatefulWidget {
  final String text;
  final VoidCallback? onPressed;
  final bool isLoading;
  final ButtonStyle? style;

  const LoginButton({
    super.key,
    required this.text,
    this.onPressed,
    this.isLoading = false,
    this.style,
  });

  @override
  State<LoginButton> createState() => _LoginButtonState();
}

class _LoginButtonState extends State<LoginButton> {
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: widget.isLoading ? null : widget.onPressed,
      style: widget.style,
      child: widget.isLoading
          ? const SizedBox(
              width: 20,
              height: 20,
              child: CircularProgressIndicator(
                strokeWidth: 2,
                color: Colors.white,
              ),
            )
          : Text(widget.text),
    );
  }
}
```

**Usage:**
```dart
LoginButton(
  text: 'Login',
  isLoading: isLoading,
  onPressed: () => login(),
)
```
