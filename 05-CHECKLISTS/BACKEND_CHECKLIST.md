# BACKEND CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting backend code
for review.

Use alongside BACKEND_GATE.md.

---

# CODE QUALITY

☐ Follows coding standard

☐ No linter warnings

☐ No static analysis critical findings

☐ No duplicated logic

☐ No dead code

☐ No commented-out code

---

# ARCHITECTURE

☐ Follows Clean Architecture layering

☐ No cross-layer leakage

☐ Dependency injection used correctly

☐ Interfaces defined at boundaries

---

# BUSINESS LOGIC

☐ Matches specification

☐ Edge cases handled

☐ Input validation applied

☐ Business rules enforced in domain layer

---

# ERROR HANDLING

☐ Exceptions handled consistently

☐ No swallowed exceptions

☐ Correct status codes returned

☐ Meaningful error messages

---

# LOGGING

☐ Structured logging applied

☐ Correlation ID propagated

☐ No sensitive data logged

☐ Appropriate log levels used

---

# SECURITY

☐ Authentication enforced

☐ Authorization enforced

☐ Input sanitized

☐ No hardcoded secrets

☐ Dependencies scanned for vulnerabilities

---

# PERFORMANCE

☐ No N+1 queries

☐ Caching applied where appropriate

☐ Response time within SLO

☐ Resource usage acceptable

---

# RESILIENCE

☐ Timeouts configured

☐ Retries configured

☐ Circuit breaker applied where needed

☐ Graceful failure handling

---

# TESTING

☐ Unit tests written

☐ Integration tests written

☐ Coverage target met

☐ All tests passing

☐ No skipped tests

---

# DOCUMENTATION

☐ Code documented where non-obvious

☐ API documentation updated

☐ README updated if needed

---

# BEFORE SUBMITTING

☐ Build passes locally

☐ All checks pass in CI

☐ Self-review completed

☐ PR description complete

---

END OF BACKEND CHECKLIST
