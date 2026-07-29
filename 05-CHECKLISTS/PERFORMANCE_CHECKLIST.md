# PERFORMANCE CHECKLIST
## Enterprise Software Factory

Version: 1.0

Status: Production Ready

Classification: Internal Engineering Standard

---

# PURPOSE

Quick-reference checklist
for engineers before
submitting performance-sensitive
changes for review.

Use alongside PERFORMANCE_GATE.md.

---

# RESPONSE TIME

☐ API response time within SLO

☐ Page load time within budget

☐ Time to first byte within threshold

☐ Time to interactive within threshold

---

# THROUGHPUT AND SCALING

☐ Handles expected request volume

☐ No degradation under normal load

☐ Horizontal scaling verified

☐ Auto-scaling rules validated

---

# RESOURCE EFFICIENCY

☐ CPU usage within threshold

☐ Memory usage within threshold

☐ No memory leaks detected

☐ Disk I/O within threshold

---

# DATABASE PERFORMANCE

☐ Query execution time within threshold

☐ No slow queries in critical path

☐ Indexes used correctly

☐ Connection pool sized correctly

---

# FRONTEND PERFORMANCE

☐ Core Web Vitals within threshold

☐ Bundle size within budget

☐ Images optimized

☐ Render-blocking resources minimized

---

# CACHING

☐ Caching strategy applied where beneficial

☐ Cache hit ratio within target

☐ Cache invalidation strategy verified

---

# NETWORK

☐ Payload size optimized

☐ Compression applied

☐ CDN usage applied where applicable

---

# LOAD TESTING

☐ Normal load test passed

☐ Peak load test passed

☐ Stress test breaking point identified

☐ Recovery behavior verified

---

# BEFORE SUBMITTING

☐ Performance budget check passed

☐ Load test results reviewed

☐ No regression versus baseline

☐ Peer review completed

---

END OF PERFORMANCE CHECKLIST
