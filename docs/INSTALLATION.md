# Installation Guide

## Prerequisites
- Access to **Claude** (Claude.ai, Claude Desktop, or Claude Code)
- Skills feature enabled in your Claude environment

---

## Method 1: Install the Pre-Packaged `.skill` File (Recommended)

1. Download `mock-interviewer.skill` from the [repository root](../mock-interviewer.skill)
2. Open your Claude interface
3. Navigate to **Settings → Skills**
4. Click **Install Skill** and select the downloaded `.skill` file
5. Start practicing — say *"Give me a coding interview question on arrays"*

---

## Method 2: Manual Installation

### Step 1: Clone the repository
```bash
git clone https://github.com/jackreacher80/mock-interviewer-skill.git
cd mock-interviewer-skill
```

### Step 2: Copy the skill folder
```bash
# Claude Code (typical path)
cp -r skill/ ~/.claude/skills/mock-interviewer/

# Custom skills directory
cp -r skill/ /path/to/your/skills/mock-interviewer/
```

### Step 3: Verify
Ask Claude: *"Mock interview me for a coding round"* — if the skill is active, Claude will ask your experience level and present a structured question, not just dump a problem.

---

## Updating

```bash
git pull origin main
```
Then re-install using Method 1 or Method 2.

---

## Troubleshooting

**Skill doesn't activate:**
- Verify it's listed in Settings → Skills
- Try an explicit prompt: *"Using the mock interviewer skill, give me a system design question"*
- Check that `SKILL.md` has valid YAML frontmatter

**Questions seem generic / don't follow the interview format:**
- Ensure all 7 files in `skill/references/` are present
- The skill reads these at runtime — missing files mean missing structure

**Need help?**
Open an issue on the GitHub repository.
