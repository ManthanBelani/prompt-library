# Widget Development Standards

## Purpose

This document provides standards and best practices for building high-quality Flutter widgets. Use these standards when creating new UI components or reviewing widget code.

## Widget Types

### StatelessWidget

Use when:
- UI depends only on final variables
- No internal state changes
- All data comes from parent widget

```dart
class UserAvatar extends StatelessWidget {
  final String imageUrl;
  final double size;
  
  const UserAvatar({
    super.key,
    required this.imageUrl,
    this.size = 40,
  });
  
  @override
  Widget build(BuildContext context) {
    return CircleAvatar(
      radius: size / 2,
      backgroundImage: NetworkImage(imageUrl),
    );
  }
}
```

### StatefulWidget

Use when:
- Widget maintains internal state
- Animation state needed
- User interaction affects UI

```dart
class LikeButton extends StatefulWidget {
  const LikeButton({super.key});
  
  @override
  State<LikeButton> createState() => _LikeButtonState();
}

class _LikeButtonState extends State<LikeButton> with SingleTickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _scale;
  bool _isLiked = false;
  
  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: const Duration(milliseconds: 200),
      vsync: this,
    );
    _scale = Tween<double>(begin: 1, end: 1.3).animate(
      CurvedAnimation(parent: _controller, curve: Curves.easeInOut),
    );
  }
  
  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
  
  void _toggleLike() {
    setState(() => _isLiked = !_isLiked);
    if (_isLiked) {
      _controller.forward().then((_) => _controller.reverse());
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: _toggleLike,
      child: ScaleTransition(
        scale: _scale,
        child: Icon(
          _isLiked ? Icons.favorite : Icons.favorite_border,
          color: _isLiked ? Colors.red : null,
        ),
      ),
    );
  }
}
```

## Widget Composition

### 1. Small, Focused Widgets

```dart
// Bad: Large widget
class SettingsPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Settings')),
      body: ListView(
        children: [
          // 50+ widgets
        ],
      ),
    );
  }
}

// Good: Composed widgets
class SettingsPage extends StatelessWidget {
  const SettingsPage({super.key});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: const SettingsAppBar(),
      body: const SettingsList(),
    );
  }
}

class SettingsList extends StatelessWidget {
  const SettingsList({super.key});
  
  @override
  Widget build(BuildContext context) {
    return ListView(
      children: const [
        ProfileSection(),
        NotificationsSection(),
        SecuritySection(),
        AboutSection(),
      ],
    );
  }
}
```

### 2. Reusable Components

```dart
// Custom button component
class AppButton extends StatelessWidget {
  final String text;
  final VoidCallback? onPressed;
  final bool isLoading;
  final ButtonStyle? style;
  
  const AppButton({
    super.key,
    required this.text,
    this.onPressed,
    this.isLoading = false,
    this.style,
  });
  
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: isLoading ? null : onPressed,
      style: style,
      child: isLoading
          ? const SizedBox(
              width: 20,
              height: 20,
              child: CircularProgressIndicator(strokeWidth: 2),
            )
          : Text(text),
    );
  }
}
```

### 3. Widget Factories

```dart
class CardFactory {
  static Widget createCard({
    required Widget child,
    VoidCallback? onTap,
    EdgeInsets? padding,
    Color? color,
  }) {
    return Card(
      color: color,
      child: InkWell(
        onTap: onTap,
        child: Padding(
          padding: padding ?? const EdgeInsets.all(16),
          child: child,
        ),
      ),
    );
  }
}
```

## Widget Testing

### Basic Widget Test

```dart
void main() {
  testWidgets('UserAvatar displays image', (tester) async {
    await tester.pumpWidget(
      const MaterialApp(
        home: UserAvatar(
          imageUrl: 'https://example.com/avatar.jpg',
          size: 40,
        ),
      ),
    );
    
    final avatar = find.byType(CircleAvatar);
    expect(avatar, findsOneWidget);
  });
}
```

### Testing Interactions

```dart
testWidgets('LikeButton toggles state', (tester) async {
  await tester.pumpWidget(
    const MaterialApp(home: LikeButton()),
  );
  
  expect(find.byIcon(Icons.favorite_border), findsOneWidget);
  
  await tester.tap(find.byType(LikeButton));
  await tester.pumpAndSettle();
  
  expect(find.byIcon(Icons.favorite), findsOneWidget);
});
```

## Performance Optimization

### 1. Use const Constructors

```dart
// Good: const constructor
class IconText extends StatelessWidget {
  final IconData icon;
  final String text;
  
  const IconText({
    super.key,
    required this.icon,
    required this.text,
  });
  
  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisSize: MainAxisSize.min,
      children: [
        Icon(icon), // const when possible
        const SizedBox(width: 8),
        Text(text),
      ],
    );
  }
}
```

### 2. Avoid Unnecessary Rebuilds

```dart
// Use RepaintBoundary for complex widgets
class ComplexChart extends StatelessWidget {
  const ComplexChart({super.key});
  
  @override
  Widget build(BuildContext context) {
    return RepaintBoundary(
      child: CustomPaint(
        painter: ChartPainter(),
      ),
    );
  }
}

// Use const for theme data
class ThemedWidget extends StatelessWidget {
  const ThemedWidget({super.key});
  
  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context); // Already optimized
    return Container(color: theme.primaryColor);
  }
}
```

### 3. List Item Optimization

```dart
// Bad: Creates new widgets for each item
ListView(
  children: items.map((item) => ItemWidget(item)).toList(),
);

// Good: Uses builder for virtualization
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(items[index]),
);

// Best: With cacheExtent for large lists
ListView.builder(
  itemCount: items.length,
  cacheExtent: 500, // Cache 500 pixels
  itemBuilder: (context, index) => ItemWidget(items[index]),
);
```

## Accessibility

### 1. Semantic Widgets

```dart
class AccessibleButton extends StatelessWidget {
  final String label;
  final VoidCallback onPressed;
  
  const AccessibleButton({
    super.key,
    required this.label,
    required this.onPressed,
  });
  
  @override
  Widget build(BuildContext context) {
    return Semantics(
      button: true,
      label: label,
      child: ElevatedButton(
        onPressed: onPressed,
        child: Text(label),
      ),
    );
  }
}
```

### 2. Proper Focus Handling

```dart
class SearchField extends StatelessWidget {
  const SearchField({super.key});
  
  @override
  Widget build(BuildContext context) {
    return TextField(
      autofocus: true,
      decoration: const InputDecoration(
        hintText: 'Search...',
        prefixIcon: Icon(Icons.search),
      ),
    );
  }
}
```

## Responsive Design

### 1. MediaQuery

```dart
class ResponsiveLayout extends StatelessWidget {
  final Widget mobile;
  final Widget tablet;
  final Widget desktop;
  
  const ResponsiveLayout({
    super.key,
    required this.mobile,
    required this.tablet,
    required this.desktop,
  });
  
  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.of(context).size.width;
    
    if (width < 600) return mobile;
    if (width < 900) return tablet;
    return desktop;
  }
}
```

### 2. LayoutBuilder

```dart
class AdaptiveWidget extends StatelessWidget {
  const AdaptiveWidget({super.key});
  
  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        if (constraints.maxWidth < 400) {
          return const MobileLayout();
        }
        return const DesktopLayout();
      },
    );
  }
}
```

## Theming

### 1. App Theme

```dart
ThemeData appTheme = ThemeData(
  useMaterial3: true,
  colorScheme: ColorScheme.fromSeed(
    seedColor: Colors.blue,
    brightness: Brightness.light,
  ),
  appBarTheme: const AppBarTheme(
    centerTitle: true,
    elevation: 0,
  ),
  cardTheme: CardTheme(
    elevation: 2,
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(12),
    ),
  ),
);
```

### 2. Text Theme

```dart
TextTheme textTheme = const TextTheme(
  headlineLarge: TextStyle(
    fontSize: 32,
    fontWeight: FontWeight.bold,
  ),
  titleMedium: TextStyle(
    fontSize: 16,
    fontWeight: FontWeight.w500,
  ),
  bodyMedium: TextStyle(fontSize: 14),
);
```

## Best Practices Summary

1. **Prefer StatelessWidget** when possible
2. **Use const constructors** everywhere
3. **Keep widgets small** and focused
4. **Extract reusable components**
5. **Write widget tests** for UI components
6. **Use RepaintBoundary** for complex widgets
7. **Handle loading/error states** explicitly
8. **Ensure accessibility** with Semantics
9. **Make widgets responsive** for all screen sizes
10. **Follow Material Design** or custom design system
