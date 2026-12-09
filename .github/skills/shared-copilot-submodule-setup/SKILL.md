---
name: shared-copilot-submodule-setup
description: Configure a repository to consume martinslavov/shared-copilot strictly through a Git submodule, keep shared assets centralized, and enforce the expected contribution flow.
---

# Shared Copilot Submodule Setup

Use this skill when a repository should consume agents, skills, and shared instructions **only** from `martinslavov/shared-copilot` via Git submodule.

## Trigger examples

- `conf the shared-copilot-project`
- `configure this repository to use shared-copilot as submodule`
- `set up shared-copilot submodule and usage policy`

## Target outcome

1. The repository has `martinslavov/shared-copilot` as a submodule (default path: `.github/shared-copilot`).
2. The submodule is initialized and checked out at the pinned commit.
3. The repository uses shared agents/skills from the submodule path as the source of truth.
4. Contribution guidance points shared-asset changes back to `martinslavov/shared-copilot`.

## Execution workflow

1. Validate you are in a Git repository root (or move to the provided repository path).
2. If submodule path does not exist, run:
   - `git submodule add https://github.com/martinslavov/shared-copilot.git .github/shared-copilot`
3. Run:
   - `git submodule update --init --recursive`
4. Wire canonical root discovery paths to the submodule (official wiring step):
   - `.github/agents` → `.github/shared-copilot/.github/agents`
   - `.github/skills` → `.github/shared-copilot/.github/skills`
   - `.github/copilot-instructions.md` → `.github/shared-copilot/.github/copilot-instructions.md`
   - create links idempotently (replace existing links; if real files/directories exist, ask before removing/replacing).
5. Ensure usage policy is documented in the consuming repo:
   - shared assets are consumed from `.github/shared-copilot/.github/...`
   - do not duplicate shared agents/skills in the consuming repo
   - changes to shared assets are contributed in `martinslavov/shared-copilot`
6. If local duplicates of shared assets exist, propose migration/removal and apply only with user confirmation.
7. Report exactly what changed and which commands were executed.

## Safety and consistency rules

- Do not rewrite Git history.
- Do not delete unrelated repository files.
- Prefer idempotent behavior: if submodule already exists, sync/update instead of re-adding.
- If an existing submodule uses a different path, keep it and adapt instructions unless the user asks to move it.
- If policy conflicts exist, surface them explicitly.
- Do not overwrite non-symlink `.github/agents`, `.github/skills`, or `.github/copilot-instructions.md` without explicit confirmation.

## Done criteria

- `.gitmodules` contains the `shared-copilot` entry.
- `git submodule status --recursive` returns a resolved commit for `.github/shared-copilot`.
- Root discovery paths are wired to the submodule (`.github/agents`, `.github/skills`, `.github/copilot-instructions.md`).
- Repository documentation includes the shared usage/contribution policy.
