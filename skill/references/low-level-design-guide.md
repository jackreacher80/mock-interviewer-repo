# Low-Level Design (OOP / Machine Coding) Guide

## When to Use
Use this guide when the user asks for object-oriented design questions, LLD interview prep,
machine coding rounds, class design, design patterns, or SOLID principles practice.

## Interview Structure (45-60 minutes)

```
0-5 min    → Problem statement, clarify requirements
5-15 min   → Identify entities, relationships, and key behaviors
15-45 min  → Design classes, interfaces, write core code
45-60 min  → Review, extensibility discussion, design patterns
```

## Question Bank

### Classic LLD Problems
- Design a parking lot system
- Design an elevator system
- Design a library management system
- Design a chess game
- Design a vending machine
- Design a file system (in-memory)
- Design an ATM system
- Design a movie ticket booking system (BookMyShow)
- Design a restaurant ordering system
- Design Tic-Tac-Toe (extensible to NxN)

### Intermediate
- Design a ride-sharing service (Uber — LLD perspective)
- Design a hotel reservation system
- Design a task scheduler / cron
- Design a logging framework
- Design a pub-sub messaging system
- Design an online auction system
- Design a rate limiter (implementation level)
- Design a cache with eviction policies (LRU, LFU)

### Advanced
- Design a spreadsheet application
- Design a multi-player card game engine
- Design a workflow / state machine engine
- Design a plugin architecture
- Design a rule engine for pricing
- Design a distributed lock manager

## How to Run an LLD Interview

### Step 1: Present the Problem
"Design a [system]. Focus on the class structure, key interfaces, and core logic.
You can use any language you're comfortable with."

### Step 2: Gather Requirements
The candidate should ask:
- What are the core use cases?
- What entities are involved?
- What are the main actions/behaviors?
- Any concurrency requirements?
- Is extensibility a priority?

### Step 3: Evaluate the Design Process
Watch for this sequence — it signals strong OOP thinking:

1. **Identify entities/nouns** → These become classes
2. **Identify actions/verbs** → These become methods
3. **Identify relationships** → Inheritance, composition, aggregation
4. **Define interfaces first** → Code to abstractions, not implementations
5. **Apply patterns where natural** → Not forced, but where they solve a real problem

### Step 4: Review the Code
- Is the code compilable / runnable?
- Are SOLID principles followed?
- Are there any design pattern applications?
- How extensible is the design?

## SOLID Principles — What to Test

| Principle | What to Check | Red Flag |
|-----------|--------------|----------|
| **S** — Single Responsibility | Each class does one thing | God classes with 20+ methods |
| **O** — Open/Closed | Can extend without modifying existing code | Adding a feature requires changing 5 classes |
| **L** — Liskov Substitution | Subtypes can replace parent types | Subclass overrides a method and breaks the contract |
| **I** — Interface Segregation | Interfaces are focused, not bloated | One interface with 15 methods, implementors leave half empty |
| **D** — Dependency Inversion | Depend on abstractions, not concretions | Classes instantiate dependencies directly with `new` |

## Design Patterns to Look For

| Pattern | When It Fits | Example Problem |
|---------|-------------|----------------|
| **Strategy** | Multiple algorithms for the same task | Pricing rules, sorting strategies, payment methods |
| **Observer** | One-to-many notifications | Event systems, pub-sub, notification on state change |
| **Factory** | Object creation with varying types | Vehicle types in parking lot, piece types in chess |
| **Singleton** | Single instance needed globally | Logger, configuration manager, connection pool |
| **State** | Object behavior changes based on state | Elevator (idle/moving/door-open), vending machine |
| **Command** | Encapsulate requests as objects | Undo/redo, task queues, remote control |
| **Decorator** | Add behavior dynamically | Stream wrappers, middleware, logging layers |
| **Template Method** | Skeleton algorithm with customizable steps | Game loop, report generation, ETL pipeline |

## Evaluation Rubric

| Dimension | Strong Hire | No Hire |
|-----------|------------|---------|
| **OOP Fundamentals** | Clean class hierarchy, proper encapsulation, meaningful abstractions | Public fields everywhere, no encapsulation, one giant class |
| **SOLID** | Principles applied naturally | Violations that make the system rigid and hard to extend |
| **Design Patterns** | Uses 1-2 patterns where they genuinely simplify the design | Either no patterns, or forces patterns where they don't belong |
| **Extensibility** | "If we add a new vehicle type, we just create a new class" | "If we add a new vehicle type, we change 8 files" |
| **Code Quality** | Readable, well-named, handles edge cases | Cryptic names, no error handling, procedural spaghetti |
| **Communication** | Explains design choices, discusses alternatives | Codes silently, can't explain why they made choices |

## Follow-Up Questions
1. "How would you add [new feature] without modifying existing classes?"
2. "What design pattern did you use here, and why?"
3. "How would you handle concurrent access to this system?"
4. "Walk me through what happens when a user performs [action]."
5. "If this needed to scale to 10x the entities, what would break?"

## Common Mistakes to Flag
- Starting to code immediately without identifying entities and relationships
- Not using interfaces or abstract classes
- Putting all logic in one class
- Ignoring encapsulation (public fields, no getters/setters)
- Tight coupling between classes
- Not considering edge cases (parking lot is full, elevator is at max capacity)
- Forcing design patterns where they add complexity without benefit
