# Commit Craft

Commit Craft is a Codex skill for splitting code changes into coherent commits and writing clear, self-contained commit messages.

The skill is inspired by the Linux kernel patch submission guidance on describing and separating changes, but it is written for general software projects rather than kernel development specifically.

## What It Helps With

- Separate mixed diffs into logical, reviewable commits.
- Keep related code, tests, and documentation together when they belong to the same logical change.
- Avoid combining unrelated refactors, bug fixes, feature work, formatting, and generated files.
- Write commit messages that explain the problem, impact, technical change, and useful examples.
- Keep commit subjects within 50 characters and wrap message bodies at 72 characters.
- Include short commands, output snippets, or measurements when they make a change easier to review.

## Install

Install the skill from this repository with Codex's skill installer:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <owner>/commit-craft \
  --path skills/commit-craft
```

Or install from a GitHub URL:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --url https://github.com/<owner>/commit-craft/tree/main/skills/commit-craft
```

Restart Codex after installing so it can discover the new skill.

## Use

Codex can trigger the skill automatically when a request is about commit splitting, commit message writing, staging changes, or reviewing commit history.

You can also mention the skill explicitly:

```text
Use $commit-craft to split my current diff into clean commits.
```

Example requests:

```text
Split my staged and unstaged changes into logical commits.
```

```text
Write a commit message for the staged diff.
```

```text
Review the last three commits and suggest better commit messages.
```

## Validate

Validate the skill metadata and structure:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/commit-craft
```

## Repository Layout

```text
skills/commit-craft/
  SKILL.md
  agents/openai.yaml
```

`SKILL.md` is the required Codex skill file. `agents/openai.yaml` is optional UI metadata that helps Codex-compatible interfaces present the skill cleanly.
