# RELEASE CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for release managers before
shipping a release
to production.

Use alongside RELEASE_PLAYBOOK.md,
DEPLOYMENT_GATE.md, and
PRODUCTION_GATE.md.

---

# PRE-RELEASE

☐ Scope frozen

☐ All planned features merged

☐ Version number assigned (SemVer)

☐ Release branch cut

---

# QUALITY GATES

☐ Architecture gate passed

☐ Backend gate passed

☐ Frontend gate passed

☐ Database gate passed

☐ API gate passed

☐ Security gate passed

☐ Accessibility gate passed

☐ Performance gate passed

☐ Documentation gate passed

---

# TESTING

☐ Full regression suite passed

☐ Smoke tests passed

☐ Security scan passed

☐ Performance test passed

☐ UAT sign-off obtained

---

# RELEASE ARTIFACTS

☐ Release notes drafted

☐ Changelog updated

☐ Build artifact versioned and immutable

☐ Migration scripts reviewed

---

# APPROVALS

☐ Engineering lead approval

☐ QA lead approval

☐ Security lead approval

☐ Product owner approval

☐ Release manager approval

---

# GO/NO-GO

☐ Go/No-Go meeting held

☐ Rollback plan documented and tested

☐ Monitoring and alerts configured

☐ Support team briefed

☐ Deployment window scheduled

---

# DEPLOYMENT

☐ Deployment gate passed

☐ Backup taken before migration

☐ Deployment executed per strategy

☐ Deployment verified successful

---

# POST-RELEASE

☐ Smoke tests passed in production

☐ Monitoring shows normal error rate and latency

☐ Business metrics within normal range

☐ Production gate passed

☐ Stability window completed

---

# COMMUNICATION

☐ Release notes published

☐ Stakeholders notified

☐ Status page updated if applicable

☐ Customers notified if applicable

---

# CLOSE-OUT

☐ Release marked complete

☐ Metrics recorded

☐ Lessons learned documented

☐ Follow-up actions assigned

---

END OF RELEASE CHECKLIST
