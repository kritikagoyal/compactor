# How we built UDP flood protection for Cloudflare Realtime

- **URL:** https://blog.cloudflare.com/dos-protection-stun-turn/
- **Author:** Tristan-Mihai Radulescu
- **Published Date:** 2026-12-22 18:28 UTC
- **Tags:** `distributed-systems`, `infrastructure`
- **Source:** Cloudflare Technical Blog

---

## Summary
Cloudflare Realtime powers global, high-performance real-time products. After a traffic burst caused an incident in 2025, we built our own anti-DoS protection using eBPF socket filters at the edge.
