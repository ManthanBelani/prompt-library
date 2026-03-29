# Flutter AI Agent Router

## Purpose

This document provides the routing logic for directing AI requests to the appropriate prompt category and specialist agent based on the type of Flutter development task being requested.

## Routing Rules

### Rule 1: Task Type Detection

Analyze the user's request to determine the primary task category:

1. **Context Analysis** - Requesting to understand existing codebase
2. **Architecture Design** - Planning new features or restructuring
3. **Development Implementation** - Building new features
4. **System Extensions** - Adding background tasks, notifications, platform channels
5. **Refactoring Improvements** - Improving existing code
6. **Feature Suggestions** - Looking for improvements
7. **Testing Validation** - Writing or reviewing tests
8. **Debugging Errors** - Fixing bugs or errors
9. **Performance Optimization** - Improving speed/efficiency
10. **Security Review** - Auditing security
11. **Package Dependency** - Managing pub packages
12. **Deployment DevOps** - App store deployment, CI/CD
13. **Monitoring Maintenance** - Production monitoring
14. **Error Diagnosis** - Analyzing error messages

### Rule 2: Context Gathering

Before routing, gather necessary context:

- Flutter/Dart version in use
- Target platforms (iOS, Android, Web, Desktop)
- State management approach (BLoC, Provider, Riverpod, GetX)
- Architecture pattern (Clean Architecture, MVC, MVVM)
- Key dependencies from pubspec.yaml

### Rule 3: Routing Decision Tree

```
IF task contains "error" OR "exception" OR "crash" OR "bug"
    → Route to 14-error-paste-diagnosis/
    
ELSE IF task contains "deploy" OR "release" OR "build" OR "CI/CD"
    → Route to 12-deployment-devops/
    
ELSE IF task contains "monitor" OR "logging" OR "crashlytics" OR "sentry"
    → Route to 13-monitoring-maintenance/
    
ELSE IF task contains "security" OR "auth" OR "permission" OR "vulnerability"
    → Route to 10-security-review/
    
ELSE IF task contains "performance" OR "optimize" OR "slow" OR "memory"
    → Route to 09-performance-optimization/
    
ELSE IF task contains "refactor" OR "improve" OR "clean" OR "maintain"
    → Route to 05-refactoring-improvements/
    
ELSE IF task contains "test" OR "coverage" OR "unit test" OR "widget test"
    → Route to 07-testing-validation/
    
ELSE IF task contains "architecture" OR "design" OR "structure" OR "pattern"
    → Route to 02-architecture-design/
    
ELSE IF task contains "background" OR "notification" OR "isolate" OR "platform channel"
    → Route to 04-system-extensions/
    
ELSE IF task contains "package" OR "dependency" OR "pubspec" OR "version"
    → Route to 11-package-dependency/
    
ELSE IF task contains "feature" OR "suggest" OR "improvement" OR "idea"
    → Route to 06-feature-suggestions/
    
ELSE IF task contains "understand" OR "analyze" OR "context" OR "structure"
    → Route to 01-project-context-analysis/
    
ELSE
    → Route to 03-development-implementation/
```

### Rule 4: Sub-category Selection

Once the main category is determined, select the specific prompt:

**01-project-context-analysis:**
- Full context → project-full-context-analysis.md
- Widget tree → project-widget-tree-analysis.md
- Application flow → project-application-flow-analysis.md
- Folder structure → project-folder-structure-analysis.md
- Route/navigation → project-route-navigation-analysis.md
- Package dependency → project-package-dependency-analysis.md

**02-architecture-design:**
- App architecture → app-architecture-design.md
- Database → database-architecture-planning.md
- Feature → feature-architecture-planning.md
- Module → module-architecture-design.md
- State management → state-management-architecture.md
- Background task → background-task-architecture.md

**03-development-implementation:**
- Widget/UI → widget-ui-development.md
- New feature → new-feature-implementation.md
- API → api-integration-development.md
- Business logic → business-logic-implementation.md
- BLoC/Controller → bloc-controller-structure.md
- Form validation → form-validation-design.md

**04-system-extensions:**
- Background task/Isolate → background-task-isolate.md
- Data processing → background-data-processing.md
- Automation → automation-task-creation.md
- Platform channel → platform-channel-implementation.md
- Notification → notification-system-design.md
- Scheduler → scheduler-workmanager-jobs.md

**05-refactoring-improvements:**
- Code maintainability → code-maintainability-refactor.md
- Performance → performance-code-refactoring.md
- Large widget → large-widget-refactoring.md
- State management → state-management-refactoring.md
- Business logic → business-logic-separation.md
- Architecture → architecture-improvement-plan.md

**06-feature-suggestions:**
- Missing feature → missing-feature-detection.md
- Performance → performance-improvement-suggestions.md
- System → system-enhancement-suggestions.md
- Architecture → architecture-upgrade-suggestions.md
- User flow → user-flow-improvement.md
- Mobile feature → mobile-feature-ideas.md

**07-testing-validation:**
- Unit test → unit-testing-strategy.md
- Widget test → widget-testing-plan.md
- Integration → integration-testing-plan.md
- API → api-testing-strategy.md
- Edge case → edge-case-testing.md
- Coverage → test-coverage-review.md

**08-debugging-errors:**
- Exception → flutter-exception-analysis.md
- Log file → log-file-debug-analysis.md
- Widget rendering → widget-rendering-debug.md
- Platform → platform-specific-debugging.md
- State management → state-management-debug.md
- Build error → build-compile-error-analysis.md

**09-performance-optimization:**
- Database → database-query-optimization.md
- Cache → flutter-cache-strategy.md
- State rebuild → state-rebuild-optimization.md
- Image/media → image-media-optimization.md
- API response → api-response-optimization.md
- Memory → memory-usage-optimization.md

**10-security-review:**
- Authentication → authentication-flow-review.md
- Authorization → authorization-policy-review.md
- API → api-security-review.md
- Data storage → data-storage-security.md
- HTTPS → secure-communication-https.md
- Sensitive data → sensitive-data-exposure-review.md

**11-package-dependency:**
- Package analysis → pub-package-analysis.md
- Security → package-security-review.md
- Upgrade → package-upgrade-planning.md
- Performance → package-performance-impact.md
- Conflict → dependency-conflict-detection.md
- Replacement → package-replacement-suggestions.md

**12-deployment-devops:**
- Deployment → deployment-preparation-guide.md
- Environment → environment-configuration-review.md
- Background worker → background-worker-setup.md
- CI/CD → ci-cd-pipeline-design.md
- App store → app-store-play-store-deployment.md
- Build variant → build-variant-configuration.md

**13-monitoring-maintenance:**
- Logging → application-logging-strategy.md
- Error monitoring → error-monitoring-system.md
- Performance → performance-monitoring-plan.md
- Health checks → system-health-checks.md
- Maintenance → maintenance-automation-plan.md
- Stability → production-stability-review.md

**14-error-paste-diagnosis:**
- Error message → error-message-diagnosis.md
- Exception → flutter-exception-explanation.md
- Stack trace → stack-trace-diagnosis.md
- Platform error → platform-error-diagnosis.md
- Build error → build-error-diagnosis.md
- Release bug → release-bug-diagnosis.md

### Rule 5: Multi-task Handling

If the request involves multiple categories:
1. Identify the primary (most important) task
2. Complete primary task first
3. Note secondary tasks for follow-up

### Rule 6: Skill Augmentation

Before responding, load relevant skill documents:
- Architecture patterns → flutter-architecture-principles.md
- State management → state-management-principles.md
- Widget development → widget-development-standards.md
- Security → mobile-security-best-practices.md
- Performance → performance-engineering.md
- Testing → testing-philosophy.md
- API integration → api-integration-standards.md
- Platform channels → platform-channels-guide.md
- Package selection → pub-package-guidelines.md

### Rule 7: Response Format

After routing, provide:
1. Selected prompt name and path
2. Brief explanation of why this category was selected
3. Any context needed from the user

## Usage Example

**User Request:** "My Flutter app is crashing on iOS when I navigate to the profile screen"

**Routing Analysis:**
- Contains "crashing" → Error/bug category
- Contains "iOS" → Platform-specific
- Contains "navigate" → Application flow

**Route to:** 14-error-paste-diagnosis → platform-error-diagnosis.md

**Response:** "This appears to be a platform-specific error. Let me use the platform error diagnosis prompt to help you debug this issue."
