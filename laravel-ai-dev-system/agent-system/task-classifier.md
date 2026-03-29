# Task Classifier

> The Task Classifier provides the classification logic for the Agent Router. It defines keyword signals, intent patterns, and disambiguation rules for mapping user requests to the correct prompt category.

---

## Classification Logic

The classifier evaluates user requests using three signals:

1. **Keyword signals** — specific words or phrases that strongly indicate a category
2. **Intent signals** — the action the user wants to take (debug, build, plan, optimize, etc.)
3. **Context signals** — whether an error, code snippet, or stack trace is pasted

---

## Category Classification Map

### CONTEXT — Project Context Analysis
**Trigger when the user wants to:**
- Analyze or understand their existing project
- Generate a project summary or context snapshot
- Map routes, models, packages, or application flow

**Keyword signals:**
`analyze project`, `explain codebase`, `understand project`, `map routes`, `list models`, `generate context`, `project overview`, `what does this project do`, `folder structure`, `application flow`

**Prompt files:**
- `project-full-context-analysis.md` — full project understanding
- `project-folder-structure-analysis.md` — folder/file structure
- `project-route-flow-analysis.md` — routes and HTTP flow
- `project-database-context-analysis.md` — models and schema
- `project-package-dependency-analysis.md` — packages overview
- `project-application-flow-analysis.md` — end-to-end flow

---

### ARCHITECTURE — Architecture Design
**Trigger when the user wants to:**
- Plan a new feature or module before building it
- Design APIs, database schema, event systems, or queues at a planning level

**Keyword signals:**
`design`, `plan`, `architecture`, `how should I build`, `module design`, `schema design`, `event system`, `queue architecture`, `API design`, `before I start`

**Prompt files:**
- `feature-architecture-planning.md`
- `module-architecture-design.md`
- `api-architecture-design.md`
- `database-architecture-planning.md`
- `event-listener-architecture.md`
- `queue-background-system-architecture.md`

---

### DEVELOPMENT — Development & Implementation
**Trigger when the user wants to:**
- Build a new feature, CRUD, controller, service, or API endpoint
- Implement specific business logic

**Keyword signals:**
`build`, `create`, `implement`, `develop`, `write code for`, `how to code`, `CRUD`, `new feature`, `controller`, `service class`, `API endpoint`, `validation`, `form request`

**Prompt files:**
- `new-feature-implementation.md`
- `crud-feature-development.md`
- `controller-service-structure.md`
- `api-endpoint-development.md`
- `form-request-validation-design.md`
- `business-logic-implementation.md`

---

### EXTENSION — System Extensions
**Trigger when the user wants to:**
- Add jobs, queues, schedulers, events, listeners, notifications, or automation

**Keyword signals:**
`job`, `queue`, `schedule`, `cron`, `event`, `listener`, `notification`, `background`, `dispatch`, `automate`, `every day`, `weekly task`, `send notification`, `fire event`

**Prompt files:**
- `queue-job-creation.md`
- `laravel-scheduler-cron-jobs.md`
- `event-listener-implementation.md`
- `notification-system-design.md`
- `background-data-processing.md`
- `automation-task-creation.md`

---

### REFACTOR — Refactoring & Improvements
**Trigger when the user wants to:**
- Clean up existing code, reduce controller size, separate business logic

**Keyword signals:**
`refactor`, `clean up`, `too large`, `fat controller`, `messy code`, `separate logic`, `improve code`, `maintainability`, `service layer`, `extract`, `restructure`

**Prompt files:**
- `large-controller-refactoring.md`
- `business-logic-separation.md`
- `service-layer-refactoring.md`
- `performance-code-refactoring.md`
- `architecture-improvement-plan.md`
- `code-maintainability-refactor.md`

---

### FEATURE — Feature Suggestions
**Trigger when the user wants to:**
- Get suggestions for missing features, improvements, or SaaS enhancements

**Keyword signals:**
`what features am I missing`, `suggest improvements`, `what should I add`, `enhance`, `better UX`, `SaaS features`, `upgrade suggestions`, `what can I improve`, `feature ideas`

**Prompt files:**
- `missing-feature-detection.md`
- `user-flow-improvement.md`
- `system-enhancement-suggestions.md`
- `performance-improvement-suggestions.md`
- `architecture-upgrade-suggestions.md`
- `saas-feature-ideas.md`

---

### TESTING — Testing & Validation
**Trigger when the user wants to:**
- Write tests, plan test strategy, review test coverage

**Keyword signals:**
`test`, `testing`, `PHPUnit`, `coverage`, `unit test`, `feature test`, `write tests for`, `test coverage`, `integration test`, `edge case`, `TDD`

**Prompt files:**
- `unit-testing-strategy.md`
- `feature-testing-plan.md`
- `api-testing-strategy.md`
- `integration-testing-plan.md`
- `edge-case-testing.md`
- `test-coverage-review.md`

---

### DEBUGGING — Debugging & Errors
**Trigger when the user wants to:**
- Debug a specific feature that is not working (without pasting a raw error)
- Trace why an email, notification, job, or API call is not functioning

**Keyword signals:**
`not working`, `not sending`, `not receiving`, `not triggered`, `why is`, `debug`, `trace`, `investigate`, `broken`, `issue with`, `problem with`, `check why`, `queue not processing`, `email not going`

**Prompt files:**
- `laravel-exception-analysis.md`
- `log-file-debug-analysis.md`
- `stack-trace-root-cause.md`
- `queue-failure-debugging.md`
- `database-error-debugging.md`
- `request-response-debugging.md`

---

### PERFORMANCE — Performance Optimization
**Trigger when the user wants to:**
- Optimize queries, caching, API response time, memory, or queue throughput

**Keyword signals:**
`slow`, `optimize`, `performance`, `cache`, `Redis`, `N+1`, `query optimization`, `memory usage`, `API too slow`, `timeout`, `high load`, `scaling`, `response time`

**Prompt files:**
- `database-query-optimization.md`
- `laravel-cache-strategy.md`
- `redis-performance-optimization.md`
- `queue-performance-optimization.md`
- `memory-usage-optimization.md`
- `api-response-optimization.md`

---

### SECURITY — Security Review
**Trigger when the user wants to:**
- Review authentication, authorization, SQL injection, XSS, or API security

**Keyword signals:**
`security`, `vulnerable`, `SQL injection`, `XSS`, `auth`, `permission`, `policy`, `secure`, `sensitive data`, `exposure`, `penetration`, `security audit`

**Prompt files:**
- `authentication-flow-review.md`
- `authorization-policy-review.md`
- `sql-injection-risk-detection.md`
- `xss-vulnerability-analysis.md`
- `api-security-review.md`
- `sensitive-data-exposure-review.md`

---

### PACKAGE — Package & Dependencies
**Trigger when the user wants to:**
- Review, upgrade, or troubleshoot Composer packages

**Keyword signals:**
`composer`, `package`, `dependency`, `upgrade`, `replace package`, `package conflict`, `version conflict`, `remove package`, `add package`, `compatible`

**Prompt files:**
- `composer-package-analysis.md`
- `dependency-conflict-detection.md`
- `package-security-review.md`
- `package-upgrade-planning.md`
- `package-replacement-suggestions.md`
- `package-performance-impact.md`

---

### DEPLOYMENT — Deployment & DevOps
**Trigger when the user wants to:**
- Prepare deployment, configure CI/CD, set up Docker, or do zero-downtime deploys

**Keyword signals:**
`deploy`, `server`, `CI/CD`, `Docker`, `environment`, `production`, `staging`, `pipeline`, `zero downtime`, `queue worker`, `supervisor`, `nginx`, `forge`

**Prompt files:**
- `deployment-preparation-guide.md`
- `environment-configuration-review.md`
- `queue-worker-setup.md`
- `ci-cd-pipeline-design.md`
- `docker-server-setup.md`
- `zero-downtime-deployment.md`

---

### MONITORING — Monitoring & Maintenance
**Trigger when the user wants to:**
- Set up logging, monitoring, health checks, or production stability systems

**Keyword signals:**
`monitor`, `logs`, `logging`, `error tracking`, `health check`, `Sentry`, `Bugsnag`, `uptime`, `alerting`, `maintenance`, `production stability`, `metrics`

**Prompt files:**
- `application-logging-strategy.md`
- `error-monitoring-system.md`
- `performance-monitoring-plan.md`
- `system-health-checks.md`
- `maintenance-automation-plan.md`
- `production-stability-review.md`

---

### ERROR — Error Paste Diagnosis
**Trigger when:**
- The user pastes a raw error message, exception, or stack trace
- The message starts with `SQLSTATE`, `Exception`, `Error:`, `Fatal error`, or similar

**Keyword signals:**
Any pasted text that contains:
- `SQLSTATE[`
- `Stack trace:`
- `Call Stack:`
- `Illuminate\` exception class
- `PHP Fatal error`
- `ErrorException`

**Prompt files:**
- `error-message-diagnosis.md` — generic error messages
- `laravel-exception-explanation.md` — Laravel-specific exceptions
- `stack-trace-diagnosis.md` — full stack trace analysis
- `database-error-diagnosis.md` — SQL/database errors
- `queue-job-error-diagnosis.md` — failed job errors
- `production-bug-diagnosis.md` — production environment issues

---

## Disambiguation Rules

When a request is ambiguous, use these tie-breaking rules:

1. If a raw error is pasted → always **ERROR** first, regardless of other signals
2. If the user says "why is X not working" → **DEBUGGING** (not DEVELOPMENT)
3. If the user says "help me build" → **DEVELOPMENT** (not ARCHITECTURE unless they say "design" or "plan")
4. If the user says "slow" → **PERFORMANCE** (unless they also paste an error, then **ERROR** first)
5. If the user asks "what should I add" → **FEATURE** (not ARCHITECTURE)
6. If the user asks about Composer packages → **PACKAGE** (not DEVELOPMENT)
