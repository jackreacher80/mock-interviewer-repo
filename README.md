# 🎯 Mock Interviewer Skill for Claude

> **MAANG-level technical interview practice, right inside Claude.** This skill turns Claude into a realistic mock interviewer — complete with coding questions, system design rounds, behavioral prep, and honest feedback calibrated to your experience level.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skill Version](https://img.shields.io/badge/version-1.0.0-green.svg)](CHANGELOG.md)
[![Claude Compatible](https://img.shields.io/badge/Claude-Skill%20Compatible-blueviolet.svg)](https://docs.claude.com)

---

## Why This Exists

Millions of CS students and engineers prepare for technical interviews without access to realistic practice. They grind LeetCode in isolation but never experience the pressure of an actual interview — the follow-up questions, the "Can you optimize?", the ambiguity of a system design prompt.

This skill gives Claude the playbook of an experienced MAANG interviewer, so anyone can get a realistic mock interview anytime, on any topic.

**Inspired by:** *Cracking the Coding Interview* by Gayle Laakmann McDowell, and the interview processes at Google, Meta, Amazon, Apple, and Microsoft.

## What It Does

Just tell Claude what you want to practice. The skill activates automatically.

**Try saying:**
- *"Give me a medium LeetCode-style question on dynamic programming"*
- *"Mock interview me for a system design round — I'm targeting senior SDE at Google"*
- *"Practice behavioral questions with me — Amazon style with Leadership Principles"*
- *"Quiz me on operating systems concepts"*
- *"I have an ML engineer interview next week — help me prep"*

## Interview Rounds

| Round | What It Covers | Style |
|:------|:---------------|:------|
| **Coding / DSA** | Arrays, trees, graphs, DP, heaps, tries, binary search, backtracking | LeetCode-style with follow-ups and complexity analysis |
| **System Design** | URL shortener, chat systems, news feeds, Netflix, Uber, and more | 45-60 min simulation with requirements → architecture → scaling |
| **Low-Level Design** | Parking lot, elevator, chess, vending machine, LRU cache | OOP design with SOLID principles and design patterns |
| **CS Fundamentals** | OS, networking, databases, computer architecture | Conceptual + scenario-based + SQL practical |
| **Behavioral** | Leadership, conflict, failure, teamwork, prioritization | STAR method with Amazon Leadership Principles support |
| **AI / ML** | ML fundamentals, deep learning, NLP, CV, MLOps, ML system design | Theory + applied case studies + production concerns |
| **Business & Strategy** | Product sense, Fermi estimation, business cases, metrics | PM-style interviews with frameworks and prioritization |

## How It Works

Unlike a question bank that just dumps problems, this skill **behaves like a real interviewer**:

1. **Calibrates to you** — asks your experience level and adjusts difficulty
2. **Doesn't give answers immediately** — lets you think, then probes with follow-ups
3. **Provides graduated hints** — if you're stuck, it nudges before revealing the solution
4. **Evaluates like MAANG** — scores on problem solving, communication, code quality, and optimization
5. **Gives specific feedback** — not "good job" but "you missed the edge case where the input is empty"

## Quick Start

### Option 1: Install the pre-packaged skill
1. Download [`mock-interviewer.skill`](mock-interviewer.skill) from this repo
2. Go to **Claude → Settings → Skills** and install it
3. Start practicing

### Option 2: Manual installation
```bash
git clone https://github.com/jackreacher80/mock-interviewer-skill.git
cp -r skill/ /path/to/your/claude/skills/mock-interviewer/
```

See [docs/INSTALLATION.md](docs/INSTALLATION.md) for detailed instructions.

## Examples

The [`examples/`](examples/) folder contains sample interview sessions:

| Example | What's Demonstrated |
|:--------|:-------------------|
| [Coding: Two Sum with Follow-ups](examples/coding-session.md) | A medium DSA question with probing, optimization, and feedback |
| [System Design: URL Shortener](examples/system-design-session.md) | Full system design round with requirements → design → scaling |
| [Behavioral: Amazon LP](examples/behavioral-session.md) | STAR method evaluation with Leadership Principles |

## Project Structure

```
mock-interviewer-skill/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── mock-interviewer.skill            ← Pre-packaged installable
│
├── skill/                            ← The skill
│   ├── SKILL.md                      ← Main skill file
│   └── references/
│       ├── coding-dsa-guide.md       ← DSA question bank + evaluation rubric
│       ├── system-design-guide.md    ← System design framework + questions
│       ├── low-level-design-guide.md ← OOP design + SOLID + patterns
│       ├── cs-fundamentals-guide.md  ← OS, networking, databases
│       ├── behavioral-guide.md       ← STAR method + Amazon LPs
│       ├── ai-ml-guide.md            ← ML theory, DL, NLP, MLOps
│       └── business-strategy-guide.md← Product sense, estimation, cases
│
├── examples/                         ← Sample interview sessions
├── docs/                             ← Setup and usage guides
└── .github/                          ← Issue templates
```

## Company-Specific Modes

Mention a target company and the skill adjusts its style:

| Company | Interview Focus |
|:--------|:---------------|
| **Google** | Algorithmic depth, scalability, "Googleyness" behavioral questions |
| **Amazon** | Leadership Principles woven into every round, customer obsession |
| **Meta** | Practical coding, move fast, system design at massive scale |
| **Apple** | Design taste, attention to detail, cross-functional thinking |
| **Microsoft** | Breadth of CS knowledge, collaborative problem-solving |

## Customization

- **Add your own questions** — Drop new questions into any reference guide
- **Adjust difficulty** — Edit the difficulty calibration table in SKILL.md
- **Add new round types** — Create a new reference guide and update the routing table
- **Company-specific prep** — Add a `references/company-specific/` folder with company guides

See [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md) for details.

## Roadmap

- [ ] Concurrency & multithreading interview round
- [ ] SQL-specific interview round with interactive query practice
- [ ] Frontend engineering interview round (React, DOM, CSS)
- [ ] Data engineering interview round (Spark, Airflow, data modeling)
- [ ] Mock phone screen format (30-min timed sessions)
- [ ] Interview performance tracking across sessions
- [ ] Company-specific question banks (Google, Amazon, Meta individual guides)

## Contributing

Found a great interview question? Want to improve a rubric? See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).

---

**Built for every CS student who deserves a world-class mock interview partner.**

*Star ⭐ if this helps your prep. Fork 🍴 if you want to make it yours.*
