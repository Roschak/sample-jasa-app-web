# DATABASE CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting schema changes
or migrations for review.

Use alongside DATABASE_GATE.md.

---

# SCHEMA DESIGN

☐ Normalization applied appropriately

☐ Primary keys defined

☐ Foreign keys defined

☐ Naming convention followed

☐ No unjustified redundant data

---

# DATA INTEGRITY

☐ Constraints enforced

☐ Nullability rules correct

☐ Default values correct

☐ Referential integrity enforced

---

# INDEXING

☐ Indexes added for frequent queries

☐ No redundant indexes

☐ Composite indexes justified

☐ Write performance impact assessed

---

# MIGRATIONS

☐ Migration script reviewed

☐ Migration is reversible

☐ Migration tested on staging

☐ Zero-downtime strategy applied if required

☐ Backward compatible during rollout

---

# PERFORMANCE

☐ Query execution plan reviewed

☐ No full table scans on large tables

☐ Slow query threshold respected

☐ Connection pooling configured

---

# SECURITY

☐ Least privilege access applied

☐ Sensitive data encrypted at rest

☐ No sensitive data in plaintext

☐ Audit logging enabled where required

---

# BACKUP AND RECOVERY

☐ Backup taken before migration

☐ Recovery plan verified

☐ Backup restoration tested

---

# DATA CONSISTENCY

☐ Transaction boundaries correct

☐ Isolation level appropriate

☐ Concurrency conflicts handled

---

# DOCUMENTATION

☐ ERD updated

☐ Data dictionary updated

☐ Migration notes documented

---

# BEFORE SUBMITTING

☐ Migration tested locally

☐ All checks pass in CI

☐ Peer review completed

☐ Rollback plan documented

---

END OF DATABASE CHECKLIST
