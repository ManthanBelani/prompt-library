# Flutter Task Classifier

## Purpose

This document provides the classification system for analyzing and categorizing Flutter development tasks. It helps determine the appropriate prompt category and approach for each user request.

## Classification Framework

### Level 1: Task Domain

Determine the primary domain of the task:

1. **Analysis** - Understanding existing code
2. **Design** - Planning and architecture
3. **Implementation** - Building new features
4. **Extension** - Adding system capabilities
5. **Improvement** - Refactoring existing code
6. **Discovery** - Finding missing features
7. **Validation** - Testing and QA
8. **Resolution** - Fixing bugs/errors
9. **Optimization** - Performance tuning
10. **Audit** - Security review
11. **Management** - Dependencies/packages
12. **Operations** - Deployment/DevOps
13. **Observability** - Monitoring/maintenance
14. **Diagnosis** - Error analysis

### Level 2: Technical Category

Map domain to technical category:

| Domain | Category | Folder |
|--------|----------|--------|
| Analysis | Context Analysis | 01-project-context-analysis |
| Design | Architecture Design | 02-architecture-design |
| Implementation | Development | 03-development-implementation |
| Extension | System Extensions | 04-system-extensions |
| Improvement | Refactoring | 05-refactoring-improvements |
| Discovery | Feature Suggestions | 06-feature-suggestions |
| Validation | Testing | 07-testing-validation |
| Resolution | Debugging | 08-debugging-errors |
| Optimization | Performance | 09-performance-optimization |
| Audit | Security | 10-security-review |
| Management | Dependencies | 11-package-dependency |
| Operations | Deployment | 12-deployment-devops |
| Observability | Monitoring | 13-monitoring-maintenance |
| Diagnosis | Error Diagnosis | 14-error-paste-diagnosis |

### Level 3: Specific Prompt

Select the specific prompt within the category based on:

- **Technical specificity**: What exactly needs to be done
- **Context hints**: What the user mentioned
- **Complexity level**: Simple vs complex task
- **Scope**: Single file vs entire application

## Keyword Analysis

### Analysis Keywords

```
analyze, understand, context, structure, overview,
examine, review, document, map, diagram, visualize
```

→ Route to: 01-project-context-analysis

**Sub-classification:**
- Full application → project-full-context-analysis.md
- Widget tree → project-widget-tree-analysis.md
- Flow → project-application-flow-analysis.md
- Structure → project-folder-structure-analysis.md
- Navigation → project-route-navigation-analysis.md
- Dependencies → project-package-dependency-analysis.md

### Design Keywords

```
architect, design, plan, structure, pattern,
organize, layout, model, schema, blueprint
```

→ Route to: 02-architecture-design

**Sub-classification:**
- App architecture → app-architecture-design.md
- Database → database-architecture-planning.md
- Feature → feature-architecture-planning.md
- Module → module-architecture-design.md
- State management → state-management-architecture.md
- Background task → background-task-architecture.md

### Implementation Keywords

```
build, create, implement, add, develop, make,
write, code, integrate, connect, setup
```

→ Route to: 03-development-implementation

**Sub-classification:**
- Widget/UI → widget-ui-development.md
- Feature → new-feature-implementation.md
- API → api-integration-development.md
- Business logic → business-logic-implementation.md
- BLoC/Controller → bloc-controller-structure.md
- Validation → form-validation-design.md

### Extension Keywords

```
extend, enhance, add capability, background,
notification, platform channel, native, isolate
```

→ Route to: 04-system-extensions

**Sub-classification:**
- Background task → background-task-isolate.md
- Data processing → background-data-processing.md
- Automation → automation-task-creation.md
- Platform channel → platform-channel-implementation.md
- Notification → notification-system-design.md
- Scheduler → scheduler-workmanager-jobs.md

### Improvement Keywords

```
refactor, improve, clean, optimize, reorganize,
restructure, simplify, enhance, upgrade
```

→ Route to: 05-refactoring-improvements

**Sub-classification:**
- Maintainability → code-maintainability-refactor.md
- Performance → performance-code-refactoring.md
- Widget size → large-widget-refactoring.md
- State → state-management-refactoring.md
- Logic → business-logic-separation.md
- Architecture → architecture-improvement-plan.md

### Discovery Keywords

```
suggest, recommend, find missing, detect,
improve, enhance, idea, opportunity, gap
```

→ Route to: 06-feature-suggestions

**Sub-classification:**
- Missing features → missing-feature-detection.md
- Performance → performance-improvement-suggestions.md
- System → system-enhancement-suggestions.md
- Architecture → architecture-upgrade-suggestions.md
- User flow → user-flow-improvement.md
- Mobile features → mobile-feature-ideas.md

### Testing Keywords

```
test, coverage, verify, validate, unit, widget,
integration, mock, stub, spy, assert
```

→ Route to: 07-testing-validation

**Sub-classification:**
- Unit tests → unit-testing-strategy.md
- Widget tests → widget-testing-plan.md
- Integration → integration-testing-plan.md
- API tests → api-testing-strategy.md
- Edge cases → edge-case-testing.md
- Coverage → test-coverage-review.md

### Debugging Keywords

```
debug, fix, error, issue, problem, bug, crash,
exception, fail, break, solve, troubleshoot
```

→ Route to: 08-debugging-errors

**Sub-classification:**
- Exception → flutter-exception-analysis.md
- Logs → log-file-debug-analysis.md
- Widget → widget-rendering-debug.md
- Platform → platform-specific-debugging.md
- State → state-management-debug.md
- Build → build-compile-error-analysis.md

### Performance Keywords

```
slow, fast, optimize, performance, speed,
memory, latency, throughput, efficient, cache
```

→ Route to: 09-performance-optimization

**Sub-classification:**
- Database → database-query-optimization.md
- Cache → flutter-cache-strategy.md
- Rebuild → state-rebuild-optimization.md
- Media → image-media-optimization.md
- API → api-response-optimization.md
- Memory → memory-usage-optimization.md

### Security Keywords

```
security, auth, permission, secure, encrypt,
vulnerability, threat, safe, trust, token
```

→ Route to: 10-security-review

**Sub-classification:**
- Authentication → authentication-flow-review.md
- Authorization → authorization-policy-review.md
- API → api-security-review.md
- Storage → data-storage-security.md
- HTTPS → secure-communication-https.md
- Sensitive data → sensitive-data-exposure-review.md

### Dependency Keywords

```
package, dependency, version, pubspec,
upgrade, conflict, resolve, add, remove
```

→ Route to: 11-package-dependency

**Sub-classification:**
- Analysis → pub-package-analysis.md
- Security → package-security-review.md
- Upgrade → package-upgrade-planning.md
- Performance → package-performance-impact.md
- Conflict → dependency-conflict-detection.md
- Replacement → package-replacement-suggestions.md

### Deployment Keywords

```
deploy, release, build, CI/CD, pipeline,
app store, play store, production, release
```

→ Route to: 12-deployment-devops

**Sub-classification:**
- Preparation → deployment-preparation-guide.md
- Environment → environment-configuration-review.md
- Workers → background-worker-setup.md
- CI/CD → ci-cd-pipeline-design.md
- App stores → app-store-play-store-deployment.md
- Variants → build-variant-configuration.md

### Monitoring Keywords

```
monitor, log, metric, alert, dashboard,
crashlytics, sentry, observability, health
```

→ Route to: 13-monitoring-maintenance

**Sub-classification:**
- Logging → application-logging-strategy.md
- Errors → error-monitoring-system.md
- Performance → performance-monitoring-plan.md
- Health → system-health-checks.md
- Maintenance → maintenance-automation-plan.md
- Stability → production-stability-review.md

### Error Diagnosis Keywords

```
error, exception, crash, stack trace, diagnose,
root cause, why, failed, thrown, unexpected
```

→ Route to: 14-error-paste-diagnosis

**Sub-classification:**
- Error message → error-message-diagnosis.md
- Exception → flutter-exception-explanation.md
- Stack trace → stack-trace-diagnosis.md
- Platform → platform-error-diagnosis.md
- Build → build-error-diagnosis.md
- Release → release-bug-diagnosis.md

## Classification Algorithm

### Step 1: Extract Keywords

```dart
List<String> extractKeywords(String request) {
  final words = request.toLowerCase().split(' ');
  return words.where(isSignificant).toList();
}
```

### Step 2: Score Categories

```dart
Map<String, int> scoreCategories(List<String> keywords) {
  final scores = <String, int>{};
  
  for (final keyword in keywords) {
    final category = keywordToCategory[keyword];
    if (category != null) {
      scores[category] = (scores[category] ?? 0) + 1;
    }
  }
  
  return scores;
}
```

### Step 3: Determine Primary Category

```dart
String determinePrimaryCategory(Map<String, int> scores) {
  if (scores.isEmpty) return '03-development-implementation';
  
  final sorted = scores.entries.toList()
    ..sort((a, b) => b.value.compareTo(a.value));
  
  return sorted.first.key;
}
```

### Step 4: Select Specific Prompt

```dart
String selectPrompt(String category, String request) {
  final hints = extractHints(request);
  return promptMapping[category][hints] ?? 
         defaultPrompts[category];
}
```

## Classification Examples

### Example 1

**Request:** "My Flutter app crashes when I load data from API"

**Classification:**
- Keywords: crashes, load, API
- Primary: Debugging/Error (14-error-paste-diagnosis)
- Specific: error-message-diagnosis.md
- Secondary: Performance (for data loading)

### Example 2

**Request:** "How should I structure my Flutter app with Clean Architecture?"

**Classification:**
- Keywords: structure, Clean Architecture
- Primary: Architecture Design (02-architecture-design)
- Specific: app-architecture-design.md
- Secondary: Context Analysis (to understand current state)

### Example 3

**Request:** "Best state management for my Flutter app in 2024?"

**Classification:**
- Keywords: state management, best
- Primary: Architecture Design (02-architecture-design)
- Specific: state-management-architecture.md

### Example 4

**Request:** "How to deploy Flutter app to both App Store and Play Store?"

**Classification:**
- Keywords: deploy, App Store, Play Store
- Primary: Deployment DevOps (12-deployment-devops)
- Specific: app-store-play-store-deployment.md

### Example 5

**Request:** "My ListView is very slow with 1000 items"

**Classification:**
- Keywords: slow, ListView, items
- Primary: Performance Optimization (09-performance-optimization)
- Specific: database-query-optimization.md (or state-rebuild-optimization.md)

## Confidence Scoring

### High Confidence (>80%)
- Multiple keywords from one category
- Clear technical context
- Specific tool/feature mentioned

### Medium Confidence (50-80%)
- Mixed keywords
- General technical context
- Some ambiguity in request

### Low Confidence (<50%)
- Few or no keywords
- Unclear technical context
- Vague or broad request

## Multi-Task Detection

### Detecting Multiple Tasks

```dart
List<Task> detectMultipleTasks(String request) {
  final tasks = <Task>[];
  
  // Check for explicit conjunctions
  if (request.contains(' and ')) {
    tasks.addAll(splitByConjunction(request, ' and '));
  }
  
  // Check for sequential indicators
  if (request.contains(' then ')) {
    tasks.addAll(splitSequentially(request));
  }
  
  return tasks;
}
```

### Handling Multi-Task Requests

1. Identify each distinct task
2. Classify each task separately
3. Determine execution order
4. Execute primary task first
5. Note secondary tasks for follow-up

## Edge Cases

### Edge Case 1: Conflicting Keywords

**Request:** "Optimize my app's security while improving performance"

- Both security (10) and performance (09) keywords
- Resolve by: Primary = more specific keyword, or first keyword

### Edge Case 2: No Keywords Match

**Request:** "Help me with my Flutter project"

- No keywords detected
- Default to: 03-development-implementation
- Ask for clarification

### Edge Case 3: Platform-Specific

**Request:** "My iOS build fails"

- Default to debugging/error category
- Include platform in context
- Route to: build-compile-error-analysis.md or platform-error-diagnosis.md

### Edge Case 4: Framework Version Specific

**Request:** "How to use Riverpod 2.0 in Flutter 3.16"

- Route to state management category
- Include version in context
- Use latest Riverpod patterns
