# Test Coverage Review

## What This Does
Analyzes your current test coverage, identifies untested code (especially high-risk areas), and creates a prioritized plan to reach your coverage target. Focuses on meaningful tests, not just hitting a number.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a plan to improve my test coverage. Here's the current situation:

Current coverage metrics:

[[EXAMPLE: describe what coverage tools show - e.g. "overall: 45%, but some files 0%, some 95%", "350 covered lines out of 800 total", "services: 60%, controllers: 20%, models: 40%"]]

What's currently tested well:

[[EXAMPLE: describe what has good coverage - e.g. "core business logic in services", "happy path scenarios", "database models"]]

What's missing:

[[EXAMPLE: describe what has no tests - e.g. "error handling paths", "edge cases", "permission logic", "external API calls", "scheduled jobs"]]

High-risk code that's untested:

[[EXAMPLE: describe what matters most but isn't tested - e.g. "payment processing", "user permission checks", "data migration", "concurrent operations"]]

Target coverage:

[[EXAMPLE: what coverage percentage you want - e.g. "75% overall, 85% for critical services"]]

Coverage tool:

[[EXAMPLE: what you're using - e.g. "PHPUnit with PCOV", "Codecov"]]

Current testing pain points:

[[EXAMPLE: describe what's hard about testing - e.g. "external API calls make tests slow", "tightly coupled code hard to test", "database setup is complex", "don't know what to test"]]

Please:
1. Identify what's tested and what's missing
2. Prioritize gaps by risk (what matters most?)
3. Estimate effort for each gap
4. Create a realistic test writing roadmap
5. Suggest refactoring if code is too coupled to test
6. Show how to prevent coverage from dropping

---

## Quick Example

> Overall coverage is 45%. Some critical services are untested — payment, permissions, inventory. Tests are slow and flaky. Need a plan to reach 75% coverage, starting with high-risk code.

```
Current Coverage:
- Overall: 45% (350 covered / 800 lines)
- Services: 30% (barely tested)
- Controllers: 60% (happy path tested)
- Models: 50% (some tests)
- Helpers: 5% (essentially untested)
- Migration scripts: 0% (untested)

Untested High-Risk Code:
1. PaymentService (payment processing - critical)
   - Current coverage: 10% (only success path)
   - Missing: failure handling, retries, duplicate detection
   - Risk: HIGH (financial, data loss)

2. PermissionService (access control)
   - Current coverage: 0% (no tests!)
   - Missing: all permission scenarios
   - Risk: CRITICAL (security vulnerability)

3. InventoryService (stock management)
   - Current coverage: 20%
   - Missing: concurrent updates, negative stock, edge cases
   - Risk: HIGH (data consistency)

4. Error handling & exceptions
   - Current coverage: 5%
   - Missing: all error paths
   - Risk: MEDIUM (reliability)

5. Scheduled jobs
   - Current coverage: 0%
   - Missing: all job logic
   - Risk: MEDIUM (functionality)

Estimated Effort:
- PaymentService tests: 6 hours (complex setup)
- PermissionService tests: 4 hours (many scenarios)
- InventoryService tests: 4 hours (concurrency testing)
- Error handling: 3 hours
- Scheduled jobs: 2 hours
Total: ~19 hours

Roadmap:
Week 1: PermissionService (critical, highest risk, 4 hours)
Week 2: PaymentService (high risk, 6 hours)
Week 3: InventoryService (high risk, 4 hours)
Week 4: Error handling & jobs (medium risk, 5 hours)

Target: Reach 75% overall, 85% for critical services
```
