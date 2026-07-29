# FRONTEND CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting frontend code
for review.

Use alongside FRONTEND_GATE.md.

---

# CODE QUALITY

☐ Follows coding standard

☐ No linter warnings

☐ No static analysis critical findings

☐ No duplicated logic

☐ No dead code

---

# COMPONENT DESIGN

☐ Components reusable and cohesive

☐ Props typed correctly

☐ No prop drilling anti-pattern

☐ Single responsibility per component

---

# STATE MANAGEMENT

☐ Predictable state flow

☐ No unnecessary global state

☐ No direct DOM mutation

☐ Data fetching strategy consistent

---

# UI AND UX

☐ Matches design specification

☐ Responsive across breakpoints

☐ Loading states handled

☐ Empty states handled

☐ Error states handled

---

# ACCESSIBILITY

☐ Semantic HTML used

☐ Keyboard navigation works

☐ ARIA labels applied correctly

☐ Color contrast validated

---

# PERFORMANCE

☐ Bundle size within budget

☐ Lazy loading applied where appropriate

☐ No unnecessary re-renders

☐ Images optimized

---

# SECURITY

☐ No XSS vulnerabilities

☐ No sensitive data in client storage

☐ Dependencies scanned for vulnerabilities

---

# INTERNATIONALIZATION

☐ Text externalized

☐ Locale formatting applied

☐ RTL support verified where applicable

---

# TESTING

☐ Unit tests written

☐ Component tests written

☐ Critical flows covered by E2E tests

☐ All tests passing

---

# DOCUMENTATION

☐ Component documentation updated

☐ Storybook updated if applicable

☐ README updated if needed

---

# BEFORE SUBMITTING

☐ Build passes locally

☐ All checks pass in CI

☐ Self-review completed

☐ PR description complete

---

END OF FRONTEND CHECKLIST
