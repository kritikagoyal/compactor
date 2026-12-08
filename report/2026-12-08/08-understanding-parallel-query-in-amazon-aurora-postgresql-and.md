# Understanding parallel query in Amazon Aurora PostgreSQL and Amazon RDS for PostgreSQL: Part 1

- **URL:** https://aws.amazon.com/blogs/database/understanding-parallel-query-in-amazon-aurora-postgresql-and-amazon-rds-for-postgresql-part-1/
- **Author:** Baji Shaik
- **Published Date:** 2026-12-07 16:15 UTC
- **Tags:** `databases`, `kv-store`, `sql`
- **Source:** AWS Database Blog

---

## Summary
PostgreSQL parallel query can speed up analytical workloads, but without careful monitoring it can cause unexpected resource use in production. In Part 1, we introduce how parallel query works in Amazon Aurora and Amazon RDS for PostgreSQL, walk through every major parallel operation with real execution plans, and cover the parameters that control it.
