# SECURITY CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting code
for security review.

Use alongside SECURITY_GATE.md.

---

# AUTHENTICATION

☐ Strong authentication enforced

☐ Multi-factor authentication supported where required

☐ Session management secure

☐ Password policy enforced

---

# AUTHORIZATION

☐ Least privilege enforced

☐ Role-based access control applied

☐ Authorization checked on every request

☐ No broken access control

---

# INPUT VALIDATION

☐ All inputs validated

☐ No injection vulnerabilities

☐ No unsafe deserialization

☐ File upload restrictions enforced

---

# DATA PROTECTION

☐ Sensitive data encrypted at rest

☐ Sensitive data encrypted in transit

☐ No sensitive data in logs

☐ No sensitive data in URLs

---

# OWASP TOP 10

☐ Broken access control reviewed

☐ Cryptographic failures reviewed

☐ Injection reviewed

☐ Security misconfiguration reviewed

☐ Vulnerable components reviewed

☐ Authentication failures reviewed

---

# DEPENDENCY SECURITY

☐ No critical vulnerabilities in dependencies

☐ No high vulnerabilities without waiver

☐ Dependencies up to date

---

# SECRETS MANAGEMENT

☐ No hardcoded secrets

☐ Secrets stored in vault

☐ Secrets rotated periodically

---

# INFRASTRUCTURE SECURITY

☐ Network segmentation applied

☐ Firewall rules reviewed

☐ Least privilege infrastructure access

☐ Security patches applied

---

# COMPLIANCE

☐ Regulatory requirements met

☐ Data residency requirements met

☐ Audit logging enabled

---

# BEFORE SUBMITTING

☐ SAST scan passed

☐ Dependency scan passed

☐ Secrets scan passed

☐ Security review completed

---

END OF SECURITY CHECKLIST
