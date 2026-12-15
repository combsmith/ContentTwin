# Agent Guidelines

This repository follows the organization-wide agent standards defined in the
[combsmith org-level AGENTS.md](https://github.com/combsmith/.github/blob/main/AGENTS.md).

Please review and adhere to those standards when contributing to this repository.

# ContentTwin

## About

ContentTwin is a repository security and analysis settings automation tool — a collection of shell scripts that apply required GitHub repository configurations (secret scanning, push protection, rulesets) across the combsmith org.

## Tech Stack

- **Runtime:** Bash
- **Framework:** GitHub CLI (`gh`) for GitHub API operations
- **Code Quality:** ShellCheck (linting) and shfmt (formatting) — both enforced as CI gates
- **Key tools:** `gh` CLI (required, with repo admin scope)

## Project Structure

```text
scripts/
  apply-repo-settings.sh          # Applies security_and_analysis settings via GitHub API
  setup-rulesets.sh               # Configures branch protection rulesets
.github/
  scripts/                        # GitHub Actions helper scripts
    apply-code-quality-ruleset.sh
    apply-repo-settings.sh
    apply-secret-scanning-ai-detection.sh
  workflows/
    ci.yml                        # Runs ShellCheck + shfmt on every PR
    ...
```

## Local Dev Commands

- Lint:    `shellcheck scripts/*.sh`
- Format:  `shfmt -i 2 -l -w scripts/`
- Test:    `bats scripts/tests/`
- Run:     `bash scripts/apply-repo-settings.sh` (requires `gh` auth with repo admin scope)

## Required Environment Variables

- `GITHUB_TOKEN`: GitHub PAT with `repo` administration scope (or `gh auth login` interactively)
- `GH_PAT`: fine-grained token with Administration and Checks write permissions; required for the full run of `apply-repo-settings.sh` (the check-suite preferences request fails with a classic PAT, and the script exits before the fork-PR policy update)
- `GITHUB_REPOSITORY`: Target repo in `owner/repo` format (defaults to `combsmith/ContentTwin`)

## Testing Framework

- Runner: bats (`bats scripts/tests/`) — required CI check (`Test`)
- Lint: ShellCheck — static analysis enforced as a required CI check
- Format: `shfmt` — format check (`shfmt -i 2`) enforced as a required CI check
- Coverage: N/A — scripts are additionally validated by running against the target repository
- Mutation testing: not configured

## Repo-Specific Overrides

All scripts must follow shell safety standards: `#!/usr/bin/env bash` with `set -euo pipefail`. No hardcoded tokens — use `$GITHUB_TOKEN` from the environment. Both ShellCheck and `shfmt` must pass before merge.

## Language-Specific Instructions

**Language-specific instructions** (applied automatically by Copilot when you open matching file types):

- [Shell](.github/instructions/shell.instructions.md) — safety flags, ShellCheck, quoting, error handling, Makefile standards
