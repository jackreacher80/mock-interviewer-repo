# Example: System Design Session

**Candidate Level:** Mid (3 years experience)
**Round:** System Design
**Target:** Google SDE-2

---

## Interviewer

Design a URL shortening service like bit.ly. Let's start — what questions do you have?

---

## Candidate

A few questions:
1. What's the expected scale? How many URLs shortened per day?
2. Do shortened URLs expire, or do they last forever?
3. Should users be able to choose custom short URLs?
4. Do we need analytics (click count, referrers)?

---

## Interviewer

Good questions. Let's say 100M new URLs per day, URLs don't expire by default but users can set expiration, yes to custom URLs, and basic analytics (click count only for now). What's the read-to-write ratio, you think?

---

## Candidate

URL shortening is very read-heavy. I'd estimate 100:1 — so 10B reads per day. Let me do the capacity math:

- Writes: 100M/day → ~1,200/sec
- Reads: 10B/day → ~115,000/sec
- Storage: If each URL entry is ~500 bytes, that's 50GB/day → ~18TB/year
- For 5 years: ~90TB total

---

## Interviewer

Reasonable estimates. Go ahead with the high-level design.

---

## Candidate

*[Candidate describes architecture]*

The core flow:

**Write path:** Client → Load Balancer → App Server → Generate short code → Write to DB → Return short URL

**Read path:** Client → Load Balancer → App Server → Check Cache → If miss, check DB → 301 Redirect

Key components:
- **App servers** (stateless, horizontally scalable)
- **Cache layer** (Redis — for hot URLs, most clicks go to a small % of URLs)
- **Database** (NoSQL like DynamoDB — simple key-value lookups, high throughput)
- **Load balancer** (L7, round-robin across app servers)

For the short code generation, I'd use a base62 encoding (a-z, A-Z, 0-9). A 7-character code gives us 62^7 ≈ 3.5 trillion unique URLs — enough for decades.

---

## Interviewer

How do you generate unique short codes without collisions?

*[Deep dive — this is the critical design decision for this system]*

---

## Candidate

A few options:

**Option 1: Hash the URL** — MD5 or SHA-256, take first 7 chars. Problem: collisions.

**Option 2: Counter-based** — Use a centralized counter (or distributed ID generator like Snowflake). Convert counter to base62. No collisions, but the counter is a single point of failure.

**Option 3: Pre-generate ranges** — Assign each app server a range of IDs upfront from a key generation service (KGS). Each server has its own pool, no coordination needed at write time.

I'd go with Option 3. The KGS pre-generates millions of unused keys and stores them. When an app server needs keys, it grabs a batch (say 1000). This eliminates the collision problem and removes write-time contention.

---

## Interviewer

What happens if an app server crashes after taking a batch of keys but before using them all?

---

## Candidate

Those keys are lost — they'll never be used. But with 3.5 trillion possible keys, losing a few thousand is negligible. We accept that trade-off for the performance benefit of no write-time coordination.

---

## Interviewer

Good. What about the cache layer — how would you size it and what's the eviction policy?

---

## Candidate

Following the 80/20 rule — 20% of URLs get 80% of traffic. With 10B reads/day, if we cache the top 20% of daily URLs:

- 20% of 100M = 20M URLs to cache
- 20M × 500 bytes = ~10GB

That easily fits in a single Redis instance, though I'd replicate for availability. Eviction policy: LRU (Least Recently Used), since popular URLs are accessed frequently and stay in cache.

---

## Interviewer

Great. What's the single biggest bottleneck in your design, and how would you address it?

---

## Interview Feedback

**Question:** Design a URL Shortener
**Difficulty:** Medium (standard system design)
**Your Rating:** Hire

### What You Did Well
- Strong clarifying questions upfront — showed product thinking
- Clean back-of-envelope estimation with correct math
- Evaluated multiple approaches for key generation with trade-offs
- Good cache sizing with the 80/20 heuristic
- Handled the crash edge case maturely (accepted the trade-off)

### Areas for Improvement
- Didn't mention database sharding strategy — at 90TB, you'll need to partition
- Didn't discuss analytics collection (click counting at 115K/sec needs its own pipeline)
- Could have mentioned 301 vs 302 redirect trade-off (301 = cached by browser = fewer server hits but less analytics; 302 = always hits server)
- No mention of rate limiting to prevent abuse

### Key Takeaway
You drove the conversation well. For senior-level, proactively discuss failure modes (what if the DB goes down? what about multi-region?) without being asked.
