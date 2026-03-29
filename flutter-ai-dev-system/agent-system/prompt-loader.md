# Flutter Prompt Loader

## Purpose

This document provides the system for loading, caching, and managing the Flutter AI prompt library. It ensures efficient access to prompts and maintains consistency across the development system.

## Loading Mechanisms

### 1. Direct File Loading

Prompts are stored as markdown files organized by category:

```
flutter-ai-dev-system/
└── prompt-library/
    ├── 01-project-context-analysis/
    │   └── *.md
    ├── 02-architecture-design/
    │   └── *.md
    └── ... (other categories)
```

**Loading a single prompt:**
```dart
// Example loading mechanism
class PromptLoader {
  String loadPrompt(String category, String promptName) {
    final path = 'prompt-library/$category/$promptName.md';
    return File(path).readAsStringSync();
  }
}
```

### 2. Category-Based Loading

Load all prompts in a category:

```dart
class CategoryLoader {
  List<String> loadCategoryPrompts(String category) {
    final dir = Directory('prompt-library/$category');
    return dir.listSync()
        .where((f) => f.path.endsWith('.md'))
        .map((f) => File(f.path).readAsStringSync())
        .toList();
  }
}
```

### 3. Search-Based Loading

Find prompts by keyword:

```dart
class PromptSearch {
  List<PromptMatch> search(String query) {
    // Search across all prompt files
    // Return matching prompts with relevance score
  }
}
```

## Prompt Structure

### Standard Prompt Sections

Every prompt follows this structure:

```markdown
# Prompt Title

## Purpose
When and why to use this prompt

## Instructions for AI
1. Rule one
2. Rule two
... (up to 15 rules)

## User Input Format
Template for what information to provide

## Example Usage
Realistic scenario with request and response
```

### Section Parsing

```dart
class PromptParser {
  Prompt parse(String content) {
    return Prompt(
      title: extractTitle(content),
      purpose: extractSection(content, 'Purpose'),
      instructions: extractInstructions(content),
      inputFormat: extractSection(content, 'User Input Format'),
      example: extractSection(content, 'Example Usage'),
    );
  }
}
```

## Caching Strategy

### 1. In-Memory Cache

```dart
class PromptCache {
  final Map<String, Prompt> _cache = {};
  
  Prompt? get(String key) => _cache[key];
  
  void put(String key, Prompt prompt) {
    _cache[key] = prompt;
  }
  
  void invalidate() => _cache.clear();
}
```

### 2. Cache Invalidation Rules

- **Time-based**: Refresh every 24 hours
- **File-based**: Watch for file changes
- **Manual**: Allow explicit cache clear

### 3. Cache Warming

Preload frequently used prompts:
- Error diagnosis prompts
- Architecture design prompts
- Deployment prompts

## Organization System

### Category Mapping

| Category ID | Category Name | Use Case |
|-------------|---------------|----------|
| 01 | project-context-analysis | Understanding codebase |
| 02 | architecture-design | Planning features |
| 03 | development-implementation | Building features |
| 04 | system-extensions | Advanced functionality |
| 05 | refactoring-improvements | Code improvement |
| 06 | feature-suggestions | Finding improvements |
| 07 | testing-validation | Test coverage |
| 08 | debugging-errors | Bug fixing |
| 09 | performance-optimization | Speed improvement |
| 10 | security-review | Security audit |
| 11 | package-dependency | Package management |
| 12 | deployment-devops | Production deployment |
| 13 | monitoring-maintenance | Production monitoring |
| 14 | error-paste-diagnosis | Error analysis |

### Prompt Naming Convention

- Use kebab-case: `project-full-context-analysis.md`
- Include category prefix in folder name
- Use descriptive, action-oriented names

## Dynamic Prompt Loading

### 1. Context-Aware Loading

Load prompts based on project context:

```dart
class ContextAwareLoader {
  Prompt loadForContext(ProjectContext context) {
    // Determine appropriate prompts based on:
    // - Flutter version
    // - State management used
    // - Architecture pattern
    // - Target platforms
  }
}
```

### 2. Skill Document Loading

Load relevant skill documents alongside prompts:

```dart
class SkillLoader {
  List<String> loadRelevantSkills(TaskType task) {
    switch (task) {
      case TaskType.architecture:
        return ['flutter-architecture-principles.md'];
      case TaskType.performance:
        return ['performance-engineering.md'];
      // ...
    }
  }
}
```

## Integration with AI

### 1. Prompt Template Variables

Support dynamic variables in prompts:

```markdown
## User Input Format
- Flutter version: {{flutter_version}}
- State management: {{state_management}}
- Target platforms: {{target_platforms}}
```

### 2. Variable Substitution

```dart
class PromptTemplate {
  String substitute(String content, Map<String, String> variables) {
    var result = content;
    variables.forEach((key, value) {
      result = result.replaceAll('{{$key}}', value);
    });
    return result;
  }
}
```

### 3. Prompt Chaining

Support combining multiple prompts:

```dart
class PromptChain {
  List<Prompt> chain(List<String> promptNames) {
    // Load prompts in sequence
    // Each prompt's output feeds into the next
  }
}
```

## Best Practices

### Loading Optimization

1. **Lazy Loading**: Load prompts on demand
2. **Preloading**: Preload common prompt categories
3. **Caching**: Cache loaded prompts in memory
4. **Indexing**: Maintain a prompt index for fast search

### Quality Assurance

1. **Validation**: Ensure all prompts follow the standard format
2. **Completeness**: Verify all sections are present
3. **Code Examples**: Check code examples compile
4. **Links**: Verify internal links are correct

### Maintenance

1. **Versioning**: Version the prompt library
2. **Changelog**: Track changes to prompts
3. **Deprecation**: Mark obsolete prompts clearly
4. **Migration**: Provide migration guides for updates

## Prompt Index

### Quick Reference Index

```
error-diagnosis: 14-error-paste-diagnosis/error-message-diagnosis.md
deployment: 12-deployment-devops/deployment-preparation-guide.md
architecture: 02-architecture-design/app-architecture-design.md
performance: 09-performance-optimization/database-query-optimization.md
security: 10-security-review/authentication-flow-review.md
testing: 07-testing-validation/unit-testing-strategy.md
refactoring: 05-refactoring-improvements/code-maintainability-refactor.md
debugging: 08-debugging-errors/flutter-exception-analysis.md
monitoring: 13-monitoring-maintenance/application-logging-strategy.md
```

## Usage Examples

### Example 1: Loading a Specific Prompt

```dart
// Load error diagnosis prompt
final prompt = promptLoader.load(
  '14-error-paste-diagnosis',
  'error-message-diagnosis.md'
);
```

### Example 2: Loading Category

```dart
// Load all debugging prompts
final prompts = categoryLoader.load('08-debugging-errors');
```

### Example 3: Search and Load

```dart
// Find and load performance-related prompts
final results = searchEngine.search('performance optimization');
final prompt = promptLoader.load(results.first);
```

### Example 4: Context-Aware Load

```dart
// Load prompts based on project context
final prompts = contextAwareLoader.loadForProject(
  ProjectContext(
    flutterVersion: '3.16.0',
    stateManagement: 'flutter_bloc',
    architecture: 'clean_architecture',
    platforms: ['ios', 'android'],
  )
);
```
