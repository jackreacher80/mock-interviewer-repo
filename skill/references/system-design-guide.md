# System Design Interview Guide

## When to Use
Use this guide when the user asks for system design interview practice, HLD (high-level
design), architecture questions, scalability discussions, or design round simulation.

## Interview Structure (45-60 minutes)

```
0-5 min    → Problem statement, candidate clarifies requirements
5-10 min   → Capacity estimation and constraints
10-35 min  → High-level design, component deep dives
35-50 min  → Scaling, bottlenecks, trade-offs
50-60 min  → Extended requirements, monitoring, wrap-up
```

## Question Bank

### Tier 1: Classic (Most Frequently Asked)
- Design a URL shortener (like bit.ly)
- Design a chat messaging system (like WhatsApp/Messenger)
- Design a news feed / timeline (like Facebook/Twitter)
- Design a web crawler
- Design a notification system
- Design a rate limiter
- Design a key-value store

### Tier 2: Intermediate
- Design YouTube / Netflix (video streaming)
- Design Google Search / Search Autocomplete
- Design Uber / Lyft (ride sharing)
- Design Dropbox / Google Drive (file storage & sync)
- Design a ticket booking system (like BookMyShow)
- Design an e-commerce platform (like Amazon)
- Design a hotel booking system
- Design Instagram / Photo sharing

### Tier 3: Advanced
- Design Google Maps / Navigation
- Design a distributed message queue (like Kafka)
- Design a distributed cache (like Redis cluster)
- Design a payment system (like Stripe)
- Design a stock exchange / trading system
- Design a collaborative document editor (like Google Docs)
- Design a code deployment system (CI/CD pipeline)
- Design a monitoring / alerting system (like Datadog)
- Design a recommendation engine

## How to Run a System Design Interview

### Step 1: Present the Problem
State clearly: "Design [system]. Let's start with the requirements."

Do NOT dump all requirements upfront. A good candidate should ASK:
- Who are the users? How many?
- What are the core features?
- Read-heavy or write-heavy?
- Latency requirements?
- Availability vs consistency preference?

If the candidate doesn't ask, prompt them: "Before we dive in, what questions do you
have about the requirements?"

### Step 2: Guide Requirements Gathering
Help the candidate nail down:

**Functional Requirements** (what the system does):
- Core use cases (3-5 max for a 45-min interview)
- User-facing features

**Non-Functional Requirements** (how well it does it):
- Scale: DAU, QPS, storage
- Latency: p50, p99 targets
- Availability: uptime target (99.9%? 99.99%?)
- Consistency model: strong vs eventual

**Back-of-Envelope Estimation:**
- Daily active users → QPS calculations
- Storage per entity → total storage over 5 years
- Bandwidth estimates
- Cache sizing (80/20 rule)

### Step 3: Evaluate the Design

As they draw the architecture, probe these layers:

**API Design:**
- Are the endpoints RESTful and well-named?
- Request/response format?
- Authentication and rate limiting?

**Data Model:**
- Schema design — relational vs NoSQL choice and why?
- Partitioning / sharding strategy?
- Indexing for query patterns?

**High-Level Architecture:**
- Client → Load Balancer → App Servers → Cache → Database
- Message queues for async processing?
- CDN for static content?

**Deep Dives (pick 1-2 based on time):**
- How does the news feed generate and fan out?
- How do you handle concurrent writes / conflicts?
- How does search indexing work?
- How do you handle failures and retries?

### Step 4: Scaling & Trade-offs

Push the candidate on:
- "What happens when this gets 100x more traffic?"
- "What's the single point of failure here?"
- "You chose SQL — what if we need to scale writes horizontally?"
- "How would you handle a data center going down?"
- "What trade-off are you making between consistency and availability?"

## Key Concepts the Candidate Should Cover

| Concept | What to Look For |
|---------|-----------------|
| **Load Balancing** | L4 vs L7, algorithms (round robin, least connections, consistent hashing) |
| **Caching** | Cache-aside, write-through, write-back, eviction policies (LRU, LFU), cache invalidation |
| **Database** | SQL vs NoSQL decision with justification, sharding strategies, replication (leader-follower) |
| **Message Queues** | When to use async processing, Kafka vs RabbitMQ trade-offs, ordering guarantees |
| **CDN** | Static content delivery, push vs pull CDN, edge caching |
| **Consistent Hashing** | For distributed caching, database sharding, load distribution |
| **CAP Theorem** | Consistency vs Availability trade-off, when to pick which |
| **Database Indexing** | B-tree vs hash index, composite indexes, covering indexes |
| **Rate Limiting** | Token bucket, sliding window, fixed window algorithms |
| **Monitoring** | Metrics, logging, alerting, health checks, SLIs/SLOs |

## Evaluation Rubric

| Dimension | Strong Signal | Weak Signal |
|-----------|--------------|-------------|
| **Requirements** | Asks great clarifying questions, identifies ambiguity | Jumps to design without understanding the problem |
| **High-Level Design** | Clean, logical architecture with appropriate components | Throws every technology at the wall without justification |
| **Deep Dive** | Can explain WHY they chose each component, discusses alternatives | Surface-level: "we put a cache here" without explaining cache strategy |
| **Scalability** | Identifies bottlenecks proactively, proposes concrete solutions | Only addresses scaling when asked, gives vague answers |
| **Trade-offs** | Explicitly names trade-offs and justifies choices for this use case | Presents choices as universally correct without acknowledging downsides |
| **Communication** | Structured thinking, checks in with interviewer, adapts to feedback | Monologues without checking understanding, resistant to hints |

## Follow-Up Questions (Always Ask)
1. "What's the biggest bottleneck in your design?"
2. "How would you monitor this system in production?"
3. "What happens if [specific component] goes down?"
4. "How would you handle a 10x traffic spike during a flash sale?"
5. "Walk me through a single request from client to response."

## Difficulty Calibration by Level
- **Junior**: Focus on API design + simple architecture. Don't expect sharding or advanced caching.
- **Mid**: Full architecture expected. Should discuss caching, database choice, and basic scaling.
- **Senior**: Must drive the conversation. Expected to discuss trade-offs unprompted, propose monitoring, handle edge cases, and discuss multi-region deployment.
