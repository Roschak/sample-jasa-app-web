# DEVOPS CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting infrastructure
or pipeline changes
for review.

---

# CI/CD PIPELINE

☐ Pipeline builds successfully

☐ All stages automated

☐ Pipeline runs on every PR

☐ Pipeline failure blocks merge

---

# INFRASTRUCTURE AS CODE

☐ Infrastructure defined as code

☐ No manual infrastructure changes

☐ Changes peer reviewed

☐ State file managed safely

---

# ENVIRONMENT CONFIGURATION

☐ Environment variables documented

☐ Secrets injected securely

☐ Configuration validated per environment

☐ No configuration drift

---

# DEPLOYMENT STRATEGY

☐ Zero-downtime deployment strategy applied

☐ Rollback procedure tested

☐ Feature flags used where appropriate

☐ Canary or blue-green strategy considered

---

# SCALING

☐ Auto-scaling rules configured

☐ Resource limits and requests set

☐ Load tested at expected scale

---

# MONITORING AND ALERTING

☐ Health checks configured

☐ Alerts configured for key metrics

☐ Dashboards available

☐ On-call runbooks linked

---

# SECURITY

☐ Least privilege IAM applied

☐ Secrets not stored in plaintext

☐ Network access restricted appropriately

☐ Security patches applied

---

# BACKUP AND DISASTER RECOVERY

☐ Backup strategy defined

☐ Recovery procedure tested

☐ Disaster recovery plan documented

---

# COST

☐ Resource sizing reviewed

☐ Unused resources cleaned up

☐ Cost impact assessed for major changes

---

# BEFORE SUBMITTING

☐ Changes tested in staging

☐ Pipeline checks passing

☐ Peer review completed

☐ Rollback plan documented

---

END OF DEVOPS CHECKLIST
