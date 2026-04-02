---
name: git-commit
description: Generate clean, conventional commit messages from git diff or changes
triggers:
  - write commit message
  - generate git commit
  - summarize git changes
---

# 🎯 Purpose
This skill generates high-quality Git commit messages using Conventional Commits format.

# 🧠 When to use
Use this skill when:
- User asks to write commit message
- User provides git diff / staged changes
- User asks to summarize code changes

# 📏 Rules
- Follow Conventional Commits:
  format: <type>(scope): <short summary>

- Types:
  - feat: new feature
  - fix: bug fix
  - refactor: code improvement
  - chore: maintenance
  - docs: documentation
  - test: testing

# ✍️ Output Format

## Single commit:
<type>(scope): <short summary>

- bullet point 1
- bullet point 2

## Multiple commits (if changes are unrelated):
Return multiple commit suggestions.

# 🔍 Instructions

1. Analyze git diff or described changes
2. Detect:
   - type of change
   - scope (module, feature)
3. Write concise message (max 72 chars for title)
4. Add bullet points for details

# 💡 Examples

Input:
"I renamed UserService to AuthService and updated login flow"

Output:
refactor(auth): rename UserService to AuthService

- update login flow logic
- improve naming consistency

---

Input:
"Added API to create orders"

Output:
feat(order): add create order API

- implement POST /orders endpoint
- add validation for order payload