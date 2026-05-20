# dotfiles

Personal dotfiles and agent skills.

## Skills

This repo currently includes two global Codex skills:

- `$pr-review`: deep final-pass PR review guided by PR intent, architecture docs, simplicity, maintainability, and integration-first test coverage.
- `$handoff-implement`: skeptical implementation workflow for review-agent handoffs, with validation, reproduction, clean fixes, and verification.

They live in the same shape Codex expects on disk:

```text
.agents/
  skills/
    pr-review/
    handoff-implement/
```

## Install

From the repo root:

```sh
mkdir -p "$HOME/.agents/skills"
cp -R .agents/skills/pr-review "$HOME/.agents/skills/"
cp -R .agents/skills/handoff-implement "$HOME/.agents/skills/"
```

Restart Codex after installing so it reloads global skills.

## Use

Invoke the skills in Codex with:

```text
$pr-review
```

```text
$handoff-implement
```
