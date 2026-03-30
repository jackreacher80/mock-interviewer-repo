# CS Fundamentals Interview Guide

## When to Use
Use this guide when the user asks for practice on operating systems, computer networks,
database concepts, computer architecture, or general CS theory questions. Common in
screening rounds and new grad interviews.

## Topic Areas

---

### 1. Operating Systems

**Process Management:**
- Process vs Thread — differences, when to use which
- Process states (new, ready, running, waiting, terminated)
- Context switching — what happens, overhead
- Inter-process communication (IPC): pipes, message queues, shared memory, sockets
- Concurrency: mutex, semaphore, monitor — differences and when to use each
- Deadlock: conditions (mutual exclusion, hold and wait, no preemption, circular wait), prevention, detection, recovery
- CPU scheduling: FCFS, SJF, Round Robin, Priority, Multilevel Queue

**Memory Management:**
- Virtual memory — why it exists, how it works
- Paging vs Segmentation
- Page replacement algorithms: FIFO, LRU, Optimal, Clock
- Thrashing — what it is, how to prevent it
- Memory allocation: first fit, best fit, worst fit, buddy system
- Stack vs Heap memory

**File Systems:**
- Inodes, file descriptors, file allocation (contiguous, linked, indexed)
- Journaling file systems
- Hard links vs soft links

**Synchronization Problems:**
- Producer-Consumer (bounded buffer)
- Readers-Writers problem
- Dining Philosophers
- Sleeping Barber

---

### 2. Computer Networks

**OSI / TCP-IP Model:**
- 7 layers of OSI, 4 layers of TCP/IP — know what each layer does
- Which protocols belong to which layer

**Transport Layer:**
- TCP vs UDP — differences, when to use which
- TCP 3-way handshake (SYN, SYN-ACK, ACK)
- TCP congestion control (slow start, congestion avoidance, fast retransmit, fast recovery)
- Flow control vs congestion control
- Reliable data transfer mechanisms

**Application Layer:**
- HTTP/HTTPS — methods (GET, POST, PUT, DELETE), status codes, headers
- HTTP/1.1 vs HTTP/2 vs HTTP/3
- REST vs GraphQL vs gRPC
- DNS resolution process (recursive vs iterative)
- How TLS/SSL handshake works
- WebSockets vs HTTP long polling vs Server-Sent Events
- Cookies, sessions, JWT tokens

**Network Layer:**
- IP addressing (IPv4, IPv6, subnetting, CIDR)
- Routing algorithms (link state, distance vector)
- NAT, DHCP

**Security:**
- Symmetric vs asymmetric encryption
- Public key infrastructure
- Common attacks: DDoS, MITM, SQL injection, XSS, CSRF

---

### 3. Database Management Systems

**Relational Concepts:**
- ACID properties (Atomicity, Consistency, Isolation, Durability) — explain each
- Normalization (1NF, 2NF, 3NF, BCNF) — when to normalize vs denormalize
- Keys: primary, foreign, candidate, composite, super key
- Joins: inner, left, right, full outer, cross, self — know when to use each

**Indexing:**
- B-tree vs B+ tree indexes
- Hash indexes
- Composite indexes — column order matters
- Covering indexes
- When NOT to index (small tables, high-write columns)

**Transactions & Concurrency:**
- Isolation levels: Read Uncommitted, Read Committed, Repeatable Read, Serializable
- Problems: dirty reads, non-repeatable reads, phantom reads
- Locking: shared locks, exclusive locks, two-phase locking
- MVCC (Multi-Version Concurrency Control)
- Optimistic vs pessimistic concurrency control

**SQL vs NoSQL:**
- When to use relational vs document vs key-value vs column-family vs graph
- CAP theorem applied to database selection
- Horizontal vs vertical scaling
- Sharding strategies: range, hash, directory-based
- Replication: leader-follower, leader-leader, quorum

**SQL Practice Questions:**
- Write a query to find the second highest salary
- Write a query to find duplicate records
- Write a query using window functions (ROW_NUMBER, RANK, DENSE_RANK)
- Explain query execution order (FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY)
- Explain and optimize a slow query using EXPLAIN

---

### 4. Computer Architecture (Basics)

- Von Neumann architecture
- Cache hierarchy (L1, L2, L3) — locality of reference (temporal, spatial)
- Cache eviction policies
- Pipeline stages, hazards (data, control, structural)
- RISC vs CISC
- Big endian vs little endian
- How floating point numbers are stored (IEEE 754 basics)

---

## How to Conduct CS Fundamentals Questions

### Format Options

**Conceptual Questions:**
"Explain the difference between a process and a thread. When would you use one over the other?"

**Scenario-Based:**
"You have a web server that's running out of memory under load. Walk me through how you'd
diagnose this using your knowledge of OS memory management."

**Trace-Through:**
"Given these 5 processes with these burst times and arrival times, show me the scheduling
using Round Robin with quantum = 3."

**SQL Practical:**
"Given these tables [schema], write a query to find [result]."

### Evaluation Approach
- Start broad: "Tell me about [topic]"
- Probe deeper based on the answer: "You mentioned virtual memory — how does page replacement work?"
- Apply to real scenarios: "In the context of designing a database for a high-write system, which isolation level would you choose and why?"

## Evaluation Rubric

| Rating | Signal |
|--------|--------|
| **Strong** | Explains concepts from first principles, connects theory to practice, handles follow-ups with depth |
| **Adequate** | Knows the definitions, can explain the basics, but struggles with nuance or real-world application |
| **Weak** | Memorized definitions without understanding, can't apply concepts, confuses related terms |

## Common Mistakes to Flag
- Confusing process and thread
- Not understanding why we need virtual memory (just saying "it makes memory bigger")
- Knowing ACID as an acronym but not being able to explain what Isolation actually means
- Writing SQL without considering performance (missing indexes, N+1 queries)
- Saying "TCP is reliable, UDP is not" without explaining the mechanisms that make TCP reliable
- Not understanding the trade-off between consistency and availability in distributed databases
