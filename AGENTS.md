## Agent skills

### Issue tracker

Track issues and specs in GitHub Issues. See [the issue tracker guide](docs/agents/issue-tracker.md).

Use the GitHub CLI account authorized to manage issues in the target repository.

### Triage labels

Use the default Matt Pocock triage labels. See [the triage label mapping](docs/agents/triage-labels.md).

### Domain docs

Use a multi-context layout. Give each case its own glossary, register it in [GLOSSARY-MAP.md](GLOSSARY-MAP.md), and keep case-specific ADRs with the case. See [the domain docs guide](docs/agents/domain.md).

### Skill discovery

The shared skill directory is .agents/skills. For Claude Code, link .claude/skills to that directory.

On Windows, run from the project root in PowerShell:

    New-Item -ItemType Directory -Force .claude | Out-Null
    New-Item -ItemType Junction -Path .claude/skills -Target (Resolve-Path .agents/skills).Path

On macOS or Linux:

    mkdir -p .claude
    ln -s ../.agents/skills .claude/skills
