# Contributing to Mock Interviewer Skill

Thanks for helping make interview prep more accessible! Whether you're adding questions, improving rubrics, fixing typos, or sharing example sessions — every contribution counts.

## How You Can Help

### 1. Add Interview Questions
The question banks are good but not exhaustive. If you've encountered a great interview question (at MAANG or elsewhere), add it to the appropriate reference guide.

Format for coding questions:
```
**[Difficulty]:** [Problem Name] — [1-line description]
```

Format for system design questions:
```
- Design [system] ([real-world example])
```

### 2. Share Example Sessions
Real interview practice sessions (anonymized) help candidates understand the flow. Add them to `examples/` following the existing format: setup → question → candidate response → interviewer follow-ups → feedback.

### 3. Improve Evaluation Rubrics
If you're an interviewer or hiring manager with insights on what separates Hire from No Hire, improve the rubric tables in the reference guides.

### 4. Add New Round Types
Want to add a frontend engineering round, data engineering round, or SQL-specific round? See "Adding a New Round" below.

### 5. Company-Specific Prep
If you've interviewed at a specific company and can share patterns (question styles, emphasis areas, culture fit signals), contribute a company guide.

---

## Adding a New Interview Round

1. Create `skill/references/your-round-guide.md` following the established pattern:
   - Question bank with difficulty tiers
   - How to run the interview (structure, timing)
   - Evaluation rubric
   - Follow-up questions
   - Common mistakes to flag

2. Update the routing table in `skill/SKILL.md`

3. Add an example session in `examples/`

4. Update `docs/CAPABILITIES.md`

5. Submit a PR

---

## Pull Request Guidelines

- One round or improvement per PR
- Test your changes by running a prompt against the skill if possible
- For new questions: include difficulty rating and which company/round type it fits
- Follow existing formatting and writing style

## A Note on Question Sources

Do not copy questions verbatim from copyrighted sources. Describe problems in your own words. Classic algorithmic problems (Two Sum, LRU Cache, etc.) are common knowledge, but specific problem descriptions from platforms should be reworded.

## Questions?

Open an issue — happy to help.
