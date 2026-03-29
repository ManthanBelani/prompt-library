# Flutter AI Dev System - Complete Prompt Library

This is a comprehensive collection of **80 high-quality, reusable AI prompts** organized for Flutter developers across all project stages: from initial analysis through production monitoring.

## Library Organization

The prompt library is organized into 14 categories:

### 1. **01-project-context-analysis** (6 prompts)
Understanding existing Flutter applications through code analysis
- Full context analysis
- Widget tree analysis
- Application flow analysis
- Folder structure analysis
- Route/navigation flow analysis
- Package dependency analysis

### 2. **02-architecture-design** (6 prompts)
Designing scalable, maintainable Flutter architectures
- App architecture design (Clean Architecture, BLoC, Provider, Riverpod)
- Database architecture planning (Hive, SQLite, Isar, Drift)
- Feature architecture planning
- Module architecture design
- State management architecture
- Background task architecture

### 3. **03-development-implementation** (6 prompts)
Building features and business logic
- Widget/UI development
- New feature implementation
- API integration development
- Business logic implementation
- BLoC/Controller structure
- Form validation design

### 4. **04-system-extensions** (6 prompts)
Adding advanced functionality and background processing
- Background task/Isolate creation
- Background data processing
- Automation task creation
- Platform channel implementation
- Notification system design
- Scheduler/Cron jobs (workmanager)

### 5. **05-refactoring-improvements** (6 prompts)
Improving existing code quality and maintainability
- Code maintainability refactoring
- Performance code refactoring
- Large widget/controller refactoring
- State management refactoring
- Business logic separation
- Architecture improvement plan

### 6. **06-feature-suggestions** (6 prompts)
Discovering missing features and improvements
- Missing feature detection
- Performance improvement suggestions
- System enhancement suggestions
- Architecture upgrade suggestions
- User flow improvement
- Mobile-specific feature ideas

### 7. **07-testing-validation** (6 prompts)
Creating comprehensive test coverage
- Unit testing strategy
- Widget testing plan
- Integration testing plan
- API testing strategy
- Edge case testing
- Test coverage review

### 8. **08-debugging-errors** (6 prompts)
Analyzing and fixing bugs
- Flutter exception analysis
- Log file debug analysis
- Widget rendering debug
- Platform-specific debugging
- State management debug
- Build/compile error analysis

### 9. **09-performance-optimization** (6 prompts)
Optimizing Flutter application performance
- Database query optimization
- Flutter cache strategy
- State rebuild optimization
- Image/media optimization
- API response optimization
- Memory usage optimization

### 10. **10-security-review** (6 prompts)
Ensuring application security
- Authentication flow review
- Authorization policy review
- API security review
- Data storage security
- Secure communication (HTTPS)
- Sensitive data exposure review

### 11. **11-package-dependency** (6 prompts)
Managing third-party packages
- pub.dev package analysis
- Package security review
- Package upgrade planning
- Package performance impact
- Dependency conflict detection
- Package replacement suggestions

### 12. **deployment-devops** (6 prompts)
**CRITICAL FOR PRODUCTION**
- Deployment preparation guide
- Environment configuration review
- Background worker setup
- CI/CD pipeline design
- App Store/Play Store deployment
- Build variant configuration

### 13. **13-monitoring-maintenance** (6 prompts)
**CRITICAL FOR PRODUCTION STABILITY**
- Application logging strategy
- Error monitoring system (Crashlytics/Sentry)
- Performance monitoring plan
- System health checks
- Maintenance automation plan
- Production stability review

### 14. **14-error-paste-diagnosis** (6 prompts)
**MOST CRITICAL - INSTANT ERROR DIAGNOSIS**
- Error message diagnosis
- Flutter exception explanation
- Stack trace diagnosis
- Platform error diagnosis
- Build error diagnosis
- Release-only bug diagnosis

## How to Use This Library

### For a Specific Error or Problem
1. Go to **14-error-paste-diagnosis** folder
2. Use the appropriate prompt for your error type
3. Paste your error message/stack trace
4. Get instant diagnosis with root cause, fix, and prevention

### For Development
1. Start with **01-project-context-analysis** to understand your codebase
2. Use **02-architecture-design** to plan features
3. Use **03-development-implementation** for coding
4. Use **07-testing-validation** for test coverage
5. Use **09-performance-optimization** for optimization

### For Production
1. Use **12-deployment-devops** for deployment strategy
2. Use **13-monitoring-maintenance** for monitoring setup
3. Use **14-error-paste-diagnosis** for production issues

### For Code Review
1. Use **05-refactoring-improvements** to identify issues
2. Use **10-security-review** to check security
3. Use **11-package-dependency** to review packages

## Key Features of Each Prompt

Every prompt includes exactly FOUR SECTIONS:

### 1. **Purpose**
Clear explanation of when and why to use this prompt

### 2. **Instructions for AI**
15 numbered rules that the AI follows to provide expert-level guidance

### 3. **User Input Format**
Clear template showing what information to provide

### 4. **Example Usage**
Realistic scenario with actual developer request and complete AI response

## Quality Standards

✓ Minimum 80 lines of substantive content  
✓ Real code examples using Dart 3.x, Flutter 3.x+  
✓ Explicit support for solo developers, small teams, and enterprises  
✓ Provides both immediate fixes and long-term solutions  
✓ Includes verification steps and prevention measures  
✓ Production-ready configurations and examples  

## Most Important Prompts

1. **error-message-diagnosis.md** - Paste any Flutter error, get instant fix
2. **deployment-preparation-guide.md** - Complete production deployment checklist
3. **app-store-play-store-deployment.md** - Minimize risk of deployment issues
4. **application-logging-strategy.md** - Understand production behavior
5. **error-monitoring-system.md** - Catch production issues before users see them
6. **production-stability-review.md** - Identify and fix issues

## File Structure

```
/flutter-ai-dev-system/
├── agent-system/
│   ├── agent-router.md                 (Flutter task routing)
│   ├── execution-workflow.md            (Flutter workflow execution)
│   ├── prompt-loader.md                 (Prompt loading system)
│   └── task-classifier.md               (Task classification)
│
├── context-generator/
│   └── generate-project-context.md      (Flutter project context)
│
├── skills/
│   ├── flutter-architecture-principles.md    (Clean Architecture)
│   ├── state-management-principles.md         (BLoC/Provider/Riverpod)
│   ├── widget-development-standards.md       (Widget best practices)
│   ├── mobile-security-best-practices.md     (Mobile security)
│   ├── performance-engineering.md            (Flutter performance)
│   ├── testing-philosophy.md                  (Flutter testing)
│   ├── api-integration-standards.md          (REST/GraphQL)
│   ├── platform-channels-guide.md             (Native bridges)
│   └── pub-package-guidelines.md              (Package selection)
│
└── prompt-library/
    ├── 01-project-context-analysis/
    │   ├── project-full-context-analysis.md
    │   ├── project-widget-tree-analysis.md
    │   ├── project-application-flow-analysis.md
    │   ├── project-folder-structure-analysis.md
    │   ├── project-route-navigation-analysis.md
    │   └── project-package-dependency-analysis.md
    │
    ├── 02-architecture-design/
    │   ├── app-architecture-design.md
    │   ├── database-architecture-planning.md
    │   ├── feature-architecture-planning.md
    │   ├── module-architecture-design.md
    │   ├── state-management-architecture.md
    │   └── background-task-architecture.md
    │
    ├── 03-development-implementation/
    │   ├── widget-ui-development.md
    │   ├── new-feature-implementation.md
    │   ├── api-integration-development.md
    │   ├── business-logic-implementation.md
    │   ├── bloc-controller-structure.md
    │   └── form-validation-design.md
    │
    ├── 04-system-extensions/
    │   ├── background-task-isolate.md
    │   ├── background-data-processing.md
    │   ├── automation-task-creation.md
    │   ├── platform-channel-implementation.md
    │   ├── notification-system-design.md
    │   └── scheduler-workmanager-jobs.md
    │
    ├── 05-refactoring-improvements/
    │   ├── code-maintainability-refactor.md
    │   ├── performance-code-refactoring.md
    │   ├── large-widget-refactoring.md
    │   ├── state-management-refactoring.md
    │   ├── business-logic-separation.md
    │   └── architecture-improvement-plan.md
    │
    ├── 06-feature-suggestions/
    │   ├── missing-feature-detection.md
    │   ├── performance-improvement-suggestions.md
    │   ├── system-enhancement-suggestions.md
    │   ├── architecture-upgrade-suggestions.md
    │   ├── user-flow-improvement.md
    │   └── mobile-feature-ideas.md
    │
    ├── 07-testing-validation/
    │   ├── unit-testing-strategy.md
    │   ├── widget-testing-plan.md
    │   ├── integration-testing-plan.md
    │   ├── api-testing-strategy.md
    │   ├── edge-case-testing.md
    │   └── test-coverage-review.md
    │
    ├── 08-debugging-errors/
    │   ├── flutter-exception-analysis.md
    │   ├── log-file-debug-analysis.md
    │   ├── widget-rendering-debug.md
    │   ├── platform-specific-debugging.md
    │   ├── state-management-debug.md
    │   └── build-compile-error-analysis.md
    │
    ├── 09-performance-optimization/
    │   ├── database-query-optimization.md
    │   ├── flutter-cache-strategy.md
    │   ├── state-rebuild-optimization.md
    │   ├── image-media-optimization.md
    │   ├── api-response-optimization.md
    │   └── memory-usage-optimization.md
    │
    ├── 10-security-review/
    │   ├── authentication-flow-review.md
    │   ├── authorization-policy-review.md
    │   ├── api-security-review.md
    │   ├── data-storage-security.md
    │   ├── secure-communication-https.md
    │   └── sensitive-data-exposure-review.md
    │
    ├── 11-package-dependency/
    │   ├── pub-package-analysis.md
    │   ├── package-security-review.md
    │   ├── package-upgrade-planning.md
    │   ├── package-performance-impact.md
    │   ├── dependency-conflict-detection.md
    │   └── package-replacement-suggestions.md
    │
    ├── 12-deployment-devops/
    │   ├── deployment-preparation-guide.md
    │   ├── environment-configuration-review.md
    │   ├── background-worker-setup.md
    │   ├── ci-cd-pipeline-design.md
    │   ├── app-store-play-store-deployment.md
    │   └── build-variant-configuration.md
    │
    ├── 13-monitoring-maintenance/
    │   ├── application-logging-strategy.md
    │   ├── error-monitoring-system.md
    │   ├── performance-monitoring-plan.md
    │   ├── system-health-checks.md
    │   ├── maintenance-automation-plan.md
    │   └── production-stability-review.md
    │
    └── 14-error-paste-diagnosis/
        ├── error-message-diagnosis.md
        ├── flutter-exception-explanation.md
        ├── stack-trace-diagnosis.md
        ├── platform-error-diagnosis.md
        ├── build-error-diagnosis.md
        └── release-bug-diagnosis.md
```

## Getting Started

1. **Copy the entire `/flutter-ai-dev-system/` directory** to your Claude Code workspace
2. **Use prompts for your current task** by selecting the relevant category
3. **Paste the prompt text into Claude** or use as reference for your own prompts
4. **Save responses** for team documentation and future reference

## For Teams

- Share this library with your development team
- Reference specific prompts in code reviews
- Use error diagnosis prompts as team training material
- Reference deployment prompts in deployment runbooks
- Use monitoring prompts to set up production safeguards

## Customization

Each prompt is self-contained and can be:
- Modified for your specific Flutter/Dart versions
- Extended with your company's standards
- Abbreviated for quicker use
- Combined with other prompts for specific workflows

## Version

Generated: March 2026  
Total Prompts: 80  
Critical Production Prompts: 18  
Average Length: 150-600 lines per prompt  

---

**This prompt library represents hundreds of hours of Flutter expertise captured in reusable form. Use it to build better mobile applications, faster.**
