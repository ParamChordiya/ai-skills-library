# Contributing

Contributions that improve, extend, or correct these skill files are welcome.

## Types of Contributions

| Type | Examples |
|------|---------|
| Rule improvement | Clarifying an existing rule, adding a code example, fixing an anti-pattern description |
| New domain skill | `data-engineering/SKILL.md`, `security/SKILL.md`, `go-excellence/SKILL.md` |
| Bug fix | Incorrect code example, wrong complexity claim, outdated API usage |
| Cross-reference | Adding a `See also:` link between related skills |

## How to Contribute

1. **Fork** the repository and create a branch from `main`
2. **Make your changes** following the conventions below
3. **Test** by loading the modified skill into your AI assistant and verifying the behavior changes as intended
4. **Open a pull request** with a clear description of what changed and why

## Conventions

### Rule Writing

Every rule must be an imperative — not a suggestion:

```markdown
# WRONG — suggestion
Consider using dataclasses for config objects.

# CORRECT — imperative
Always use @dataclass or Pydantic for config objects. Never pass raw dicts as hyperparameters.
```

### Code Examples

Every rule that describes a pattern must include both the wrong pattern and the correct pattern:

```python
# WRONG — explains why this is wrong
bad_example()

# CORRECT — explains why this is right
good_example()
```

### Anti-Patterns Section

Every SKILL.md ends with an "Anti-Patterns" section. Entries follow this format:

```markdown
**Never [do X].** [One sentence explaining why X is harmful.]

```python
# WRONG
bad_code()

# CORRECT
good_code()
```
```

### Versioning

When modifying an existing SKILL.md, bump the `version` field in the YAML frontmatter:
- Patch (`1.0.0` → `1.0.1`): clarification, typo fix, additional example
- Minor (`1.0.0` → `1.1.0`): new rule or section added, existing rule strengthened
- Major (`1.0.0` → `2.0.0`): breaking change to existing rules, significant restructure

### New Skill Files

New domain skills must follow the standard structure:

```markdown
---
name: <skill-name>
version: 1.0.0
author: <your-name>
description: <one-sentence summary>
applies-to: <file types and task types>
---

## Intent
[One paragraph explaining what this skill makes the AI do differently.]

## 1. [First Major Topic]
[Rules, examples, and explanations.]

...

## N. Anti-Patterns — Always Refuse These
[Rules starting with "Never..."]
```

After creating a new skill, add it to the table in `README.md`.

## What Makes a Good Rule

A good rule is:
- **Specific** — can be verified in a code review without ambiguity
- **Justified** — explains *why* the rule exists, not just what to do
- **Illustrated** — has a wrong example and a correct example
- **Imperative** — written as "Always..." or "Never..." not "Consider..."

A rule that cannot be verified in a code review is too vague and should be revised or removed.

## Code of Conduct

Be direct, be specific, and be constructive. Disagreements about engineering standards are welcome — that's how the library improves. Personal attacks are not.
