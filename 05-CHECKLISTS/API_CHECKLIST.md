# API CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting API changes
for review.

Use alongside API_GATE.md.

---

# DESIGN CONSISTENCY

☐ RESTful conventions followed

☐ Consistent resource naming

☐ Consistent URL structure

☐ Consistent response envelope

---

# CONTRACT

☐ OpenAPI specification updated

☐ Contract matches implementation

☐ Versioning strategy applied

☐ Backward compatibility maintained

---

# REQUEST AND RESPONSE

☐ Input validation enforced

☐ Correct status codes used

☐ Consistent error response format

☐ Pagination implemented where applicable

---

# AUTHENTICATION AND AUTHORIZATION

☐ Authentication enforced on protected endpoints

☐ Authorization rules verified

☐ Scope and permission checks applied

☐ No excessive data exposure

---

# SECURITY

☐ Input sanitized

☐ Rate limiting applied

☐ CORS policy configured

☐ No sensitive data in URL parameters

---

# PERFORMANCE

☐ Response time within SLO

☐ Payload size optimized

☐ Caching headers applied where applicable

---

# IDEMPOTENCY

☐ Idempotent methods behave correctly

☐ Idempotency key supported where required

---

# RELIABILITY

☐ Timeout handling implemented

☐ Retry guidance documented

☐ Graceful error handling

---

# DOCUMENTATION

☐ API documentation updated

☐ Request and response examples included

☐ Changelog updated

---

# BEFORE SUBMITTING

☐ Contract validation passes

☐ API tests pass

☐ Peer review completed

☐ Consuming teams notified of changes

---

END OF API CHECKLIST
