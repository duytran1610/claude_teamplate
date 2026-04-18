# /project:review

Invoke skill `17-review` to review code before committing.

## Checklist (auto-applied)
- Code style compliance (`.claude/rules/code-style.md`)
- Test coverage ≥ 80%
- No hardcoded secrets
- Type hints on public functions
- Error handling is explicit
- No bare `except:` clauses

## Process
Read and follow `.claude/skills/17-review/SKILL.md` exactly.

## Input
Files or PR to review: $ARGUMENTS
