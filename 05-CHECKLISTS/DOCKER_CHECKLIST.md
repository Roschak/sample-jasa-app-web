# DOCKER CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting Dockerfiles
or container changes
for review.

---

# DOCKERFILE

☐ Uses official or approved base image

☐ Base image version pinned

☐ Multi-stage build used where applicable

☐ Minimal final image size

☐ No unnecessary packages installed

---

# SECURITY

☐ Runs as non-root user

☐ No secrets baked into image

☐ No hardcoded credentials

☐ Base image scanned for vulnerabilities

☐ Latest security patches applied

---

# LAYERS AND CACHING

☐ Layers ordered for optimal caching

☐ Dependency installation cached separately from source code

☐ .dockerignore configured correctly

---

# CONFIGURATION

☐ Environment variables documented

☐ Configuration externalized, not hardcoded

☐ Health check instruction defined

☐ Exposed ports documented

---

# RESOURCE LIMITS

☐ CPU limits defined

☐ Memory limits defined

☐ Restart policy configured

---

# LOGGING

☐ Logs written to stdout/stderr

☐ No sensitive data in logs

☐ Log driver configured appropriately

---

# NETWORKING

☐ Only required ports exposed

☐ Network isolation applied where needed

☐ Service discovery configured correctly

---

# IMAGE MANAGEMENT

☐ Image tagged with version, not just latest

☐ Image pushed to approved registry

☐ Old unused images cleaned up

---

# TESTING

☐ Image builds successfully

☐ Container runs and passes health check

☐ Container tested in staging environment

---

# BEFORE SUBMITTING

☐ Image scan passed

☐ Build verified locally

☐ Peer review completed

☐ Registry push verified

---

END OF DOCKER CHECKLIST
