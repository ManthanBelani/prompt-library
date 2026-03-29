# Project Widget Tree Analysis

## Purpose

Use this prompt to analyze and understand the widget hierarchy and UI structure of a Flutter application.

## Instructions for AI

1. Identify all StatelessWidget and StatefulWidget classes
2. Map parent-child widget relationships
3. Identify reusable widget components
4. Analyze widget state management approaches
5. Identify widget composition patterns
6. Document widget dependencies and data flow
7. Identify performance bottlenecks in widget tree
8. Note widget testing coverage
9. Provide optimization recommendations
10. Suggest widget refactoring opportunities

## User Input Format

- Main screens to analyze:
- Specific widgets of concern:
- Performance issues observed:

## Example Usage

**Request:** "My ListView is very slow with 1000 items"

**Response:**
Based on the widget tree analysis:

1. **Problem Identified**: ListView creates all widgets at once instead of using ListView.builder
2. **Root Cause**: Using ListView with children: instead of itemBuilder
3. **Solution**: Replace with ListView.builder for virtualization

```dart
// Before (slow)
ListView(
  children: items.map((e) => ItemWidget(e)).toList(),
)

// After (fast)
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(items[index]),
)
```
