# Node.js Task Classifier

## Purpose

This document provides the classification system for analyzing and categorizing Node.js development tasks.

## Classification Framework

### Level 1: Task Domain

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

## Keyword Analysis

### Analysis Keywords

```
analyze, understand, context, structure, overview,
examine, review, document, map, visualize
```

→ Route to: 01-project-context-analysis

### Design Keywords

```
architect, design, plan, structure, pattern,
organize, model, schema, blueprint
```

→ Route to: 02-architecture-design

### Implementation Keywords

```
build, create, implement, add, develop, make,
write, code, integrate, connect, setup
```

→ Route to: 03-development-implementation

### Extension Keywords

```
extend, enhance, queue, websocket, background,
notification, worker, cron, event
```

→ Route to: 04-system-extensions

### Improvement Keywords

```
refactor, improve, clean, reorganize,
restructure, simplify, enhance, upgrade
```

→ Route to: 05-refactoring-improvements

### Discovery Keywords

```
suggest, recommend, find missing, detect,
improve, enhance, idea, opportunity, gap
```

→ Route to: 06-feature-suggestions

### Testing Keywords

```
test, coverage, verify, validate, unit, jest,
mock, assert, integration, e2e
```

→ Route to: 07-testing-validation

### Debugging Keywords

```
debug, fix, error, issue, problem, bug, crash,
exception, fail, break, solve, troubleshoot
```

→ Route to: 08-debugging-errors

### Performance Keywords

```
slow, fast, optimize, performance, speed,
memory, latency, throughput, efficient, cache
```

→ Route to: 09-performance-optimization

### Security Keywords

```
security, auth, permission, secure, encrypt,
vulnerability, threat, safe, token, jwt
```

→ Route to: 10-security-review

### Dependency Keywords

```
package, npm, dependency, version, install,
upgrade, conflict, resolve, require
```

→ Route to: 11-package-dependency

### Deployment Keywords

```
deploy, release, build, CI/CD, pipeline,
docker, kubernetes, PM2, production
```

→ Route to: 12-deployment-devops

### Monitoring Keywords

```
monitor, log, metric, alert, dashboard,
sentry, prometheus, observability, health
```

→ Route to: 13-monitoring-maintenance

### Error Diagnosis Keywords

```
error, exception, crash, stack trace, diagnose,
root cause, why, failed, thrown, unexpected
```

→ Route to: 14-error-paste-diagnosis

## Classification Algorithm

### Step 1: Extract Keywords

```javascript
function extractKeywords(request) {
  const words = request.toLowerCase().split(' ');
  return words.filter(isSignificant);
}
```

### Step 2: Score Categories

```javascript
function scoreCategories(keywords) {
  const scores = {};
  
  for (const keyword of keywords) {
    const category = keywordToCategory[keyword];
    if (category) {
      scores[category] = (scores[category] || 0) + 1;
    }
  }
  
  return scores;
}
```

### Step 3: Determine Primary Category

```javascript
function determinePrimaryCategory(scores) {
  if (Object.keys(scores).length === 0) {
    return '03-development-implementation';
  }
  
  return Object.entries(scores)
    .sort((a, b) => b[1] - a[1])[0][0];
}
```

## Example Classifications

### Example 1

**Request:** "My Node.js app crashes when I call the API"

- Keywords: crashes, API
- Primary: Debugging/Error (14-error-paste-diagnosis)
- Specific: error-message-diagnosis.md

### Example 2

**Request:** "How should I structure my Express API with Clean Architecture?"

- Keywords: structure, Clean Architecture
- Primary: Architecture Design (02-architecture-design)
- Specific: api-architecture-design.md

### Example 3

**Request:** "Best practices for JWT authentication in Node.js?"

- Keywords: JWT, authentication
- Primary: Security (10-security-review)
- Specific: authentication-flow-review.md
