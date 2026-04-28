---
name: commit-craft
description: Split code changes into coherent commits and write clear, self-contained commit messages. Use when Codex is asked to organize staged or unstaged changes, create commits, rewrite commit messages, prepare a patch series, review commit history, or decide whether mixed changes should be separated.
---

# Commit Craft

Use this skill to turn a working tree diff into reviewable, bisectable commits with messages that explain the reason, impact, and implementation of each logical change.

## Core Principles

- Separate each logical change into its own commit.
- Keep one logical change together, even if it touches many files.
- Make each commit understandable and justifiable on its own.
- Prefer a series where every intermediate commit builds and tests cleanly.
- Write messages that are self-contained; links and issue references may supplement the explanation but must not replace it.
- Explain the problem, user or maintainer impact, and technical change in plain English.
- Use concrete examples, commands, output snippets, or measurements when they make the change easier to review.
- Keep commit subjects at or under 50 characters and wrap body lines at or under 72 characters.

## Workflow

1. Inspect the full diff with `git diff`, `git diff --staged`, and relevant history.
2. Identify logical changes before staging anything.
3. Propose a commit split when the diff mixes concerns.
4. Stage only the files or hunks for the current logical commit.
5. Re-read the staged diff before writing the message.
6. Write the message from the staged diff, not from memory.
7. Run relevant tests or state clearly why they were not run.
8. Repeat until the working tree is clean or only intentionally uncommitted work remains.

## Splitting Rules

Create separate commits for:

- Bug fixes, feature work, refactors, formatting, generated files, and test-only changes when they are separate logical changes.
- Mechanical preparation and the behavior change that uses it.
- API, schema, or contract changes and the first consumer, unless they are inseparable.
- Performance improvements and correctness fixes, even in the same area.
- Moving or renaming code and modifying that code; move first, modify in a later commit.

Keep changes together when:

- The code, tests, and documentation all describe the same logical behavior change.
- A broad edit applies one consistent rule across many files.
- Separating a tiny support change would make both commits harder to understand.

If a commit depends on an earlier commit in the series, mention the dependency in the body when it is not obvious from the diff.

## Message Shape

Use this structure unless the repository has a stricter local convention:

```text
area: imperative summary

Explain the problem or motivation. Describe user-visible or maintainer
impact when relevant.

Explain what changed in technical terms. Keep the explanation plain
enough that a reviewer can verify the diff against the message.

Include a short example, command, output snippet, or measurement when it
helps make the behavior concrete.

Add trailers only when appropriate.
```

## Message Rules

- Write the subject in imperative mood: `add`, `fix`, `remove`, `split`, `teach`, `avoid`.
- Keep the subject line at or under 50 characters.
- Wrap commit message body lines at or under 72 characters.
- Use real paragraph breaks and line wrapping; never spell out backslash-n as text.
- Avoid subjects like `update code`, `fix bug`, `misc changes`, or `address review`.
- Do not spend the body repeating the diff file-by-file.
- Explain why before what when the motivation is not obvious.
- Include user-visible impact for bugs, behavior changes, CLI output changes, data migrations, and compatibility changes.
- Quantify performance, memory, binary-size, latency, or reliability claims with numbers.
- Mention non-obvious trade-offs or downsides.
- Keep examples short and indent commands or output by two spaces.
- Introduce command examples with a clear sentence such as `The simple usage example is as follows:`.
- When referring to another commit, include both an adequate abbreviated hash and its subject.
- Use repository-specific trailers such as `Fixes:`, `Closes:`, `Refs:`, `Signed-off-by:`, or `Co-authored-by:` only when appropriate for that project.

## Examples

Example with a command:

```text
scripts: print resolved config path

The report script merged defaults with the user config silently, which
made failures hard to connect to the input file that caused them.

Print the resolved config path before loading it so local override
issues are visible in normal command output.

The simple usage example is as follows:
  $ ./scripts/build-report --config ./local.toml
  using config: /repo/local.toml
```

Example with a measured trade-off:

```text
cache: reuse parsed project metadata

Opening the project dashboard reparsed package metadata for every
request, adding avoidable latency to the common refresh path.

Cache parsed metadata for the lifetime of the worker and invalidate it
when the lockfile mtime changes. This reduces repeated dashboard loads
from 420 ms to 95 ms on the sample workspace, at the cost of one extra
mtime check per request.
```

Example split for mixed changes:

```text
1. parser: extract token normalization helper
2. parser: reject empty quoted identifiers
3. parser: cover quoted identifier validation
```

The first commit is mechanical preparation, the second changes behavior,
and the third adds focused coverage if tests are not committed with the
behavior change by local convention.
