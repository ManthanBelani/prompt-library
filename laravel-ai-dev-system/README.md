# Laravel AI Dev System - Complete Prompt Library

This is a comprehensive collection of **80 high-quality, reusable AI prompts** organized for Laravel developers across all project stages: from initial analysis through production monitoring.

## Library Organization

The prompt library is organized into 14 categories:

### 1. **01-project-context-analysis** (6 prompts)
Understanding existing Laravel applications through code analysis
- Full context analysis
- Database schema analysis
- Application flow analysis
- Folder structure analysis
- Route flow analysis
- Package dependency analysis

### 2. **02-architecture-design** (6 prompts)
Designing scalable, maintainable Laravel architectures
- API architecture design
- Database architecture planning
- Feature architecture planning
- Module architecture design
- Queue/background system architecture
- Event listener architecture

### 3. **03-development-implementation** (6 prompts)
Building features and business logic
- CRUD feature development
- New feature implementation
- API endpoint development
- Business logic implementation
- Controller/service structure
- Form request validation design

### 4. **04-system-extensions** (6 prompts)
Adding advanced functionality and background processing
- Queue job creation
- Background data processing
- Automation task creation
- Event listener implementation
- Notification system design
- Laravel scheduler/cron jobs

### 5. **05-refactoring-improvements** (6 prompts)
Improving existing code quality and maintainability
- Code maintainability refactoring
- Performance code refactoring
- Large controller refactoring
- Service layer refactoring
- Business logic separation
- Architecture improvement plan

### 6. **06-feature-suggestions** (6 prompts)
Discovering missing features and improvements
- Missing feature detection
- Performance improvement suggestions
- System enhancement suggestions
- Architecture upgrade suggestions
- User flow improvement
- SaaS feature ideas

### 7. **07-testing-validation** (6 prompts)
Creating comprehensive test coverage
- Unit testing strategy
- Feature testing plan
- Integration testing plan
- API testing strategy
- Edge case testing
- Test coverage review

### 8. **08-debugging-errors** (2 prompts)
Analyzing and fixing bugs
- Laravel exception analysis
- Log file debug analysis

### 9. **09-performance-optimization** (6 prompts)
Optimizing Laravel application performance
- Database query optimization
- Laravel cache strategy
- Redis performance optimization
- Queue performance optimization
- API response optimization
- Memory usage optimization

### 10. **10-security-review** (6 prompts)
Ensuring application security
- Authentication flow review
- Authorization policy review
- API security review
- XSS vulnerability analysis
- SQL injection risk detection
- Sensitive data exposure review

### 11. **11-package-dependency** (6 prompts)
Managing third-party packages
- Composer package analysis
- Package security review
- Package upgrade planning
- Package performance impact
- Dependency conflict detection
- Package replacement suggestions

### 12. **12-deployment-devops** (6 prompts)
**CRITICAL FOR PRODUCTION**
- Deployment preparation guide
- Environment configuration review
- Queue worker setup
- CI/CD pipeline design
- Docker server setup
- Zero-downtime deployment

### 13. **13-monitoring-maintenance** (6 prompts)
**CRITICAL FOR PRODUCTION STABILITY**
- Application logging strategy
- Error monitoring system
- Performance monitoring plan
- System health checks
- Maintenance automation plan
- Production stability review

### 14. **14-error-paste-diagnosis** (6 prompts)
**MOST CRITICAL - INSTANT ERROR DIAGNOSIS**
- Error message diagnosis
- Laravel exception explanation
- Stack trace diagnosis
- Database error diagnosis
- Queue job error diagnosis
- Production-only bug diagnosis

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
✓ Real code examples using PHP 8.1+, PSR-12 style  
✓ Explicit support for solo developers, small teams, and enterprises  
✓ Provides both immediate fixes and long-term solutions  
✓ Includes verification steps and prevention measures  
✓ Production-ready configurations and examples  

## Most Important Prompts

1. **error-message-diagnosis.md** - Paste any Laravel error, get instant fix
2. **deployment-preparation-guide.md** - Complete production deployment checklist
3. **zero-downtime-deployment.md** - Minimize risk of production downtime
4. **application-logging-strategy.md** - Understand production behavior
5. **error-monitoring-system.md** - Catch production issues before users see them
6. **production-stability-review.md** - Identify and fix single points of failure

## File Structure

```
/prompt-library/
├── 12-deployment-devops/
│   ├── deployment-preparation-guide.md       (310 lines)
│   ├── environment-configuration-review.md   (comprehensive)
│   ├── queue-worker-setup.md                 (detailed setup)
│   ├── ci-cd-pipeline-design.md              (complete pipeline)
│   ├── docker-server-setup.md                (multi-service config)
│   └── zero-downtime-deployment.md           (critical for uptime)
│
├── 13-monitoring-maintenance/
│   ├── application-logging-strategy.md       (637 lines)
│   ├── error-monitoring-system.md            (Sentry/Bugsnag setup)
│   ├── performance-monitoring-plan.md        (SLA definition)
│   ├── system-health-checks.md               (endpoint monitoring)
│   ├── maintenance-automation-plan.md        (scheduled tasks)
│   └── production-stability-review.md        (resilience analysis)
│
└── 14-error-paste-diagnosis/
    ├── error-message-diagnosis.md            (instant error fix)
    ├── laravel-exception-explanation.md      (plain English guide)
    ├── stack-trace-diagnosis.md              (stack reading guide)
    ├── database-error-diagnosis.md           (SQL error codes)
    ├── queue-job-error-diagnosis.md          (background job issues)
    └── production-bug-diagnosis.md           (production-only issues)
```

## Getting Started

1. **Copy the entire `/prompt-library/` directory** to your Claude Code workspace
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
- Modified for your specific framework versions
- Extended with your company's standards
- Abbreviated for quicker use
- Combined with other prompts for specific workflows

## Version

Generated: March 2026  
Total Prompts: 80  
Critical Production Prompts: 18  
Average Length: 150-600 lines per prompt  

---

**This prompt library represents hundreds of hours of Laravel expertise captured in reusable form. Use it to build better applications, faster.**
