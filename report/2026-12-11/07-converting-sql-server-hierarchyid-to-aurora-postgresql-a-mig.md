# Converting SQL Server hierarchyid to Aurora PostgreSQL: A migration guide with integrity verification

- **URL:** https://aws.amazon.com/blogs/database/converting-sql-server-hierarchyid-to-aurora-postgresql-a-migration-guide-with-integrity-verification/
- **Author:** Mayur Aggarwal
- **Published Date:** 2026-12-10 18:23 UTC
- **Tags:** `databases`, `kv-store`, `sql`
- **Source:** AWS Database Blog

---

## Summary
AWS DMS Schema Conversion flags the SQL Server hierarchyid type as a CRITICAL action item with no PostgreSQL equivalent. This post migrates dbo.uspGetEmployeeManagers to Amazon Aurora PostgreSQL: derive each node's parent, enforce the hierarchy rules as constraints, rewrite the procedure as a depth-safe recursive CTE, and verify parity before cutover.
