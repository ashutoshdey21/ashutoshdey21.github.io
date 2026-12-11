---
title: Per-tenant serialization with Postgres advisory locks
summary: Parallel tasks for the same tenant risked row-level conflicts and data corruption in export and install workflows. I compared three locking approaches and chose transaction-scoped Postgres advisory locks, which cut install/export failures by 35% without changing the existing flows.
themes: [platform, integrity, reliability]
weight: 5
context: Content marketplace platform (Thryv/Keap)
stack: [Java, Micronaut, PostgreSQL]
short: Per-tenant locking with Postgres advisory locks
hook: Compared three locking approaches and chose the one that serialized work per tenant without touching the existing install and export flows.
stats:
  - { value: "35%", label: "fewer install/export failures" }
  - { value: "3", label: "locking approaches compared" }
  - { value: "0", label: "existing flows changed" }
tldr:
  - "**Problem:** parallel tasks for one tenant caused row-level conflicts and data-corruption risk in export and install."
  - "**Decision:** transaction-scoped Postgres advisory locks over database locks and Redis: no flow changes, existing infrastructure, transactional guarantees."
  - "**Proof:** integration tests with Java concurrency utilities that force same-tenant contention."
---

## Problem

In the service behind a content marketplace used by roughly 10K businesses, where tenants install and export content, multiple tasks for the same tenant could run in parallel. During export and install workflows that meant row-level conflicts and a real risk of data corruption.

## Constraints

- Work for one tenant had to run one task at a time.
- Performance had to hold.
- The existing install and export flows could not be rewritten to fit the fix.

## Options considered

I evaluated **three** distributed locking strategies:

1. **Postgres advisory locks**
2. **Database locks**
3. **Redis-based locks**

## Decision

I chose **transaction-scoped Postgres advisory locks** to serialize work per tenant, for three reasons:

- They **avoided changes to the existing install and export flows**.
- They **used infrastructure the service already had**, so there was nothing new to run.
- Compared with Redis, they were **simpler and kept transactional guarantees** with the data being protected.

After implementing it, I checked thread availability and adjusted infrastructure so the service could support the locking under concurrent load.

## Proving it works

Concurrency bugs rarely show up in ordinary tests. I designed **integration tests using Java concurrency utilities** that put multiple tasks on the same tenant at the same moment, simulating real-world contention, and validated the locking behavior.

## Outcome

- **35% fewer install/export failures.**
- **Eliminated concurrent modifications for a tenant**, removing the race conditions in export and install workflows.
- Changed **none** of the existing install and export flows, with no regressions.
- Left a **reusable concurrency-control pattern** that other workflows in the service can apply.
