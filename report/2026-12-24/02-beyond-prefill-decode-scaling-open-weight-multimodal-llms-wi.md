# Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation

- **URL:** https://blog.cloudflare.com/tepd-disaggregation/
- **Author:** Kevin Flansburg
- **Published Date:** 2026-12-23 20:11 UTC
- **Tags:** `distributed-systems`, `infrastructure`
- **Source:** Cloudflare Technical Blog

---

## Summary
Standard prefill-decode disaggregation falls short for serving multimodal LLMs at scale. Here’s how we disaggregated the tokenizer and vision encoder to enable more efficient routing and greater throughput.
