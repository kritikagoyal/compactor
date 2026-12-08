# Access control with Trusted Language Extensions for PostgreSQL

- **URL:** https://aws.amazon.com/blogs/database/access-control-with-trusted-language-extensions-for-postgresql/
- **Author:** Kazuyuki Komoto
- **Published Date:** 2026-12-07 16:22 UTC
- **Tags:** `databases`, `kv-store`, `sql`
- **Source:** AWS Database Blog

---

## Summary
On Amazon RDS for PostgreSQL and Amazon Aurora PostgreSQL, you can't edit pg_hba.conf to decide which users connect from which networks. This post shows how to enforce the same per-user, per-network rules with the clientauth hook in Trusted Language Extensions for PostgreSQL (pg_tle), with denylist and allowlist examples.
