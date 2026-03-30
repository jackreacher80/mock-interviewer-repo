# Customization Guide

Tailor this skill for your specific interview prep needs.

---

## 1. Add Your Own Questions

Open any reference guide in `skill/references/` and add questions to the topic bank. Follow the existing format:

**For coding:**
```
**[Difficulty]:** [Problem Name]
```

**For system design:**
```
- Design [system] ([real-world example])
```

**For behavioral:**
```
- "Tell me about a time you [scenario]."
```

---

## 2. Adjust Difficulty Calibration

The difficulty table in `skill/SKILL.md` maps experience levels to question difficulty. Edit it to match your needs:

```markdown
| Level | Coding | System Design |
|-------|--------|--------------|
| Student | Easy | Not applicable |
| Senior | Hard, optimization | Large-scale distributed |
```

For example, if you're prepping for a startup that asks easier questions, lower the difficulty mapping.

---

## 3. Add Company-Specific Guides

Create `skill/references/company-guides/google.md` (or amazon.md, meta.md, etc.) with company-specific patterns:

```markdown
# Google Interview Guide

## Round Structure
- 2 coding rounds (45 min each)
- 1 system design (45 min)
- 1 behavioral / Googleyness (45 min)

## What Google Emphasizes
- Algorithmic elegance over brute force
- Scalability thinking even in coding rounds
- "Googleyness" — intellectual humility, collaborative problem solving

## Common Topics
- Graph algorithms (Google loves graphs)
- String manipulation
- Dynamic programming
```

Then update the company-specific section in `SKILL.md`.

---

## 4. Add New Round Types

To add a round the skill doesn't cover (e.g., frontend engineering, SQL-specific):

1. Create `skill/references/your-round-guide.md`
2. Add a row to the routing table in `skill/SKILL.md`
3. Update the description in the YAML frontmatter with trigger phrases
4. Add an example session in `examples/`

---

## 5. Change the Feedback Style

The skill defaults to structured feedback with ratings (Strong Hire → No Hire). If you prefer a different style, edit the "Feedback & Scoring" section in `SKILL.md`:

**Gentler feedback (for beginners):**
```markdown
Focus on encouragement. For every area of improvement, pair it with what the
candidate did well. Use "Next time, try..." instead of "You missed..."
```

**Harsher feedback (for advanced prep):**
```markdown
Be direct and critical. Real MAANG bar raisers don't sugarcoat. If the
candidate wouldn't pass, say so clearly and explain exactly why.
```

---

## 6. Focus on Specific Topics

If you only need to practice one area (e.g., just DP, or just system design), you can tell Claude directly:

*"I only want to practice dynamic programming. Give me 5 problems, escalating in difficulty."*

The skill will read the coding guide and focus on the DP section. No customization needed — just be specific in your prompt.

---

## 7. Re-Package After Changes

```bash
python -m scripts.package_skill ./skill
```

Share the updated `.skill` file with study partners or your team.
