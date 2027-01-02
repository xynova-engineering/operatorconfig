# Agents

This module is a Go library for operator config discovery and secret resolution. Humans read [README.md](README.md).

**Load before wiring config paths or secrets:**

1. [.agents/README.md](.agents/README.md)
2. [.agents/skills/operatorconfig/SKILL.md](.agents/skills/operatorconfig/SKILL.md)
3. [.agents/skills/export-env-operator/SKILL.md](.agents/skills/export-env-operator/SKILL.md) (Compose / CI dotenv export)

## Where agents find the skills

Skills live in `.agents/skills/`. Cursor and Codex read that folder themselves, and Claude Code finds each skill through a link in `.claude/skills/` that each computer makes for itself. Git doesn't track those links. A project that uses this module links them once with [.agents/BOOTSTRAP.md](.agents/BOOTSTRAP.md).

```bash
go list -m -f '{{.Dir}}' github.com/behaviorengineering/operatorconfig
```

## SonarCloud

This repository is scanned by SonarCloud. The SonarCloud organization is `xynova-engineering`. The project key is `xynova-engineering_operatorconfig`.

SonarCloud uses Autoscan (automatic analysis) on `main` and on pull requests. The quality gate requires new-code security rating A.

This repository has no `providers/switchyard` submodule, so the Switchyard `sonar.exclusions` entry does not apply.
