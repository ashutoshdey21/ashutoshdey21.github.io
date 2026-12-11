---
title: Give analytics its own copy of production
summary: Analytics needed production data, but dashboard queries shouldn't compete with customer traffic. A read replica with BigQuery federated queries and read-only access gave them both.
themes: [platform, reliability, integrity]
weight: 2
---

The Analytics team needed production data from our service, the one behind a content marketplace. Pointing their dashboards at the production database would have put their queries in competition with customer traffic.

**Read from a replica, not the primary.** I set up a read replica of the service's Cloud SQL database. Analytics queries run there, so they no longer compete with production traffic.

**Query it from BigQuery.** Analytics reaches the replica through BigQuery federated queries.

**Read-only by construction.** Access goes through read-only IAM groups, so analysts can read the data but not change it.

**Prove it on the integration database first.** I validated the whole setup against the integration database before touching production.

**Fix the shared module while you're there.** The shared Terraform Cloud SQL module was missing replica fields, so I added them.
