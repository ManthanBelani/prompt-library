# Node.js AI Agent Router

## Purpose

This document provides the routing logic for directing AI requests to the appropriate prompt category and specialist agent based on the type of Node.js development task being requested.

## Routing Rules

### Rule 1: Task Type Detection

Analyze the user's request to determine the primary task category:

1. **Context Analysis** - Requesting to understand existing codebase
2. **Architecture Design** - Planning new features or restructuring
3. **Development Implementation** - Building new features
4. **System Extensions** - Adding background jobs, WebSockets, queues
5. **Refactoring Improvements** - Improving existing code
6. **Feature Suggestions** - Looking for improvements
7. **Testing Validation** - Writing or reviewing tests
8. **Debugging Errors** - Fixing bugs or errors
9. **Performance Optimization** - Improving speed/efficiency
10. **Security Review** - Auditing security
11. **Package Dependency** - Managing npm packages
12. **Deployment DevOps** - Deployment, Docker, CI/CD
13. **Monitoring Maintenance** - Production monitoring
14. **Error Diagnosis** - Analyzing error messages

### Rule 2: Routing Decision Tree

```
IF task contains "error" OR "exception" OR "crash" OR "bug"
    → Route to 14-error-paste-diagnosis/
    
ELSE IF task contains "deploy" OR "release" OR "build" OR "CI/CD" OR "docker"
    → Route to 12-deployment-devops/
    
ELSE IF task contains "monitor" OR "logging" OR "sentry" OR "prometheus"
    → Route to 13-monitoring-maintenance/
    
ELSE IF task contains "security" OR "auth" OR "permission" OR "vulnerability"
    → Route to 10-security-review/
    
ELSE IF task contains "performance" OR "optimize" OR "slow" OR "memory"
    → Route to 09-performance-optimization/
    
ELSE IF task contains "refactor" OR "improve" OR "clean" OR "maintain"
    → Route to 05-refactoring-improvements/
    
ELSE IF task contains "test" OR "coverage" OR "jest" OR "mocha"
    → Route to 07-testing-validation/
    
ELSE IF task contains "architecture" OR "design" OR "structure" OR "pattern"
    → Route to 02-architecture-design/
    
ELSE IF task contains "queue" OR "websocket" OR "background" OR "cron"
    → Route to 04-system-extensions/
    
ELSE IF task contains "package" OR "npm" OR "dependency" OR "require"
    → Route to 11-package-dependency/
    
ELSE IF task contains "feature" OR "suggest" OR "improvement" OR "idea"
    → Route to 06-feature-suggestions/
    
ELSE IF task contains "understand" OR "analyze" OR "context" OR "structure"
    → Route to 01-project-context-analysis/
    
ELSE
    → Route to 03-development-implementation/
```

### Rule 3: Sub-category Selection

**01-project-context-analysis:**
- Full context → project-full-context-analysis.md
- Package.json → project-package-json-analysis.md
- Application flow → project-application-flow-analysis.md
- Folder structure → project-folder-structure-analysis.md
- Route/API → project-api-route-analysis.md
- Dependencies → project-dependency-analysis.md

**02-architecture-design:**
- API → api-architecture-design.md
- Database → database-architecture-planning.md
- Feature → feature-architecture-planning.md
- Microservices → microservices-architecture.md
- Event-driven → event-driven-architecture.md
- Background jobs → background-job-architecture.md

**03-development-implementation:**
- CRUD → crud-feature-development.md
- Feature → new-feature-implementation.md
- API endpoint → api-endpoint-development.md
- Business logic → business-logic-implementation.md
- Controller → controller-service-structure.md
- Validation → validation-design.md

**04-system-extensions:**
- Queue → queue-job-creation.md
- Background → background-data-processing.md
- WebSocket → websocket-implementation.md
- Events → event-listener-implementation.md
- Notifications → notification-system-design.md
- Cron → cron-job-scheduling.md

**05-refactoring-improvements:**
- Code maintainability → code-maintainability-refactor.md
- Performance → performance-code-refactoring.md
- Large controller → large-controller-refactoring.md
- Service layer → service-layer-refactoring.md
- Business logic → business-logic-separation.md
- Architecture → architecture-improvement-plan.md

**07-testing-validation:**
- Unit test → unit-testing-strategy.md
- Integration → integration-testing-plan.md
- API test → api-testing-strategy.md
- Edge case → edge-case-testing.md
- Coverage → test-coverage-review.md
- E2E → e2e-testing-plan.md

**09-performance-optimization:**
- Database → database-query-optimization.md
- Caching → caching-strategy.md
- API response → api-response-optimization.md
- Memory → memory-usage-optimization.md
- CPU → cpu-profiling.md
- Load balancing → load-balancing.md

**10-security-review:**
- Authentication → authentication-flow-review.md
- Authorization → authorization-policy-review.md
- API → api-security-review.md
- Injection → sql-injection-risk-detection.md
- XSS → xss-vulnerability-analysis.md
- Sensitive data → sensitive-data-exposure-review.md

**11-package-dependency:**
- Package analysis → npm-package-analysis.md
- Security → package-security-review.md
- Upgrade → package-upgrade-planning.md
- Performance → package-performance-impact.md
- Conflict → dependency-conflict-detection.md
- Replacement → package-replacement-suggestions.md

**12-deployment-devops:**
- Deployment → deployment-preparation-guide.md
- Environment → environment-configuration-review.md
- Docker → docker-container-setup.md
- CI/CD → ci-cd-pipeline-design.md
- Kubernetes → kubernetes-deployment.md
- PM2 → pm2-process-management.md

**13-monitoring-maintenance:**
- Logging → application-logging-strategy.md
- Errors → error-monitoring-system.md
- Performance → performance-monitoring-plan.md
- Health → system-health-checks.md
- Maintenance → maintenance-automation-plan.md
- Stability → production-stability-review.md

**14-error-paste-diagnosis:**
- Error message → error-message-diagnosis.md
- Exception → nodejs-exception-explanation.md
- Stack trace → stack-trace-diagnosis.md
- Database → database-error-diagnosis.md
- Memory → memory-error-diagnosis.md
- Production → production-bug-diagnosis.md

## Usage Example

**User Request:** "My Node.js app is crashing with ENOENT error"

**Routing Analysis:**
- Contains "crashing" → Error/bug category
- Contains "ENOENT" → File system error

**Route to:** 14-error-paste-diagnosis → error-message-diagnosis.md

**Response:** "This appears to be a file system error (ENOENT). Let me use the error diagnosis prompt to help you debug this issue."
